# 1. Docker 沙箱创建链路

**入口**：客户端发送 `POST /v1/sandboxes`。Server 创建运行用户任务的主容器，向里面复制 `execd` 等运行时文件，再启动主容器。

**Issue：为什么创建沙箱失败后，Docker 里还会留下一个 `sandbox-execd-*` 容器？**

第一次为某个平台准备 `execd` 时，Server 会额外创建一个临时容器来取文件。原来的 `finally` 只包住了读取文件的那段代码。如果临时容器已经创建成功，但 `start()` 或 `reload()` 抛出异常，程序还没进入这个 `try / finally` 就返回了错误。外层只持有主容器的引用，清理主容器时不会顺带删除这个临时容器。

**PR：创建临时容器成功后，立即登记清理动作。**

在 `runtime.py` 的 `_fetch_execd_archive()` 中，用 `ExitStack` 管理临时容器。`containers.create()` 一返回，就用 `cleanup.callback(...)` 登记删除操作，然后才执行 `start()` 和 `reload()`。正常返回、启动失败或读取失败都会触发清理。如果删除时 Docker 又报错，只记录警告，保留原来的异常。

## 1.1 调用树

```text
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
        ├── Thread(target=_run).start()
        │   ├── _validate_volumes()
        │   ├── _provision_sandbox()
        │   │   ├── _build_labels_and_env()
        │   │   ├── _resolve_image_auth()
        │   │   ├── _prepare_ossfs_mounts()         本例没有挂载卷
        │   │   ├── allocate_port_bindings()
        │   │   │
        │   │   ├── _create_and_start_container()
        │   │   │   ├── api.create_container()       主容器
        │   │   │   ├── _prepare_sandbox_runtime()
        │   │   │   │   ├── _copy_execd_to_container()
        │   │   │   │   │   ├── _fetch_execd_archive()
        │   │   │   │   │   │   ├── 按平台查缓存，命中直接返回
        │   │   │   │   │   │   └── 获取缓存锁，进入 ExitStack，再查一次缓存
        │   │   │   │   │   │       ├── containers.create()       创建临时容器
        │   │   │   │   │   │       ├── cleanup.callback(...)      #pr: 创建成功后立即登记删除回调
        │   │   │   │   │   │       ├── start() → reload()        Docker 异常 → 503
        │   │   │   │   │   │       ├── get_archive() → 写入缓存  读取必需文件失败 → 500
        │   │   │   │   │   │       └── 退出 ExitStack，执行已登记的清理
        │   │   │   │   │   │           └── _remove_execd_cache_container()  #pr: start() 或 reload() 失败也会执行
        │   │   │   │   │   │               └── remove(force=True)
        │   │   │   │   │   └── put_archive()
        │   │   │   │   ├── _install_bootstrap_script()
        │   │   │   │   └── 复制其他运行时文件
        │   │   │   │
        │   │   │   └── container.start()            主容器
        │   │   │       └── bootstrap.sh
        │   │   │           └── execd --init
        │   │   │               ├── HTTP Server :44772
        │   │   │               └── sleep infinity
        │   │   │
        │   │   ├── finally: release_port_bindings()
        │   │   ├── _schedule_expiration()           有过期时间才调度
        │   │   └── return CreateSandboxResponse
        │   └── loop.call_soon_threadsafe(...)          交回结果或异常
        └── await future                             请求协程恢复执行
            ├── 成功 → HTTP 202
            └── 失败 → HTTPException → HTTP 503 等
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
                  mem_limit = 536870912
                  nano_cpus = 1000000000
                  gpu_count = None
                  disk_quota = None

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

                      7.3 loop.call_soon_threadsafe(future.set_result, result)
                          Future 属于 FastAPI 事件循环，工作线程将写入结果的操作交回事件循环。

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

# 2. Server 重启后的沙箱状态恢复与资源回收链路

**入口**：Server 启动时，`DockerSandboxService.__init__()` 调用 `_restore_existing_sandboxes()`。这里不需要新的 `POST` 请求。Docker 容器还在，但旧 Server 进程里的定时器和挂载引用计数已经丢失，新进程要重新接管这些容器。

**Issue：为什么最后一个沙箱都删了，OSSFS 目录还挂着？**

假设 A、B 共用一个挂载目录。旧代码扫描到 A 时就启动了它的过期定时器。如果 A 在共享计数表更新前到期，回调会删除 A，但从共享表读到的引用数是 `0`，于是跳过扣减。扫描结束后，Server 又把局部统计的 `2` 写进共享表。此时只有 B 在用这个目录，删除 B 却只能把计数从 `2` 减到 `1`，因此没有触发卸载。

**PR：先恢复完整的引用计数，再启动过期定时器。**

在 `docker_service.py` 的 `_restore_existing_sandboxes()` 里，扫描到未过期的沙箱时，先把它放进 `pending_expirations`。等所有容器扫描完，将完整的引用计数写入服务实例，再逐个调用 `_schedule_expiration()`。这样即使 A 的回调立刻执行，也能读到 `2`。**改动只在恢复流程里，自动过期和手动删除仍用原来的释放逻辑。**

## 2.1 调用树

```text
opensandbox-server
└── cli.main() → uvicorn.run("opensandbox_server.main:app")
    └── 加载 main.py → api.diagnostics → api.lifecycle
        └── sandbox_service = create_sandbox_service()       runtime.type = "docker"
            └── DockerSandboxService.__init__()
                ├── docker.from_env()，初始化内存表和锁
                └── _restore_existing_sandboxes()
                    ├── containers.list(all=True, ignore_removed=True)
                    ├── for container in containers
                    │   ├── _parse_and_accumulate_mount_refs()  先统计挂载引用
                    │   └── _get_tracked_expiration()           再按截止时间分类
                    │       ├── 无截止时间 → 不设定时器，保留挂载引用
                    │       ├── 已过期 → expired_entries
                    │       └── 未过期 → pending_expirations    #pr: 先入队，不启动 Timer
                    ├── _ossfs_mount_ref_counts = restored_mount_refs  写入完整计数
                    ├── 遍历 pending_expirations
                    │   └── _schedule_expiration("a", T)            #pr: 计数全部写入后再启动 Timer
                    │       └── timer.start()                   独立线程，启动流程不等待
                    │           └── 到期后 _expire_sandbox("a")
                    │               └── _expire_sandbox_locked()
                    │                   ├── 查容器，复核截止时间；已续期则重新调度
                    │                   ├── kill() → remove(force=True)
                    │                   ├── 清理定时器、sidecar 等关联资源
                    │                   ├── _release_ossfs_mounts([K])
                    │                   │   └── _release_ossfs_mount(K)   2 → 1，不卸载
                    │                   └── 清理托管卷和元数据
                    ├── 遍历 expired_entries → _expire_sandbox(..., fallback_mount_keys=...)
                    │   扫描时已过期的沙箱由启动线程直接清理
                    └── 检查孤立的 sidecar，返回初始化流程

DELETE /v1/sandboxes/b                                     后续一次独立的 HTTP 请求
└── lifecycle.delete_sandbox("b")
    └── DockerSandboxService.delete_sandbox("b")
        └── _delete_sandbox_locked("b")
            ├── 查容器 → 读取挂载路径 → kill() → remove(force=True)
            ├── 清理定时器、sidecar 等关联资源
            ├── _release_ossfs_mounts([K])
            │   └── _release_ossfs_mount(K)                    最后一个引用，移除计数
            │       └── 如果 K 仍是挂载点 → _unmount_ossfs_path(K)
            └── 清理托管卷和元数据，返回路由 → HTTP 204
```

## 2.2 主流程

第 1 节的示例没有传 `volumes`。这里换成两个已经创建好的沙箱，看看创建时写入的标签在重启后怎么用。假设容器及宿主机挂载都还在，A 没有续期，B 在 A 过期清理结束后才被手动删除。

```text
K = "/mnt/ossfs/bucket-test-3/task-001"    两个沙箱共用的宿主机挂载路径
T = 2030-01-01 00:00:00 UTC               A 的过期时间

重启前，_provision_sandbox() 把每个沙箱使用的挂载路径写入容器的 Labels：

    Docker 标签                         sandbox-a          sandbox-b
    opensandbox.io/id                   "a"                "b"
    opensandbox.io/ossfs-mounts         JSON 数组 [K]       JSON 数组 [K]
    opensandbox.io/expires-at           T                  无
    opensandbox.io/manual-cleanup       无                 "true"

容器标签记录的是“我用了哪些路径”。Server 把它们加在一起，才知道“一条路径有几个使用者”。


1. Server 启动，创建管理沙箱的服务对象

   1.1 cli.main() → load_config() → uvicorn.run("opensandbox_server.main:app", ...)

   1.2 工作进程加载 main.py，导入 api.diagnostics 时又导入 api.lifecycle。
       lifecycle.py 顶层执行 sandbox_service = create_sandbox_service()
       services/factory.py 根据 runtime.type 选择 DockerSandboxService(config=active_config)。

       第 1 节的 POST 请求用的是这里创建好的 sandbox_service。
       每次收到 POST 时不会重新扫描全部容器。

   1.3 DockerSandboxService.__init__()
       self._metadata_store = DockerMetadataStore()
       self.docker_client = docker.from_env(...)
       self._sandbox_expirations = {}        每个沙箱的截止时间
       self._expiration_timers = {}          每个沙箱的定时器
       self._ossfs_mount_ref_counts = {}     按挂载路径统计的共享引用计数

       初始化相关锁后，同步调用 self._restore_existing_sandboxes()。


2. _restore_existing_sandboxes() 从 Docker 重建内存状态

   2.1 try:
           containers = self.docker_client.containers.list(all=True, ignore_removed=True)
       except DockerException:
           记录错误并重新抛出，阻断启动，避免遗漏已有沙箱的过期管理。

       all=True 也会列出已停止的容器。查询期间已被删除的容器会被跳过。
       本例返回 [sandbox_a, sandbox_b]。

   2.2 restored_mount_refs = {}             只供本轮扫描使用的局部表
       pending_expirations = []             暂存 (sandbox_id, expires_at)
       expired_entries = []                 暂存 (sandbox_id, mount_keys)
       now = datetime.now(timezone.utc)     循环开始前取一次时间；本例此时离 T 还剩 1 秒

   2.3 for container in containers:

           2.3.1 读取 container.attrs["Config"]["Labels"]
                 if 是 egress sidecar: 记录它关联的沙箱 ID，continue
                 if 没有 SANDBOX_ID_LABEL: continue

           2.3.2 mount_keys = _parse_and_accumulate_mount_refs(labels)
                 解析 opensandbox.io/ossfs-mounts，标签缺失或 JSON 无效时按空列表处理。
                 for key in 有效的挂载路径:
                     restored_mount_refs[key] = restored_mount_refs.get(key, 0) + 1

                 先统计引用，再判断过期时间。没有定时器的 B 也在使用 K。

           2.3.3 expires_at = self._get_tracked_expiration(sandbox_id, labels)
                 按顺序查找，找到即返回：
                     ① _sandbox_expirations 里的内存记录
                     ② _metadata_store.get_expiration() 读取持久化的续期结果
                     ③ Docker 容器上创建时的 expires-at 标签
                 都没有则返回 None。

           2.3.4 按截止时间分类，循环内不启动 Timer

                 if expires_at is None:
                     手动清理的沙箱正常保留；若也没有手动清理标记则记录警告。
                     continue

                 if expires_at <= now:
                     expired_entries.append((sandbox_id, mount_keys))
                     continue

                 pending_expirations.append((sandbox_id, expires_at))  #pr: 扫描时只记录 ID 和截止时间

       扫描结束：
           A 有截止时间且尚未过期 → pending_expirations = [("a", T)]
           B 需要手动清理         → 不进任何过期队列，但它的引用已经计入
           expired_entries = []
           restored_mount_refs = {K: 2}              局部表已有两个引用
           self._ossfs_mount_ref_counts = {}         回调读取的共享表仍为空

   2.4 with self._ossfs_mount_lock:
           self._ossfs_mount_ref_counts = restored_mount_refs

       这行执行之后，回调才能读到 {K: 2}。
       旧代码在 2.3.4 就调用 _schedule_expiration()，回调可能赶在这行之前运行。
       原来的锁只能保护一次读写，不能保证“写入完整计数”一定早于“第一次读取”。

   2.5 for sandbox_id, expires_at in pending_expirations:
           self._schedule_expiration(sandbox_id, expires_at)  #pr: 移到计数表写入之后，避免回调漏减引用

       本例只给 A 创建定时器。进入 _schedule_expiration("a", T)：

       2.5.1 delay = max(0.0, (T - datetime.now(timezone.utc)).total_seconds())
             调度时重新看时钟。扫描开始时 A 还剩 1 秒，到这里可能已经到期。

       2.5.2 timer = Timer(delay, self._expire_sandbox, args=("a",))
             timer.daemon = True
             with self._expiration_lock:
                 取消同一沙箱之前的定时器（如果有）。
                 self._sandbox_expirations["a"] = T
                 self._expiration_timers["a"] = timer

       2.5.3 timer.start()  启动线程和定时器线程从此可以并发，双方不等待对方完成。

       2.5.A 启动线程继续 _restore_existing_sandboxes()
             for sandbox_id, cached_keys in expired_entries:
                 self._expire_sandbox(sandbox_id, fallback_mount_keys=cached_keys)

             已经过期的沙箱在当前线程同步清理。本例列表为空。
             检查之前记下的 sidecar，确认关联沙箱不存在时清理孤立的 sidecar。
             返回 __init__()，完成运行时初始化。应用注册路由并通过启动检查后接收请求。

       2.5.B Timer 线程等待 delay 秒。如果等待期间被取消，就不执行回调。
             否则执行 self._expire_sandbox("a")，继续第 3 步。
             即使回调在 timer.start() 返回前就执行，2.4 也已经完成。


3. A 自动过期，释放它占用的一个引用

   3.1 _expire_sandbox("a")
       with self._sandbox_lifecycle_lock("a"):
           self._expire_sandbox_locked("a", fallback_mount_keys=None)

       同一个服务实例内，对同一个沙箱的自动过期和手动删除按 ID 串行执行。

   3.2 container = self._get_container_by_sandbox_id("a")
       先按名字 sandbox-a 获取并核对 ID，不匹配或不存在则按 ID 标签查找。

       if 确认容器不存在:
           清理残留的 sidecar、过期追踪、OEM 卷和元数据。
           只有传入 fallback_mount_keys 时才按缓存路径释放引用，然后 return。
           本例 A 由 Timer 触发，不带缓存路径；2.5.A 的同步清理才传。
       if 其他查询错误:
           若内存记录显示已经续期则 return，否则 30 秒后重试，保留已有的回退路径。
           return

   3.3 current_expires = self._get_tracked_expiration("a", labels)
       if current_expires and current_expires > 当前时间:
           self._schedule_expiration("a", current_expires, update_expiration=False)
           return    等待期间发生了续期，不能按旧截止时间删除容器。

   3.4 从容器标签读出 mount_keys = [K]，先保存路径，再删除容器。
       if 容器正在运行:
           container.kill()    Docker 报错时记录警告，仍尝试强制删除。

       try:
           container.remove(force=True)
       except DockerException:
           _schedule_expiration("a", 当前时间 + 30 秒, update_expiration=False)
           return    本轮不减引用。重试时重新查询容器，避免重复释放。

   3.5 删除成功，_remove_expiration_tracking("a") 移除定时器和截止时间。
       清理关联的 sidecar，按需清理 JWKS 缓存和 Windows OEM 卷。

       self._release_ossfs_mounts([K]) → self._release_ossfs_mount(K)
           校验路径，在 _ossfs_path_lock(K) 内操作同一个挂载点。
           with self._ossfs_mount_lock:
               current = self._ossfs_mount_ref_counts.get(K, 0)
               if current <= 0: 记录警告并 return
               if current > 1:
                   self._ossfs_mount_ref_counts[K] = current - 1
                   return

           本次 current = 2，减到 1 就返回。B 还在使用 K，不能卸载。

   3.6 清理 A 的托管卷，_metadata_store.delete("a") 删除元数据、过期和状态记录。
       释放 A 的生命周期锁，Timer 回调结束。这里没有 HTTP 响应。


4. 用户手动删除 B，释放最后一个引用

   4.1 DELETE /v1/sandboxes/b → api/lifecycle.py 的 delete_sandbox()
       调用同一个 sandbox_service.delete_sandbox("b")。

   4.2 with self._sandbox_lifecycle_lock("b"):
           self._delete_sandbox_locked("b")

       查询 B，读出 mount_keys = [K]。执行 kill() 和 remove(force=True)。
       已停止的容器可继续删除。若容器不存在、正在被删除或发生其他 Docker 删除错误，
       按情况返回 404、409 或 500，不走后面的正常释放流程。

   4.3 清理过期追踪及关联资源，调用与 A 相同的释放函数：
       _release_ossfs_mounts([K]) → _release_ossfs_mount(K)

           with self._ossfs_path_lock(K):
               with self._ossfs_mount_lock:
                   current = self._ossfs_mount_ref_counts.get(K, 0)
                   本次 current == 1，已经是最后一个使用者。
                   self._ossfs_mount_ref_counts.pop(K, None)

               if os.path.ismount(K):
                   self._unmount_ossfs_path(K)

               已放开全局计数锁，但仍持有 K 的路径锁。
               新沙箱若要复用 K，必须等这次卸载结束，其他路径不必等待。

   4.4 _unmount_ossfs_path(K) 先执行 fusermount -u K，返回非零再尝试 umount K。
       两者都返回非零时抛出 HTTPException，外层 _release_ossfs_mounts() 记录警告。
       所以计数表中没有 K，不等于宿主机一定已卸载成功。

   4.5 清理 B 的托管卷和元数据，释放生命周期锁，返回路由。
       return Response(status_code=204)    本次手动删除请求结束。
```
