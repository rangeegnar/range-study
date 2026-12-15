



# 1. Server 收到 POST /v1/sandboxes



```python
POST /v1/sandboxes
│
├── HTTP Middleware
├── CreateSandboxRequest
│
└── lifecycle.create_sandbox()
    └── DockerSandboxService.create_sandbox()
        ├── 参数校验
        ├── _prepare_creation_context()
        ├── future = loop.create_future()
        │
        ├── Thread(_run).start()
        │   ├── _validate_volumes()
        │   └── _provision_sandbox()
        │       ├── _build_labels_and_env()
        │       ├── _resolve_image_auth()
        │       ├── allocate_port_bindings()
        │       │
        │       ├── _create_and_start_container()
        │       │   ├── api.create_container()       主容器
        │       │   ├── _prepare_sandbox_runtime()
        │       │   │   ├── _copy_execd_to_container()
        │       │   │   │   ├── _fetch_execd_archive() ★
        │       │   │   │   │   ├── 检查缓存
        │       │   │   │   │   ├── 获取锁
        │       │   │   │   │   ├── create()        临时容器
        │       │   │   │   │   ├── start()         ★
        │       │   │   │   │   ├── reload()        ★
        │       │   │   │   │   ├── get_archive()
        │       │   │   │   │   ├── remove()        ★
        │       │   │   │   │   └── 写入缓存
        │       │   │   │   └── put_archive()
        │       │   │   ├── _install_bootstrap_script()
        │       │   │   └── 复制其他运行时文件
        │       │   │
        │       │   └── container.start()            主容器
        │       │       └── bootstrap.sh
        │       │           └── execd --init
        │       │               ├── HTTP Server :44772
        │       │               └── sleep infinity
        │       │
        │       ├── release_port_bindings()
        │       ├── _schedule_expiration()
        │       └── return CreateSandboxResponse
        │
        └── await future
            ├── 成功 → HTTP 202
            └── 失败 → HTTPException → HTTP 503 等
```





```python
POST /v1/sandboxes

{
    "image": {"uri": "ubuntu:24.04"},
    "entrypoint": ["sleep", "infinity"],
    "timeout": 3600,
    "resourceLimits": {"cpu": "1", "memory": "512Mi"}
}

1. 请求经过 FastAPI 中间件
   1.1 HttpMetricsMiddleware 记录请求指标
   1.2 ConcurrencyLimitMiddleware 检查并发请求数量，超过限制返回 503
   1.3 RequestIdMiddleware 获取或生成 request_id，放入当前请求上下文
   1.4 经过 HTTP tracing、CORS 中间件
   1.5 AuthMiddleware 校验请求头中的 API Key，校验失败返回 401

2. FastAPI 匹配路由，将请求体解析为 CreateSandboxRequest，校验请求参数

   @router.post("/sandboxes", status_code=202)
   async def create_sandbox(request: CreateSandboxRequest, x_request_id):

       2.1 validate_extensions(request.extensions)
           validate_renew_policy_conflict(...)
           normalize_network_policy_actions(...)
           校验扩展参数、续期策略，规范化网络策略

       2.2 request = await resolve_sandbox_image_from_request(request)
           if 使用 snapshotId 创建沙箱:
               查询快照记录，解析出对应的镜像
           当前直接使用 image，原样返回 request

       2.3 return await sandbox_service.create_sandbox(request)
           进入 DockerSandboxService.create_sandbox()

           # sandbox_service 在 Server 初始化时通过 create_sandbox_service() 创建
           # 根据 config.runtime.type = "docker" 选择 DockerSandboxService

           1. 校验 Docker 运行时是否支持当前请求
              检查 lifecycle、poolRef、entrypoint、metadata、platform、timeout 等参数
              检查是否支持请求中的安全访问和网络策略

           2. resource_limits = self._prepare_resource_limits(request) → self._resolve_resource_limits(request) 将用户传入的资源限制转换成 Docker 使用的参数
                  mem_limit = 536870912
                  nano_cpus = 1000000000
                  gpu_count = None
                  disk_quota = None

           3. self._validate_volume_definitions(request) 校验挂载卷定义
              await asyncio.to_thread(self._validate_network_exists)将 Docker 网络检查交给线程池，等待检查完成(当前使用内置 bridge 网络，直接通过;还有自定义网络)

           4. sandbox_env, egress_env = split_egress_env(request.env) 沙箱环境变量和 egress 环境变量

           5. sandbox_id, created_at, expires_at = self._prepare_creation_context(request)
              5.1 sandbox_id = str(uuid4())
              5.2 created_at = datetime.now(UTC)
              5.3 expires_at = created_at + 3600s

           6. loop = asyncio.get_running_loop()
              future: asyncio.Future[CreateSandboxResponse] = loop.create_future() 有PENDING,FINISHED(正常 & 异常）,CANCELLED
              创建 Future，用来接收 Docker 工作线程的执行结果

           7. Thread(target=_run, daemon=True).start()
              启动独立工作线程执行阻塞的 Docker API 操作
              从这里开始 7.A 和 7.B 并发推进，两边通过 future 交接结果

              7.A FastAPI 事件循环中的当前请求协程
                  return await future

              7.B Docker 工作线程执行 _run()

                  auto_created_volumes = []
                  try:
                      7.1 pvc_inspect_cache, auto_created_volumes = self._validate_volumes(request)
                          检查宿主机目录、Docker Volume 等挂载资源，需要时创建卷，当前请求没有挂载卷，返回 {}, []

                      7.2 result = self._provision_sandbox(sandbox_id, request, created_at, expires_at,
                              resource_limits, pvc_inspect_cache, auto_created_volumes, sandbox_env, egress_env)真正执行沙箱创建操作

                          1. labels, environment = self._build_labels_and_env(...)

                             1.1 将 sandbox_id、过期时间、metadata 等写入 Docker labels
                                 labels[SANDBOX_ID_LABEL] = sandbox_id
                                 labels[SANDBOX_EXPIRES_AT_LABEL] = expires_at
                                 labels[SANDBOX_CREATED_AT_LABEL] = created_at

                             1.2 合并服务端配置和用户传入的环境变量
                                 environment.append("EXECD_INIT=1")
                                 environment.append(f"OPENSANDBOX_ID={sandbox_id}")

                          2. image_uri, auth_config = self._resolve_image_auth(request, sandbox_id)
                             2.1 image_uri = "ubuntu:24.04"
                                 获取镜像仓库认证信息

                             2.2 self._ensure_image_available(image_uri, auth_config, ...)
                                 image = docker_client.images.get(image_uri)
                                 if 本地没有镜像 or 镜像平台与目标平台不匹配: self._pull_image(...) 拉取目标平台的镜像
                                 else: 复用本地镜像

                          3. attach_egress = bool(request.network_policy) or forward_mode
                             当前没有配置网络策略，也没有启用 forward 模式，不创建 egress sidecar

                          4. ossfs_mount_keys = _prepare_ossfs_mounts(request.volumes)
                             volume_binds = _build_volume_binds(...)
                             准备宿主机目录和挂载卷映射，当前为空

                          5. host_config_kwargs = _base_host_config_kwargs(...)
                             组装内存限制、CPU 限制、网络模式、容器安全配置等参数

                          6. exposed_ports = ["44772", "8080"]

                             if network_mode != "host":
                                 port_bindings = allocate_port_bindings(exposed_ports, ...)

                                 6.1 在配置的宿主机端口范围内随机选择端口
                                 6.2 socket.bind() 探测端口是否可用
                                 6.3 加锁，将可用端口登记到 _RESERVED_HOST_PORTS
                                     避免并发创建请求分配到相同端口

                                 假设本次分配结果为:
                                     宿主机 42101 → 容器 44772  execd
                                     宿主机 42102 → 容器 8080   HTTP 服务

                                 将端口映射写入 host_config_kwargs 和 Docker labels

                          7. try:
                                 for attempt in range(MAX_PORT_PUBLISH_ATTEMPTS): 最多尝试 3 次
                                     try:
                                         created_container = _create_and_start_container(...)

                                             1. bootstrap_command = normalize_bootstrap_command(...)当前为 ["sleep", "infinity"] 等价sleep infinity
                                                host_config = docker_client.api.create_host_config(...) 根据前面的配置生成 Docker API 使用的 HostConfig

                                             2. try:
                                                    2.1 response = docker_client.api.create_container(
                                                            image="ubuntu:24.04",
                                                            name=f"sandbox-{sandbox_id}",
                                                            entrypoint=["/opt/opensandbox/bootstrap.sh"],
                                                            command=["sleep", "infinity"],
                                                            environment=environment,
                                                            labels=labels,
                                                            host_config=host_config,
                                                        )创建用户指定镜像的主容器，暂时不启动

                                                    2.2 container_id = response.get("Id")
                                                        container = docker_client.containers.get(container_id)获取主容器对象

                                                    2.3 runtime_platform = _resolve_platform_for_container(...) 读取主容器镜像的平台信息，linux/amd64
                                                    2.4 _prepare_sandbox_runtime(container, sandbox_id, runtime_platform) 向主容器中注入OpenSandbox环境

                                                        1. _copy_execd_to_container(container, sandbox_id, platform)

                                                           1.1 archive = _fetch_execd_archive(platform)获取 execd 的 tar 包

                                                               1. cache_key = self._normalize_platform_key(platform) 第一次缓存检查

                                                                  if cache_key in self._execd_archive_cache:
                                                                      return self._execd_archive_cache[cache_key] 直接复用 Server 内存中的 execd 文件

                                                               2. with self._execd_archive_lock:获取 execd 缓存初始化锁

                                                                  2.1 if cache_key in self._execd_archive_cache: 第二次缓存检查（保证绝对安全）
                                                                          return self._execd_archive_cache[cache_key]
                                                                      # 等待锁期间，其他线程可能已经完成缓存初始化

                                                                  2.2 temp_container = None 初始化临时容器变量

                                                                  2.3 try:
                                                                          self._ensure_image_available(self.execd_image, ...)确保本地有对应平台的 execd 镜像

                                                                          temp_container = docker_client.containers.create(
                                                                              image=self.execd_image,
                                                                              name=f"sandbox-execd-{uuid4()}",
                                                                              command=["tail", "-f", "/dev/null"],
                                                                              detach=True,
                                                                              auto_remove=False,
                                                                              network_mode=self.network_mode,
                                                                          )创建一个专门用于提取运行时文件的临时容器

                                                                          temp_container.start()启动临时容器
                                                                          temp_container.reload()从 Docker daemon 刷新临时容器状态

                                                                      except DockerException as exc:
                                                                          raise HTTPException(status_code=503, code=EXECD_START_FAILED)

                                                                  2.4 try:
                                                                          stream, _ = temp_container.get_archive("/execd")
                                                                          data = b"".join(stream)读取 execd 二进制文件的 tar 数据流

                                                                          stream, _ = temp_container.get_archive("/bootstrap.sh")
                                                                          self._bootstrap_script_cache[cache_key] = b"".join(stream)

                                                                          从同一个临时容器中读取并缓存bwrap,opensandbox-session-gate, opensandbox-launcher

                                                                      except DockerException as exc:
                                                                          # 读取运行时文件失败，抛出 HTTP 500
                                                                      finally:
                                                                          if temp_container:
                                                                              try:
                                                                                  temp_container.remove(force=True)删除提取文件用的临时容器
                                                                              except DockerException:
                                                                                  # 记录清理失败日志

                                                                  2.5 _execd_archive_cache[cache_key] = data 将 execd tar 包写入 Server 进程的内存缓存

                                                                  2.6 return data 释放 _execd_archive_lock

                                                           1.2 self._ensure_directory(container, "/opt/opensandbox", ...)在内存中构造包含目标目录的 tar 包
                                                               container.put_archive(path="/", data=tar_bytes) 在主容器中创建 /opt/opensandbox 目录

                                                           1.3 container.put_archive(path="/opt/opensandbox", data=archive)
                                                               将 execd 文件解压到主容器中,得到 /opt/opensandbox/execd

                                                        2. self._install_bootstrap_script(container, sandbox_id, platform)
                                                           archive = self._bootstrap_script_cache.get(cache_key)
                                                           container.put_archive(path="/opt/opensandbox", data=archive)
                                                           将缓存中的 bootstrap.sh 复制进主容器

                                                        3. self._copy_bwrap_to_container(...)
                                                           self._copy_session_gate_to_container(...)
                                                           self._copy_launcher_to_container(...)
                                                           将其余可用的运行时辅助程序复制进主容器

                                                    2.5 container.start()
                                                        Docker daemon 启动主容器，从这里开始，容器内进程启动和 Server 的请求收尾独立推进

                                                        主容器执行 Docker Entrypoint:
                                                        /opt/opensandbox/bootstrap.sh sleep infinity

                                                        1. EXECD="/opt/opensandbox/execd" 准备 execd 使用的环境变量和环境文件

                                                        2. if EXECD_INIT=1:
                                                               exec "$EXECD" --init -- "$@"
                                                               实际执行 /opt/opensandbox/execd --init -- sleep infinity
                                                               execd 替换 bootstrap.sh，成为容器中的 PID 1

                                                        3. 进入 Go 的 main() → run(...) 读取启动参数和配置，初始化资源采样、命令执行器

                                                        4. startInitEntrypoint = runtime.PrepareInitMode(...)
                                                           启动子进程回收、信号转发 goroutine，返回启动用户 entrypoint 的函数

                                                        5. engine = web.NewRouter(...)
                                                           runHTTPServer(...)

                                                               listener = net.Listen("tcp4", ":44772")

                                                               5.A 启动 goroutine 执行 server.Serve(listener) 启动 HTTP 服务
                                                                   
                                                               5.B startup() 启动用户指定的进程
                                                                   startLifecycle(...)
                                                                   startInitEntrypoint(flag.Args())
                                                                       → launchUserEntrypoint(...)
                                                                       → launchEntrypoint(...)
                                                                       → exec.Command("sleep", "infinity")
                                                                       启动用户指定的进程
                                                                       启动 goroutine 等待用户进程退出

                                                                   initManager.MarkReady()

                                                    2.6 return container

                                                except Exception as exc:
                                                    # 清理创建失败的主容器，继续抛出异常，这里只持有主容器的引用, 无法清理 _fetch_execd_archive() 中泄漏的临时容器

                                         break  主容器创建成功，退出重试循环

                                     except Exception as exc:
                                         # 如果是宿主机端口冲突且还有重试次数，重新分配端口并更新 HostConfig 和 labels 后重试，否则继续抛出异常
                             except Exception:
                                 # 清理已经准备好的 sidecar、挂载资源和托管卷，继续抛出异常

                             finally:
                                 release_port_bindings(reserved_port_bindings) 
                                    创建容器前预留端口是为了防止并发分配冲突，创建成功后由 Docker 接管端口映射，失败则无需继续预留，因此统一清除内存中的预留记录           

                          8. status_info = SandboxStatus(
                                 state="Running",
                                 reason="CONTAINER_RUNNING",
                                 last_transition_at=created_at
                             )

                          9. if expires_at is not None:
                                 self._schedule_expiration(sandbox_id, expires_at)

                                 9.1 delay = max(0, expires_at - 当前时间)
                                 9.2 timer = Timer(delay, self._expire_sandbox, args=(sandbox_id,))

                                 9.3 with self._expiration_lock:
                                         self._sandbox_expirations[sandbox_id] = expires_at
                                         self._expiration_timers[sandbox_id] = timer

                                 9.4 timer.start()
                                     启动独立定时器线程，等待沙箱到期
                                     到期后执行 _expire_sandbox(sandbox_id) 回收沙箱

                         10. return CreateSandboxResponse(
                                 id=sandbox_id,
                                 status=status_info,
                                 metadata=request.metadata,
                                 expiresAt=expires_at,
                                 createdAt=created_at,
                                 entrypoint=request.entrypoint,
                                 ...
                             )

                      7.3 loop.call_soon_threadsafe(future.set_result, result)
                          将创建结果提交给 FastAPI 事件循环,asyncio.Future 本身不是线程安全的,它属于前面获取的事件循环，而当前执行 _run() 的是另一个工作线程。

                  except BaseException as exc:
                      # 兜底清理创建过程中产生的托管卷
                      loop.call_soon_threadsafe(future.set_exception, exc)将创建失败的异常提交给 FastAPI 事件循环

                  7.4 Docker 工作线程结束

           8. FastAPI 事件循环执行 future.set_result 或 future.set_exception
              Future 从 PENDING 变为 FINISHED, 7.A 中挂起的请求协程恢复执行
              if future 成功:  return CreateSandboxResponse
              else:
                  # await future 重新抛出工作线程传回的异常

3. FastAPI 处理本次请求的结果

   3.1 if 创建成功:
           将 CreateSandboxResponse 序列化为 JSON
           return HTTP 202

       else:
           # 全局异常处理器将 HTTPException 转换成统一的错误响应

   3.2 中间件设置响应头 X-Request-ID、Date，记录请求指标，释放并发额度

   3.3 客户端收到响应，本次 HTTP 请求结束
```

