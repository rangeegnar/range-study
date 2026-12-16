# 1. Docker 沙箱创建链路

**入口**：客户端发送 `POST /v1/sandboxes`。Server 创建运行用户任务的主容器，向里面复制 `execd` 等运行时文件，再启动主容器。

**Issue：为什么创建沙箱失败后，Docker 里还会留下一个 `sandbox-execd-*` 容器？**

第一次为某个平台准备 `execd` 时，Server 会额外创建一个临时容器来取文件。原来的 `finally` 只包住了读取文件的那段代码。如果临时容器已经创建成功，但 `start()` 或 `reload()` 抛出异常，程序还没进入这个 `try / finally` 就返回了错误。外层只持有主容器的引用，清理主容器时不会顺带删除这个临时容器。

**PR：创建临时容器成功后，立即登记清理动作。**

在 `runtime.py` 的 `_fetch_execd_archive()` 中，用 `ExitStack` 管理临时容器。`containers.create()` 一返回，就用 `cleanup.callback(...)` 登记删除操作，然后才执行 `start()` 和 `reload()`。正常返回、启动失败或读取失败都会触发清理。如果删除时 Docker 又报错，只记录警告，保留原来的异常。

## 1.1 调用树

```python
POST /v1/sandboxes                                     
│
├── HTTP Middleware                                     
├── CreateSandboxRequest                                将请求体解析为 Python 对象并校验参数格式
│
└── lifecycle.create_sandbox()                          API 路由入口，校验业务参数并将请求交给沙箱服务
    └── DockerSandboxService.create_sandbox()           进入 Docker 后端的沙箱创建逻辑
        ├── 参数校验 ，检查镜像、启动命令、超时时间、资源限制和网络配置
        ├── _prepare_creation_context()                 生成 sandbox_id、创建时间和过期时间
        ├── future = loop.create_future()               创建 Future，用于接收 Docker 工作线程返回的结果或异常
        │
        ├── Thread(target=_run).start()                 启动独立工作线程，避免阻塞 FastAPI 事件循环
        │   ├── _validate_volumes()                     	检查挂载目录和 Docker Volume，必要时创建托管卷
        │   ├── _provision_sandbox()                    	准备运行环境并真正执行沙箱容器的创建和启动
        │   │   ├── _build_labels_and_env()             		构建 Docker 容器标签和环境变量
        │   │   ├── _resolve_image_auth()               		获取镜像仓库认证信息，确保目标镜像在本地可用
        │   │   ├── _prepare_ossfs_mounts()             		准备 OSSFS 挂载并登记引用计数，本例没有挂载卷
        │   │   ├── allocate_port_bindings()            		分配宿主机可用端口，建立与容器端口的映射关系
        │   │   │
        │   │   ├── _create_and_start_container()       		1. 创建主容器（包含注入 OpenSandbox 运行时） 2.启动容器
        │   │   │   ├── api.create_container()          			创建主容器
        │   │   │   ├── _prepare_sandbox_runtime()      				在主容器启动前准备 execd 和其他运行时文件
        │   │   │   │   ├── _copy_execd_to_container() 						
        │   │   │   │   │   ├── _fetch_execd_archive()获取与目标平台匹配的 execd tar 归档数据
        │   │   │   │   │   │   ├── 按平台查缓存，如果内存中已有对应平台的归档数据则直接返回
        │   │   │   │   │   │   └── 获取缓存锁，进入 ExitStack，再查一次缓存，防止并发重复初始化，并统一管理资源清理
        │   │   │   │   │   │       ├── containers.create()使用 execd 镜像创建用于提取运行时文件的临时容器
        │   │   │   │   │   │       ├── cleanup.callback(...) # pr 立即登记删除回调
        │   │   │   │   │   │       ├── start() → reload()        启动临时容器并刷新容器状态，Docker 操作失败返回 503
        │   │   │   │   │   │       ├── get_archive() → 写入缓存  提取 execd 等运行时文件并缓存，读取必需文件失败返回 500
        │   │   │   │   │   │       └── 退出 ExitStack             无论正常返回还是抛出异常，都执行已登记的清理回调pr
        │   │   │   │   │   │           └── _remove_execd_cache_container()  负责清理临时容器，清理失败时保留原始异常
        │   │   │   │   │   │               └── remove(force=True)         强制删除用于提取运行时文件的临时容器
        │   │   │   │   │   └── put_archive()          将 execd 归档数据写入并解压到主容器的 /opt/opensandbox 目录
        │   │   │   │   ├── _install_bootstrap_script() 将 bootstrap.sh 启动脚本复制到主容器
        │   │   │   │   └── 复制其他运行时文件          将可用的 bwrap、session-gate、launcher 等辅助程序复制到主容器
        │   │   │   │
        │   │   │   └── container.start()              启动已经完成运行时注入的主容器
        │   │   │       └── bootstrap.sh               作为容器入口脚本，准备环境变量并启动 execd
        │   │   │           └── execd --init           execd 成为容器内的 PID 1，负责子进程管理和信号转发
        │   │   │               ├── HTTP Server :44772 启动 HTTP 服务，接收命令执行、文件操作等请求
        │   │   │               └── sleep infinity     启动用户指定的业务进程，本例通过无限等待保持沙箱运行
        │   │   │
        │   │   ├── finally: release_port_bindings()   无论创建成功还是失败，都释放 Server 内存中的端口预留记录
        │   │   ├── _schedule_expiration()             如果设置了过期时间，则启动定时器，到期后自动回收沙箱
        │   │   └── return CreateSandboxResponse       构造并返回包含沙箱 ID、运行状态、创建时间和过期时间的响应对象
        │   └── loop.call_soon_threadsafe(...)         将工作线程的执行结果或异常安全地提交给 FastAPI 事件循环
        └── await future                               
            ├── 成功 → HTTP 202                         将 CreateSandboxResponse 序列化为 JSON 返回客户端
            └── 失败 → HTTPException → HTTP 503 等      根据具体异常生成对应的 HTTP 错误响应并返回客户端
```

## 1.2 主流程

本例使用 Linux Docker、bridge 网络，`execd` 作为 PID 1。第一次创建这个平台的沙箱，内存里还没有 `execd` 缓存。

```text
POST /v1/sandboxes

{
    "image": {"uri": "ubuntu:24.04"},
    "entrypoint": ["sleep", "infinity"],
    "timeout": 3600,
    "resourceLimits": {"cpu": "1", "memory": "512Mi"}
}

1. 请求经过 FastAPI 中间件
   1.1 HttpMetricsMiddleware 记录请求指标
   1.2 配置了并发上限时，ConcurrencyLimitMiddleware 检查并发请求数量，超过限制返回 503
   1.3 RequestIdMiddleware 获取或生成 request_id，放入当前请求上下文
   1.4 经过 HTTP tracing、CORS 中间件
   1.5 启用 API Key 认证时，AuthMiddleware 校验请求头中的 API Key，校验失败返回 401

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
                  mem_limit = 536870912, nano_cpus = 1000000000, gpu_count = None, disk_quota = None

           3. self._validate_volume_definitions(request) 校验挂载卷定义
              await asyncio.to_thread(self._validate_network_exists) 将 Docker 网络检查交给线程池，等待检查完成(当前使用内置 bridge 网络，直接通过;还有自定义网络)

           4. sandbox_env, egress_env = split_egress_env(request.env) 沙箱环境变量和 egress 环境变量

           5. sandbox_id, created_at, expires_at = self._prepare_creation_context(request)
              5.1 sandbox_id = self.generate_sandbox_id() 生成 UUID
              5.2 created_at = datetime.now(UTC)
              5.3 expires_at = created_at + 3600s

           6. loop = asyncio.get_running_loop()
              future = loop.create_future()  请求协程通过这个 Future 接收 Docker 工作线程的结果或异常

           7. Thread(target=_run, daemon=True).start()
              启动独立工作线程执行阻塞的 Docker API 操作
              从这里开始 7.A 和 7.B 并发推进，两边通过 future 交接结果

              7.A FastAPI 事件循环中的当前请求协程
                  return await future

              7.B Docker 工作线程执行 _run()

                  auto_created_volumes = []
                  try:
                      7.1 pvc_inspect_cache, auto_created_volumes = self._validate_volumes(request, sandbox_id)
                          检查宿主机目录、Docker Volume 等挂载资源，需要时创建卷，当前请求没有挂载卷，返回 {}, []

                      7.2 result = self._provision_sandbox(sandbox_id, request, created_at, expires_at,
                              resource_limits, pvc_inspect_cache, auto_created_volumes, sandbox_env=sandbox_env, egress_env=egress_env) 实际创建沙箱

                          1. labels, environment = self._build_labels_and_env(...)

                             1.1 将 sandbox_id、过期时间、metadata 等写入 Docker labels
                                 labels[SANDBOX_ID_LABEL] = sandbox_id
                                 labels[SANDBOX_EXPIRES_AT_LABEL] = expires_at.isoformat()
                                 返回后，_provision_sandbox() 再补上 created_at.isoformat()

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

                          4. ossfs_mount_keys = self._prepare_ossfs_mounts(request.volumes)
                             本例没有传 volumes，返回 []，不会增加 OSSFS 引用。
                             如果有 OSSFS 卷，按宿主机挂载路径去重，每条路径在这个沙箱中只计一次。
                             if ossfs_mount_keys:
                                 labels[SANDBOX_OSSFS_MOUNTS_LABEL] = json.dumps(ossfs_mount_keys)
                                 第 2 节重启时就是从这个标签读回挂载路径。
                             volume_binds = self._build_volume_binds(...) 准备容器挂载映射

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

                                             1. bootstrap_command = normalize_bootstrap_command(...) 当前为 ["sleep", "infinity"]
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
                                                        ) 创建用户指定镜像的主容器，暂时不启动

                                                    2.2 container_id = response.get("Id")
                                                        container = docker_client.containers.get(container_id) 获取主容器对象

                                                    2.3 runtime_platform = _resolve_platform_for_container(...) 读取主容器镜像的平台信息，linux/amd64
                                                    2.4 _prepare_sandbox_runtime(container, sandbox_id, runtime_platform) 向主容器中注入 OpenSandbox 运行时

                                                        1. _copy_execd_to_container(container, sandbox_id, platform)

                                                           1.1 archive = self._fetch_execd_archive(platform) 获取 execd 的 tar 包

                                                               1. cache_key = self._normalize_platform_key(platform)
                                                                  if cache_key in self._execd_archive_cache:
                                                                      return self._execd_archive_cache[cache_key]

                                                               2. with self._execd_archive_lock, ExitStack() as cleanup:

                                                                      2.1 if cache_key in self._execd_archive_cache:
                                                                              return self._execd_archive_cache[cache_key]
                                                                          等锁期间其他线程可能已经填好缓存，此时不创建临时容器。

                                                                      2.2 try:
                                                                              self._ensure_image_available(self.execd_image, ...)
                                                                              temp_container = self.docker_client.containers.create(
                                                                                  image=self.execd_image,
                                                                                  name=f"sandbox-execd-{uuid4()}",
                                                                                  command=["tail", "-f", "/dev/null"],
                                                                                  detach=True, auto_remove=False, ...
                                                                              )

                                                                              cleanup.callback(self._remove_execd_cache_container, temp_container)
                                                                              #pr: 在 start() 前登记回调，退出 with 时才删除临时容器。

                                                                              temp_container.start()
                                                                              temp_container.reload() 从 Docker 刷新容器状态

                                                                          except DockerException as exc:
                                                                              raise HTTPException(503, EXECD_START_FAILED) from exc
                                                                              如果已经登记回调，退出 with 时先执行清理，不再读取文件。

                                                                      2.3 try:
                                                                              stream, _ = temp_container.get_archive("/execd")
                                                                              data = b"".join(stream)
                                                                              读取并缓存 /bootstrap.sh 及镜像中可用的辅助程序。

                                                                          except DockerException as exc:
                                                                              raise HTTPException(500, EXECD_DISTRIBUTION_FAILED) from exc

                                                                      2.4 self._execd_archive_cache[cache_key] = data
                                                                          return data

                                                               3. 退出 with 时，ExitStack 先执行已登记的回调，再释放缓存锁。
                                                                  _remove_execd_cache_container(temp_container)
                                                                      try:
                                                                          temp_container.remove(force=True)
                                                                      except DockerException:
                                                                          #pr: 删除失败只记警告，保留原始异常。

                                                                  成功时把 data 交给调用方，继续 1.2。
                                                                  失败时异常回到 _create_and_start_container()，转到它的 except。

                                                           1.2 self._ensure_directory(container, "/opt/opensandbox", ...) 在内存中构造包含目标目录的 tar 包
                                                               container.put_archive(path="/", data=tar_bytes) 在主容器中创建 /opt/opensandbox 目录

                                                           1.3 container.put_archive(path="/opt/opensandbox", data=archive)
                                                               将 execd 文件解压到主容器中，得到 /opt/opensandbox/execd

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
                                                    若主容器已经创建，尝试按容器对象或 ID 强制删除主容器。
                                                    临时容器由内层 ExitStack 负责。已有的 HTTPException 原样抛出。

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

                                 9.1 delay = max(0, (expires_at - 当前时间).total_seconds())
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

                      7.3 loop.call_soon_threadsafe(future.set_result, result) Future 属于 FastAPI 事件循环，工作线程将写入结果的操作交回事件循环。

                  except BaseException as exc:
                      # 兜底清理创建过程中产生的托管卷
                      loop.call_soon_threadsafe(future.set_exception, exc) 将创建失败的异常提交给 FastAPI 事件循环

                  7.4 Docker 工作线程结束

           8. FastAPI 事件循环执行 future.set_result 或 future.set_exception
              Future 从 PENDING 变为 FINISHED，7.A 中挂起的请求协程恢复执行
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





# 2.docker沙箱关闭链路

## 2.1调用树

```python
POST /v1/sandboxes/{sandbox_id}/pause                   用户请求暂停沙箱，本例包含一个主容器和一个 egress sidecar
│
├── HTTP Middleware                                    请求 ID、日志追踪、并发限制、身份认证等
├── FastAPI 解析路径参数 sandbox_id
├── run_in_threadpool()                                将同步路由交给工作线程执行，避免阻塞事件循环
│
└── lifecycle.pause_sandbox()                          API 路由入口
    └── DockerSandboxService.pause_sandbox()
        ├── _sandbox_lifecycle_lock(sandbox_id)         获取当前沙箱的生命周期锁
        │   ├── _lifecycle_locks_guard                 保护生命周期锁的查询和创建
        │   ├── _lifecycle_locks.get(sandbox_id)       获取已有锁，不存在则创建 Lock()
        │   └── with lock                              等待同一沙箱的其他生命周期操作结束
        │
        └── _pause_sandbox_locked()
            ├── _get_container_by_sandbox_id()         查询沙箱主容器
            │   ├── containers.get("sandbox-{id}")     优先通过确定的容器名称查询
            │   │   └── api.inspect_container()
            │   │       └── GET /containers/{id}/json 获取容器详细信息
            │   ├── 校验 SANDBOX_ID_LABEL              确认容器属于目标沙箱
            │   ├── containers.list(filters=...)       名称查询未命中时，通过 Label 查找
            │   └── 未找到 → HTTP 404
            │
            ├── 检查主容器 State
            │   ├── Running=True 且 Paused=False       允许执行暂停
            │   └── 容器未运行或已经暂停
            │       ├── _pending_sidecar_pauses.get()  #pr: 查询上次暂停是否存在尚未完成的 sidecar 操作
            │       ├── 校验主容器 ID 和暂停状态         #pr: 确认仍然是原来的主容器
            │       ├── _reconcile_sidecar_pause()     #pr: 尝试补齐上次未完成的暂停操作
            │       │   ├── 成功补齐 → HTTP 202         #pr: 不重复暂停主容器
            │       │   └── 无法确认 → HTTP 500         #pr: 保留待处理记录
            │       └── 其他情况 → HTTP 409             沙箱不处于可暂停状态
            │
            ├── 读取容器 Labels
            │   └── egress_expected                    判断当前沙箱是否应该存在 egress sidecar
            │
            ├── _get_egress_sidecars()                 查询与沙箱关联的辅助容器
            │   └── containers.list(all=True, filters={"label": ...})
            │       ├── GET /containers/json           根据 EGRESS_SIDECAR_LABEL 筛选容器
            │       └── containers.get(id)             获取每个辅助容器的详细状态
            │
            ├── container.pause()                      先暂停主容器，停止沙箱内的业务进程
            │   └── api.pause(container.id)
            │       └── POST /containers/{id}/pause    Docker Engine 冻结容器内的进程
            │           ├── 成功 → HTTP 204
            │           └── DockerException
            │               ├── _raise_if_lifecycle_race()
            │               │   ├── 容器已经删除 → HTTP 404
            │               │   └── 已暂停等已知状态冲突 → HTTP 409
            │               └── 其他失败 → HTTP 500
            │
            ├── _pending_sidecar_pauses.pop()          #pr: 清除之前遗留的暂停补偿记录
            │
            ├── _persist_transition(id, "Paused")      记录主容器进入暂停状态的时间
            │   └── DockerMetadataStore.set_transition()
            │       ├── 获取元数据写入锁
            │       └── _write_file()
            │           ├── 写入临时 JSON 文件          保存 state 和 last_transition_at
            │           └── tmp.replace(path)          原子替换正式元数据文件
            │
            ├── 检查 egress_expected and not sidecars
            │   └── 应存在但未找到 → HTTP 500           保持主容器暂停，不继续执行
            │
            ├── was_paused = {id: Paused}              #pr: 保存每个 sidecar 操作前的暂停状态及原始 ID
            ├── paused_sidecars = []                   记录本次已经成功暂停的辅助容器
            │
            ├── try: 遍历 sidecars
            │   ├── 已经暂停 → continue                跳过原本就已暂停的容器
            │   ├── 未运行 → raise DockerException
            │   ├── sidecar.pause()                    再暂停辅助容器
            │   │   └── api.pause(sidecar.id)
            │   │       └── POST /containers/{id}/pause
            │   └── paused_sidecars.append(sidecar)    登记本次成功暂停的辅助容器
            │
            ├── except DockerException                 Docker 明确返回操作失败
            │   ├── reversed(paused_sidecars)          逆序遍历本次已暂停的辅助容器
            │   │   └── paused_sidecar.unpause()       恢复本次已经暂停的辅助容器
            │   ├── container.unpause()                回滚主容器的暂停操作
            │   │   └── POST /containers/{id}/unpause
            │   ├── _persist_transition("Running")     主容器回滚成功后更新时间戳
            │   ├── rollback_errors                    收集回滚过程中出现的异常
            │   └── raise HTTPException → HTTP 500
            │
            ├── except _PAUSE_TRANSPORT_ERRORS         #pr: 捕获断连、超时、分块传输异常等结果不确定的错误
            │   ├── _pending_sidecar_pauses[id]        #pr: 保存主容器 ID 和 sidecar 原始暂停状态
            │   │
            │   └── _reconcile_sidecar_pause()         #pr: 根据 Docker 实际状态决定是否补做暂停
            │       ├── running_sidecars()             #pr: 第一轮重新检查容器状态
            │       │   ├── inspect_original(main_id)  #pr: 按原始 ID 查询主容器
            │       │   │   ├── containers.get(id)
            │       │   │   │   └── GET /containers/{id}/json
            │       │   │   ├── 校验 ID、Running、Paused、Restarting、Dead、Status
            │       │   │   └── 主容器不再暂停 → 抛出异常
            │       │   │
            │       │   └── 遍历原始 sidecar ID
            │       │       ├── inspect_original(sidecar_id)
            │       │       ├── 当前已暂停 → continue       #pr: 请求实际执行成功，只是响应丢失
            │       │       ├── 原本已暂停但现在运行 → 异常   #pr: 不擅自改变非本次操作造成的状态
            │       │       └── 当前仍运行 → running.append()
            │       │
            │       ├── 遍历 running                    #pr: 只对尚未暂停的辅助容器补做一次
            │       │   └── sidecar.pause()
            │       │       ├── 成功 → 继续
            │       │       ├── 409 already paused     #pr: 原请求可能延迟完成，继续复查
            │       │       ├── 再次传输异常 → break     #pr: 停止补做，进入状态复查
            │       │       └── 其他明确错误 → 抛出异常
            │       │
            │       ├── running_sidecars()             #pr: 发生补做后，再次查询双方实际状态
            │       │   ├── 仍有 sidecar 运行 → HTTP 500，保留待处理记录
            │       │   └── 无法确认状态 → HTTP 500，保留待处理记录
            │       │
            │       ├── _pending_sidecar_pauses.pop()   #pr: 确认全部暂停后清除待处理记录
            │       └── return bool(running)           #pr: 返回本次是否进行了补做
            │
            └── 退出 _sandbox_lifecycle_lock()         无论成功还是异常，释放当前沙箱的生命周期锁
                ├── 成功 → HTTP 202                    返回空响应
                └── 失败 → HTTPException               返回对应的 404、409、500 等错误


GET /v1/sandboxes/{sandbox_id}                         用户查询暂停后的沙箱状态
│
└── lifecycle.get_sandbox()
    └── DockerSandboxService.get_sandbox()
        ├── _get_container_by_sandbox_id()             重新查询主容器
        └── _container_to_sandbox()
            ├── _container_lifecycle_state()           根据主容器状态判断 Running / Paused
            ├── _metadata_store.get_transition_time()  获取与当前状态匹配的转换时间
            ├── _get_tracked_expiration()              获取过期时间
            ├── 构建 SandboxStatus 和 Sandbox
            └── HTTP 200                               返回沙箱信息，仅根据主容器判断运行状态


POST /v1/sandboxes/{sandbox_id}/resume                 用户请求恢复沙箱
│
├── HTTP Middleware
├── ResumeSandboxRequest                               可选请求体
│
└── lifecycle.resume_sandbox()
    ├── 检查 request.timeout                           不支持显式设置恢复超时时间，否则返回 400
    │
    └── DockerSandboxService.resume_sandbox()
        ├── _sandbox_lifecycle_lock(sandbox_id)         获取同一把生命周期锁
        │
        └── _resume_sandbox_locked()
            ├── _get_container_by_sandbox_id()         查询主容器
            ├── 检查 State.Paused
            │   └── 未暂停 → HTTP 409
            │
            ├── 读取 Labels，判断 egress_expected
            ├── _get_egress_sidecars()                 获取辅助容器
            ├── 应存在但未找到 → HTTP 500               保持主容器暂停
            │
            ├── resumed_sidecars = []                  记录本次成功恢复的辅助容器
            ├── resuming_main = False                  标记当前是否正在恢复主容器
            │
            ├── try:
            │   ├── 遍历 sidecars
            │   │   ├── 已经运行 → continue
            │   │   ├── 未暂停且未运行 → DockerException
            │   │   ├── sidecar.unpause()              先恢复辅助容器
            │   │   │   └── api.unpause(sidecar.id)
            │   │   │       └── POST /containers/{id}/unpause
            │   │   └── resumed_sidecars.append()
            │   │
            │   ├── resuming_main = True
            │   └── container.unpause()                再恢复主容器
            │       └── POST /containers/{id}/unpause
            │
            ├── except DockerException
            │   ├── reversed(resumed_sidecars)
            │   │   └── sidecar.pause()                重新暂停本次已恢复的辅助容器
            │   ├── 收集 rollback_errors
            │   ├── _raise_if_lifecycle_race()         主容器恢复失败且回滚成功时，识别 404/409
            │   └── 其他失败 → HTTP 500
            │
            ├── _pending_sidecar_pauses.pop()          #pr: 恢复成功后清除遗留的暂停补偿记录
            ├── _persist_transition(id, "Running")     持久化恢复时间
            └── 释放生命周期锁 → HTTP 202


沙箱删除时的关联清理
└── _cleanup_egress_sidecar(sandbox_id)
    └── _pending_sidecar_pauses.pop()                  #pr: 删除辅助容器时清除对应的内存记录
```

## 2.2 主流程

```python
1. Server 启动，初始化 Docker 沙箱服务

   1.1 sandbox_service = create_sandbox_service()
       selected_type = active_config.runtime.type
       selected_type == "docker" → DockerSandboxService(config=active_config)

       初始化 Docker SDK 客户端、元数据存储和生命周期锁

       self._pending_sidecar_pauses = {}               #pr: 保存因传输中断而尚未完成的暂停操作

   1.2 app.include_router(router, prefix="/v1")
       注册沙箱暂停、恢复、查询等接口


2. POST /v1/sandboxes/{sandbox_id}/pause               用户请求暂停沙箱

   本例初始状态：
       主容器 main     Running=True，Paused=False
       辅助容器 side   Running=True，Paused=False

   2.1 HTTP Middleware
       执行请求追踪、并发限制、身份认证等操作

   2.2 FastAPI 解析 sandbox_id
       run_in_threadpool() 将同步路由交给工作线程执行

   2.3 lifecycle.pause_sandbox(sandbox_id)
       sandbox_service.pause_sandbox(sandbox_id)


3. DockerSandboxService.pause_sandbox(sandbox_id)

   3.1 with self._sandbox_lifecycle_lock(sandbox_id)

       with self._lifecycle_locks_guard:
           lock = self._lifecycle_locks.get(sandbox_id)

           if lock is None:
               lock = Lock()
               self._lifecycle_locks[sandbox_id] = lock

       with lock:
           获取当前沙箱独立的生命周期锁
           同一沙箱的暂停、恢复、删除等操作需要等待该锁释放

   3.2 self._pause_sandbox_locked(sandbox_id)

       3.2.1 container = self._get_container_by_sandbox_id(sandbox_id)

             containers.get(f"sandbox-{sandbox_id}")
                 api.inspect_container()
                 GET /containers/{id}/json

             if 找到容器且 SANDBOX_ID_LABEL 匹配:
                 return container

             否则通过 Label 查询容器列表

             if 没有找到目标容器:
                 raise HTTPException(404)

             return containers[0]

       3.2.2 state = container.attrs.get("State", {})

             if not state.Running or state.Paused:

                 pending = self._pending_sidecar_pauses.get(sandbox_id)
                                                        #pr: 判断是不是上次暂停未完成后的重复请求

                 if pending 存在
                    and pending[0] == container.id
                    and state.Running
                    and state.Paused:

                     if self._reconcile_sidecar_pause(sandbox_id, *pending):
                         return                         #pr: 成功补齐辅助容器，直接结束本次暂停

                 raise HTTPException(409)
                     SANDBOX_NOT_RUNNING

             本例主容器正在运行且尚未暂停，继续执行

       3.2.3 labels = container.attrs["Config"]["Labels"]
             egress_expected = bool(labels.get(SANDBOX_EGRESS_AUTH_TOKEN_METADATA_KEY))

             判断当前沙箱是否需要配套的 egress sidecar

       3.2.4 sidecars = self._get_egress_sidecars(sandbox_id)

             containers.list(
                 all=True,
                 filters={"label": f"{EGRESS_SIDECAR_LABEL}={sandbox_id}"}
             )

             GET /containers/json                       获取匹配的辅助容器列表
             GET /containers/{id}/json                  获取每个辅助容器的详细状态

             if 查询发生 DockerException:
                 raise HTTPException(500)
                     此时主容器还没有暂停

             本例 sidecars = [side]

       3.2.5 try:
                 container.pause()

                 Docker SDK → api.pause(container.id)
                     POST /containers/{id}/pause
                     Docker Engine 暂停主容器内的所有进程

             except DockerException as exc:
                 self._raise_if_lifecycle_race(sandbox_id, exc, "pause")

                     if DockerNotFound:
                         raise HTTPException(404)

                     if 已知的容器状态冲突:
                         再次查询容器是否存在
                         raise HTTPException(409)

                 其他错误 → raise HTTPException(500)

             当前状态：
                 main = Paused
                 side = Running

       3.2.6 self._pending_sidecar_pauses.pop(sandbox_id, None)
                                                        #pr: 主容器开始新一轮暂停，旧补偿记录失效

       3.2.7 self._persist_transition(sandbox_id, "Paused")

             self._metadata_store.set_transition(
                 sandbox_id, "Paused", datetime.now(timezone.utc)
             )

                 with self._lock:
                     _write_file(path, payload)

                         写入临时 JSON 文件
                         tmp.replace(path) 原子替换正式文件

             保存：
                 {
                     "state": "Paused",
                     "last_transition_at": 当前时间
                 }

             if 持久化发生 OSError:
                 记录 warning，不中断后续 Docker 操作

       3.2.8 if egress_expected and not sidecars:
                 raise HTTPException(500)

             应该存在辅助容器却没有找到时，保持主容器暂停

             如果本来就没有配置 sidecar，后面的循环为空，正常结束

       3.2.9 was_paused = {
                 s.id: s.attrs["State"].get("Paused", False)
                 for s in sidecars
             }                                          #pr: 保存操作前的辅助容器状态，区分原本已暂停和本次暂停

             本例 was_paused = {"side": False}

             paused_sidecars = []
             用于记录本次已经明确暂停成功的辅助容器

       3.2.10 try:
                  for sidecar in sidecars:

                      if sidecar.Paused:
                          continue                      原本已经暂停，不重复操作

                      if not sidecar.Running:
                          raise DockerException

                      sidecar.pause()
                          api.pause(sidecar.id)
                          POST /containers/{id}/pause
                          Docker Engine 暂停辅助容器

                      paused_sidecars.append(sidecar)

              正常执行完成：
                  main = Paused
                  side = Paused

              跳过下面的异常处理，进入第 4 步


       3.2.11 except DockerException as exc:
              Docker 明确返回操作失败，执行原有补偿逻辑

              rollback_errors = []

              for paused_sidecar in reversed(paused_sidecars):
                  try:
                      paused_sidecar.unpause()
                      逆序恢复本次已经暂停成功的辅助容器

                  except DockerException:
                      收集回滚错误

              try:
                  container.unpause()
                  POST /containers/{id}/unpause
                  恢复主容器

              except DockerException:
                  收集主容器回滚错误

              else:
                  self._persist_transition(sandbox_id, "Running")
                  主容器恢复成功，更新状态转换时间

              raise HTTPException(500)
                  SANDBOX_PAUSE_FAILED

              本例如果第二步明确返回 Docker 500，且回滚成功：
                  main = Running
                  side = Running


       3.2.12 except _PAUSE_TRANSPORT_ERRORS:            #pr: 处理无法确定 Docker 是否已经执行暂停的传输异常

              包括：
                  requests.exceptions.ConnectionError
                  requests.exceptions.Timeout
                  requests.exceptions.ChunkedEncodingError
                  TimeoutError

              此时存在两种可能：

                  情况 A：Docker 执行暂停之前发生断连
                      main = Paused
                      side = Running

                  情况 B：Docker 已经执行暂停，但返回响应时断连
                      main = Paused
                      side = Paused

              两种情况抛出的异常可能完全相同，不能直接执行原有回滚逻辑

              self._pending_sidecar_pauses[sandbox_id] = (
                  container.id,
                  was_paused
              )                                         #pr: 记录本次未确认完成的暂停操作

              self._reconcile_sidecar_pause(
                  sandbox_id,
                  container.id,
                  was_paused
              )                                         #pr: 在原生命周期锁内重新检查并补齐状态


              3.2.12.1 running = running_sidecars()      #pr: 第一轮复查

                         inspect_original(main_id)

                             current = self.docker_client.containers.get(main_id)
                                 GET /containers/{main_id}/json

                             获取 Docker 最新状态，不使用之前的缓存对象

                             if 容器 ID 不匹配
                                or Running 不为 True
                                or Paused 不是布尔值
                                or 容器正在重启
                                or 容器已经死亡
                                or Status 与 Paused 状态矛盾:

                                 raise DockerException

                             return current

                         if 主容器不再处于暂停状态:
                             raise DockerException

                         running = []

                         for sidecar_id, previously_paused in was_paused.items():

                             sidecar = inspect_original(sidecar_id)
                                 按原始 ID 重新查询辅助容器

                             if sidecar.Paused:
                                 continue               已经暂停，不需要补做

                             if previously_paused:
                                 raise DockerException  原本已暂停的容器发生了非预期状态变化

                             running.append(sidecar)

                         return running


              3.2.12.2 for sidecar in running:          #pr: 只补做仍然运行的辅助容器

                         try:
                             sidecar.pause()
                             POST /containers/{id}/pause

                         except APIError as exc:

                             if 不是 409 already paused:
                                 raise

                             原请求可能在复查和补做之间执行完成
                             不直接认定成功，继续进行最终复查

                         except _PAUSE_TRANSPORT_ERRORS:
                             break                      再次断连，不进行无限重试


              3.2.12.3 if running and running_sidecars():
                             raise DockerException      #pr: 补做后再次检查，仍有容器运行则失败

                         情况 A：第一次断连发生在执行之前

                             第一轮复查：
                                 main = Paused
                                 side = Running

                             running = [side]
                             sidecar.pause() 补做一次

                             第二轮复查：
                                 main = Paused
                                 side = Paused

                         情况 B：第一次断连发生在执行之后

                             第一轮复查：
                                 main = Paused
                                 side = Paused

                             running = []
                             跳过补做和第二轮复查
                             不执行 container.unpause()


              3.2.12.4 except (DockerException, RequestException, TimeoutError):

                         raise HTTPException(500)
                             SANDBOX_PAUSE_FAILED        #pr: 状态仍不确定时，不盲目恢复主容器

                         保留 _pending_sidecar_pauses[sandbox_id]
                         保留主容器原有 Paused 时间戳

                         本次请求结束，等待用户再次发送 /pause


              3.2.12.5 self._pending_sidecar_pauses.pop(sandbox_id, None)
                                                        #pr: 确认所有容器均已暂停，清除待处理记录

                         return bool(running)

                             True  → 本次进行了补做并确认成功
                             False → 复查时已经全部暂停，无需补做

                         首次暂停请求进入该函数时，两种正常返回都表示已完成暂停
                         重复暂停请求进入该函数时，只有实际补齐才直接返回成功


4. 暂停请求结束

   4.1 退出 with self._sandbox_lifecycle_lock(sandbox_id)
       释放当前沙箱的生命周期锁

   4.2 工作线程将执行结果或异常返回 FastAPI 事件循环

       成功：
           return Response(status_code=202)

       失败：
           sandbox_http_exception_handler()
               _normalize_error_detail(exc.detail)
               return JSONResponse(status_code=exc.status_code, content=content)


5. GET /v1/sandboxes/{sandbox_id}                       用户查询当前沙箱状态

   5.1 lifecycle.get_sandbox(sandbox_id)
       DockerSandboxService.get_sandbox(sandbox_id)

   5.2 container = self._get_container_by_sandbox_id(sandbox_id)
       重新通过 Docker SDK 查询主容器

   5.3 self._container_to_sandbox(container, sandbox_id)

       _container_lifecycle_state(container)
           if Running and not Paused:
               state = "Running"

           if Paused:
               state = "Paused"

       _metadata_store.get_transition_time(sandbox_id, state)
           读取与当前状态匹配的 last_transition_at

       构造 SandboxStatus、Sandbox

   5.4 HTTP 200 返回沙箱信息

       GET 根据主容器判断沙箱状态，不会额外检查 sidecar
       因此 GET 显示 Paused，并不能单独证明两个容器都已暂停


6. POST /v1/sandboxes/{sandbox_id}/pause               用户再次请求暂停

   6.1 重新获取生命周期锁，重新查询主容器

       当前主容器已经暂停，进入第 3.2.2 步的状态检查

   6.2 pending = self._pending_sidecar_pauses.get(sandbox_id)
                                                        #pr: 区分正常重复请求与上次未完成的暂停请求

       if 没有待处理记录:
           HTTP 409                                     正常重复暂停，保持原有行为

       if 主容器 ID 与原始记录不一致:
           HTTP 409                                     不操作已经被替换的容器

       if 存在待处理记录且主容器仍为原来的暂停容器:

           self._reconcile_sidecar_pause(...)           #pr: 再次执行第 3.2.12 步的状态复核

               成功补齐 sidecar → HTTP 202
               原本已经全部暂停 → HTTP 409
               仍然无法确认状态 → HTTP 500，保留记录

       不重复执行主容器的 pause()
       不重复写入主容器的 Paused 时间戳


7. POST /v1/sandboxes/{sandbox_id}/resume              用户请求恢复沙箱

   7.1 lifecycle.resume_sandbox(sandbox_id, request)

       if request.timeout is not None:
           raise HTTPException(400)

       sandbox_service.resume_sandbox(sandbox_id)

   7.2 with self._sandbox_lifecycle_lock(sandbox_id)
       获取和暂停操作相同的生命周期锁

   7.3 self._resume_sandbox_locked(sandbox_id)

       7.3.1 container = self._get_container_by_sandbox_id(sandbox_id)

             if not state.Paused:
                 raise HTTPException(409)
                     SANDBOX_NOT_PAUSED

       7.3.2 读取 Labels，判断是否应该存在 egress sidecar
             sidecars = self._get_egress_sidecars(sandbox_id)

             if egress_expected and not sidecars:
                 raise HTTPException(500)

             辅助容器缺失时，不允许直接恢复主容器

       7.3.3 resumed_sidecars = []
             resuming_main = False

             try:
                 for sidecar in sidecars:

                     if 未暂停且正在运行:
                         continue

                     if 未暂停且未运行:
                         raise DockerException

                     sidecar.unpause()
                         POST /containers/{id}/unpause
                         先恢复辅助容器

                     resumed_sidecars.append(sidecar)

                 resuming_main = True

                 container.unpause()
                     POST /containers/{id}/unpause
                     再恢复主容器

                 当前状态：
                     main = Running
                     side = Running

       7.3.4 except DockerException as exc:

                 for resumed_sidecar in reversed(resumed_sidecars):
                     resumed_sidecar.pause()
                     重新暂停本次已恢复的辅助容器

                 if 存在回滚错误:
                     收集错误信息

                 elif resuming_main:
                     self._raise_if_lifecycle_race(sandbox_id, exc, "resume")
                     识别主容器的 404、409 等状态冲突

                 其他失败 → raise HTTPException(500)

       7.3.5 self._pending_sidecar_pauses.pop(sandbox_id, None)
                                                        #pr: 主容器恢复成功，之前未完成的暂停记录不再有效

       7.3.6 self._persist_transition(sandbox_id, "Running")
             保存新的运行状态和转换时间

   7.4 释放生命周期锁
       return Response(status_code=202)


8. 用户后续删除沙箱时

   _cleanup_egress_sidecar(sandbox_id)
       self._pending_sidecar_pauses.pop(sandbox_id, None)
                                                        #pr: 清除该沙箱遗留的暂停记录，避免内存记录长期残留

       继续执行原有的辅助容器清理逻辑
```

