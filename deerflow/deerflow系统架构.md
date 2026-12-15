# deerflow系统架构

## 1.系统架构图

### 1.1 deerflow

```bash
┌────────────────────────────────────────────────────────────────────────────┐
│                              Client (Browser)                              │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │ HTTP / SSE
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                             Nginx (Port 2026)                              │
│                     Unified Reverse Proxy Entry Point                      │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  /api/langgraph/*  →  rewrite to /api/*  →  Gateway (8001)           │  │
│  │  /api/*            →  Gateway REST APIs (8001)                       │  │
│  │  /docs             →  Gateway Swagger UI (8001)                      │  │
│  │  /*                →  Frontend (3000), fallback                      │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└───────────────────────┬───────────────────────────────────┬────────────────┘
                        ▼                                   ▼
┌──────────────────────────────────────────────┐  ┌──────────────────────────┐
│           Gateway API (Port 8001)            │  │   Frontend (Port 3000)   │
│                                              │  │                          │
│  LangGraph-compatible Threads / Runs API     │  │  Next.js App             │
│  Embedded Agent Runtime                      │  │  React UI                │
│  SSE Streaming / Checkpointing               │  │  Chat Interface          │
│  Models / MCP / Skills / Uploads / Artifacts │  │                          │
│  Thread Cleanup                              │  │                          │
└───────────────────────┬──────────────────────┘  └──────────────────────────┘
                        │
                        ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                            Gateway Dependencies                            │
│                                                                            │
│  Shared Configuration                                                      │
│  ┌──────────────────────────────────┐  ┌────────────────────────────────┐  │
│  │ config.yaml                      │  │ extensions_config.json         │  │
│  │ Models, tools, sandbox, storage, │  │ MCP server connections,        │  │
│  │ Python plugins                   │  │ skill settings                 │  │
│  └──────────────────────────────────┘  └────────────────────────────────┘  │
│                                                                            │
│  DeerFlow Storage                                                          │
│  ┌──────────────────────┐  ┌──────────────────┐  ┌──────────────────────┐  │
│  │ PostgreSQL           │  │ Redis Streams    │  │ Host Filesystem      │  │
│  │                      │  │                  │  │                      │  │
│  │ Threads, runs,       │  │ Live SSE events  │  │ data/.deerflow/      │  │
│  │ event history,       │  │ Stream replay    │  │ Thread uploads       │  │
│  │ graph checkpoints    │  │ TTL: 24 hours    │  │ Generated artifacts  │  │
│  └──────────────────────┘  └──────────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────┘
 
```

### 1.2 backend/app

| 目录                | 职责                                                         |
| ------------------- | ------------------------------------------------------------ |
| `channels/`         | 接入飞书、Slack、Telegram 等平台。各平台把入站消息转换成统一格式，`ChannelManager` 找到对应会话，调用 `client.runs.stream()`，再把结果送回平台。 |
| `gateway/`          | 创建 FastAPI 应用，处理认证、权限和 HTTP 路由，装配共享依赖。 |
| `mcp_tasks/`        | 跟踪 MCP 服务上长时间运行的任务。`McpTaskService` 保存任务记录、后台轮询进度和结果，并按配置发出通知。 |
| `scheduler/`        | 检查哪些计划到期，管理每次调度的运行记录，再调用 Gateway 启动 run。`notification_delivery.py` 负责把定时任务通知投递到 IM。 |
| `subagent_batches/` | 把批量子 Agent 服务接入 Gateway，提供执行身份和批次完成后的续跑能力。批处理服务本身在 harness 里实现。 |

#### gataway

| 文件夹     | 职责                                                         |
| ---------- | ------------------------------------------------------------ |
| `routers/` | 对外 HTTP 接口，按会话、run、上传、产物、MCP 等功能拆分。    |
| `auth/`    | 认证实现，包括本地登录、OIDC、JWT、会话 Cookie、PAT 和用户仓储。 |
| `github/`  | 收到已验证的 GitHub Webhook 后，匹配触发规则和 Agent，再分发到渠道。 |

**启动与共享依赖**

- `app.py` — 创建 FastAPI 应用，注册中间件和路由，管理启动与关闭。
- `deps.py`— 初始化 `app.state` 里的共享对象，提供 `get_run_context()` 等依赖获取函数。
- `config.py` — 读取 Gateway 自身的服务配置。
- `health.py` — 汇总健康和就绪检查结果。
- `trace_middleware.py` — 给请求建立追踪上下文。

**Run、SSE 和运行中输入**

- `services.py` — run 准入、worker 调度、SSE 消费。你读过的 `start_run_reporting_reuse()` 和 `sse_consumer()` 都在这里。
- `run_models.py` — `RunCreateRequest` 等 API 数据模型。
- `run_origin.py` — 确定 run 的可信来源。
- `sse_headers.py` — 统一 SSE 响应头。
- `run_inputs.py` — 接收运行中追加的输入，并决定如何投递。
- `run_input_files.py` — 暂存排队输入的附件，在对应 run 准入后发布。
- `run_input_cleanup.py` — 清理失去引用或不再需要的附件暂存。
- `hitl_approval.py` — 校验暂停点和审批恢复请求，处理 `Command(resume=...)` 前的检查。
- `tool_approvals.py` — 提交实时审批决定，管理会话级审批授权。

**会话、历史、Checkpoint 与分享**

```
conversation_reader.py      从事件仓库分页读取可见的会话历史
conversation_access.py      给 run 提供读取所引用会话的受限权限
context_usage.py            估算会话当前的模型上下文用量
search_corpus.py             为搜索和消息跳转准备可见的历史数据
checkpoint_lineage.py       沿 checkpoint 父链查找回放所需的状态
checkpoint_mode_errors.py  把 checkpoint 模式相关错误转换成 HTTP 错误
checkpoint_retention.py     执行 checkpoint 保留和清理策略
history_seed.py             在获准后补录或复制历史事件
share_snapshot.py           构造可分享的会话快照
share_fork.py               把分享内容导入成一个新会话
```

**认证、授权与请求防护**

```
auth_middleware.py          识别请求的登录身份
authz.py                    实现 require_permission() 和权限检查
auth_disabled.py            本地开发或测试关闭认证时的身份处理
internal_auth.py            认证 Gateway 内部调用并解析代办用户
csrf_middleware.py          CSRF 请求防护
langgraph_auth.py           LangGraph 兼容入口的认证
stream_auth.py              WebSocket 流的认证和会话归属检查
request_path.py             给安全中间件提供统一的请求路径
secret_masking.py           遮蔽配置响应中的凭据
```

**上传、产物与导出**

```
upload_ingestion.py         处理会话上传，包括暂存、转换和沙箱同步
artifact_archive.py         将一次 run 展示的产物打包成 ZIP
extension_artifacts.py      为扩展安全地收集产物内容
path_utils.py               解析会话文件的沙箱虚拟路径
skill_export.py             处理技能导出和临时文件清理
```

**集成、模型与项目上下文**

```
capabilities.py             为 MCP、技能等集成提供统一的能力接口
mcp_oauth_tokens.py         接入 MCP OAuth 凭据持久化
personal_mcp_access.py      把个人 MCP 权限绑定到当前 Gateway 账号
browser_capability.py       检查浏览器控制能力是否可用
computer_capability.py      检查 Computer Use 的就绪状态
model_discovery.py          向模型供应商查询模型目录
knowledge_scope_admission.py 校验本轮请求选定的知识库检索范围
project_rules.py            准备本轮可用的项目规则和相关依据
extension_agent_runs.py     给扩展提供受控的 Agent run 接口
langgraph_studio.py         独立 Studio 启动前的持久化兼容修复
```

**协作与定时任务**

```
coordination_workers.py     通过受控 run 执行持久化的协作任务
coordinator_agent.py        构建协调任务使用的规划图
scheduled_task_access.py    将定时任务操作绑定到用户和会话
scheduled_task_validation.py 校验定时任务参数
scheduled_task_errors.py    定义定时任务错误码和 API 错误
```

**通用工具与说明**

```
pagination.py               路由共用的分页工具
persistent_writes.py        请求取消后，等待已开始的持久化写入完成
utils.py                    日志参数清洗、恒时字符串比较等小工具
AGENTS.md                   Gateway 目录的维护约定
__init__.py                 Python 包标记
```

### 1.3 backend/package

#### 1. 主链路

| 目录         | 职责                                                         |
| ------------ | ------------------------------------------------------------ |
| `agents/`    | **组装 Agent。** `lead_agent/` 拼装模型、工具和系统提示词，`middlewares/` 处理上下文摘要、附件、工具错误等，`memory/` 管跨轮记忆，`task_continuity/` 用任务笔记和历史搜索帮助任务在上下文压缩后继续。 |
| `runtime/`   | **执行一次 run。** 管运行准入、执行、取消、检查点、事件流和断线重连。`agents/` 决定 Agent 怎么组装，`runtime/` 管这次运行怎么开始、推进和结束。 |
| `models/`    | 创建聊天模型，适配 Claude、OpenAI 兼容接口等供应商，处理推理参数、凭据和请求限制。 |
| `tools/`     | 决定当前 Agent 能看到哪些工具，汇总内置工具、MCP 工具和扩展工具。内置工具包括询问用户、展示文件和委派任务。 |
| `sandbox/`   | 提供命令执行和文件读写接口，负责沙箱的获取、释放和路径管理。这里有本地实现，OpenSandbox 等远程实现放在 `community/`。 |
| `subagents/` | 执行主 Agent 委派的任务。`task` 启动一个子代理并等待结果，`batch_task` 把任务写成可持久化的批次，由批次服务执行。 |

#### 2. 技能、工具接入和扩展

| 目录            | 负责什么                                                     |
| --------------- | ------------------------------------------------------------ |
| `skills/`       | 读取、安装、校验 `SKILL.md` 技能包，并把技能文件提供给沙箱。 |
| `mcp/`          | 连接 MCP Server，把远端工具接给 Agent，管理会话、OAuth、用户凭据和长时间运行的 MCP 任务。 |
| `community/`    | 可选服务的具体适配器，例如 Tavily 搜索、RAGFlow 知识检索和 OpenSandbox。 |
| `knowledge/`    | 定义统一的知识库检索接口、来源范围和检索工具，供不同知识库实现接入。 |
| `extensions/`   | 加载 Python 扩展，将扩展提供的中间件、生命周期钩子、服务或路由接入系统。 |
| `capabilities/` | 管内置能力清单、MCP 安装标识，以及 Agent 选用了哪些已安装能力。 |
| `integrations/` | 飞书 Lark CLI 的安装、授权和命令转发。                       |
| `computer/`     | 桌面操作接口、会话、用户同意，以及人与 Agent 之间的控制权切换。 |
| `scheduler/`    | 计算定时任务的触发时间和停止规则，给 Agent 提供调度接口。实际调度循环在 `backend/app/scheduler/`。 |

#### 3.数据、策略和公共设施

| 目录                                  | 负责什么                                                     |
| ------------------------------------- | ------------------------------------------------------------ |
| `config/`                             | 加载、校验 `config.yaml` 和 `extensions_config.json`，定义模型、工具、沙箱等配置。 |
| `persistence/`                        | 存结构化记录，比如运行、线程元数据和定时任务。包含 SQLite、PostgreSQL 的数据访问代码和迁移。 |
| `storage/`                            | 存文件字节，比如需要独立保存的大块工具输出。按内容的 SHA-256 查找。 |
| `projects/`                           | 管项目指令、文档、规则、摘要和记忆，并在 run 开始时准备项目上下文。 |
| `uploads/`                            | 保存用户上传的会话附件，也能为文档生成 Markdown 副本。       |
| `workspace_changes/`                  | 对比工作区快照，记录运行期间新增、修改或删除的文件。         |
| `authz/`、`guardrails/`、`approvals/` | 分别回答三个问题：**有没有权限**、**这次调用是否符合风险规则**、**是否需要人工批准**。 |
| `typesafe/`、`openai_decisions/`      | 封装供工具风险判断、记忆筛查等流程调用的外部判定服务。       |
| `tracing/`                            | 接入 LangSmith、Langfuse、Monocle 等追踪系统。               |
| `reflection/`                         | 把配置里的 Python 模块路径解析成实际的类或对象。             |
| `utils/`                              | 通用函数，例如原子写入、文件锁、文档转换和消息处理。         |
| `tui/`                                | `deerflow` 终端界面和命令行模式，底层调用 `DeerFlowClient`。 |

## 2.deerflow

### 2.1 deerflow Uvcoin启动

```python
# 1. Compose 启动 Gateway
uv run --no-sync uvicorn app.gateway.app:app --host 0.0.0.0 --port 8001 --workers 1 --timeout-graceful-shutdown 10

# 2. Uvicorn 导入 app/gateway/app.py
app = create_app()

  # 2.1 创建 FastAPI，登记 lifespan 和 Auth、CSRF、Trace 等中间件
  app = FastAPI(..., lifespan=lifespan)
  app.add_middleware(...)
  
  # 2.2 加载 workspace-search、office_preview、agent-teams 和 knowledge-suite
  loaded_extensions, diagnostics = load_extensions(get_app_config().plugins)
  app.state.extensions = loaded_extensions
    
  # 2.3 先注册内置 API，再挂载插件路由
  app.include_router(...)
  include_contributed_routers(app, loaded_extensions)

# 3. Uvicorn 执行 lifespan
lifespan(app)
  with hold_sandbox_shutdown_ownership():
    async with _gateway_lifespan(app)
    
      # 3.1 读取启动配置，准备日志、子 Agent 并发和公共 Skills，预热 DeerMem 并清理上传暂存文件
      startup_config = get_app_config()
      configure_subagent_execution_capacity(...)
      configure_logging(startup_config)
      await asyncio.to_thread(ensure_public_skill_projection, ...)
      asyncio.create_task(_warm_memory_retrieval(...))
      await asyncio.to_thread(cleanup_stale_upload_staging_files)
        
      # 3.2 装配个人 MCP 权限和 OAuth token 持久化，进入共享运行时
      async with personal_mcp_authority()
      async with mcp_oauth_token_persistence(startup_config)
      async with _runtime_with_mcp_pool_shutdown(app, startup_config)
        async with langgraph_runtime(app, startup_config)
          config = startup_config #  这里是config.yaml
            
          # 3.3 初始化 Gateway 共享运行时
        
          # 3.3.1 创建 RedisStreamBridge，负责 SSE 实时推送
          make_stream_bridge(config)
        
          # 3.3.2 初始化 PostgreSQL 和 LangGraph 持久化，核心业务 53 张表，Checkpointer 4 张，Store 1 张数据表 + 1 张迁移表
          await init_engine_from_config(config.database)
          make_checkpointer(config)
          subagent_checkpoint_runtime(config, app.state.checkpointer)	# 当前是false
          make_store(config)

          # 3.3.3 挂载运行记录和事件仓库，runs 保存运行状态，run_events 保存运行事件
          sf = get_session_factory()
          app.state.run_store = RunRepository(sf)
          app.state.run_event_store = make_run_event_store(config.run_events)
          app.state.recovery_terminal_publisher = RecoveryTerminalPublisher(app.state.run_event_store, app.state.run_store)#给失联run补写终态事件
          app.state.run_evidence_reader = StoreRunEvidenceReader(...)
          await start_services(...)	# 启动依赖runs, run_events的插件服务

          # 3.3.4 挂载会话元数据（threads_meta)，创建项目、定时任务、会话已读、MCP 任务和子 Agent 批处理仓库，组装 RunManager
          app.state.thread_store = make_thread_store(sf, app.state.store)
          if sf is not None:
            app.state.project_repo = ProjectRepository(sf)
            app.state.project_document_repo = ProjectDocumentRepository(sf)
            app.state.scheduled_task_repo = ScheduledTaskRepository(sf, app.state.run_store, app.state.recovery_terminal_publisher)
            app.state.scheduled_task_run_repo = ScheduledTaskRunRepository(sf, app.state.run_store, app.state.recovery_terminal_publisher)
            app.state.scheduled_task_event_repo = ScheduledTaskEventRepository(sf)
            app.state.thread_read_repo = ThreadReadRepository(sf)
            app.state.mcp_task_repo = McpTaskRepository(sf)
            app.state.subagent_batch_repo = SubagentBatchRepository(sf)
          app.state.run_manager = RunManager(..., on_orphans_recovered=terminalize_recovered_runs)

          # 3.3.5 收尾失联 run，装配扩展运行和协作入口，当前关闭 run 租约心跳（不重要）
          recovered_runs = await app.state.run_manager.reconcile_orphaned_inflight_runs(...)
          await terminalize_recovered_runs(recovered_runs)
          await _mark_latest_startup_recovered_threads_error(...)
          app.state.agent_runs_host = GatewayAgentRunsHost(...)
          app.state.coordination_workers = CoordinationWorkers(...)
          await app.state.run_manager.start_heartbeat()
          yield
        yield

      # 3.4 共享运行时就绪后，启动业务后台服务
      # 3.4.1 检查管理员和旧会话归属，清扫遗留文件，启动项目文档摘要
      await _ensure_admin_user(app)	# 没有管理员，setup；已有管理员时，给历史遗留的无主会话补上归属
      asyncio.create_task(_run_startup_storage_sweeps(...))	
      await summary_generator.start()

      # 3.4.2 启动定时调度、IM 渠道与通知投递
      await _load_credentials_cipher(startup_config)
      _scheduled_task_notification_repos(...)
      await scheduled_task_service.start()
      await start_channel_service(...)
      await _start_scheduled_task_notification_delivery(...)

      # 3.4.3 启动 MCP 任务轮询、子 Agent 批处理和协作任务恢复(subagent_batches.enabled)
      await mcp_task_service.start()
      await batch_service.start()
      workers.start_recovery()
      # 3.5 完成 lifespan 启动，Uvicorn 开始接收请求
      yield
    yield
```

### 2.2 run/stream	

```python
# 1. Gateway 收到 POST /api/threads/{thread_id}/runs/stream
@router.post("/{thread_id}/runs/stream")
async def stream_run(thread_id, body: RunCreateRequest, request, idempotency_key):

    1. get 流式输出 bridge(RedisStreamBridge) & 运行管理器 run_mgr(RunManager)
       按当前用户和 thread 限定幂等键范围

    2. record = await start_run(...) → start_run_reporting_reuse(...)
       2.1 读取 config.yaml & app.state，组装 run_ctx(RunContext)运行时上下文
       2.2 agent_factory = get LangGraph 图组装函数 assemble_lead_agent
       2.3 graph_input = body.input or Command(resume=command["resume"]) 获取 新建对话的输入 or 已有对话的输入
       2.4 读取 body app.state thread_id等，组装 config运行时配置
       2.5 async with goal_thread_lock(thread_id): 串行化同一 thread 的准入
           2.5.1 旧会话从 checkpoint 把旧消息补录到 run_events
           2.5.2 为当前请求生成候选 admission_run_id
           2.5.3 await bridge.start_producer_lease(admission_run_id) 尝试登记 Redis 生产者租约
           2.5.4 record = await admit_run(...) 创建或复用 run record。幂等命中直接返回旧 record；新 run 才执行下面5，6
        			await run_mgr.create_or_reject(...)
           2.5.5 worker = run_after_metadata(record) 创建 worker 协程
           2.5.6 record.task = asyncio.create_task(worker) 把协程交给 Gateway 的事件循环
                 从这里开始 3.A 和 3.B 并发推进，两边通过 run_id 对应的 Redis Stream 交接
       2.6 return record

    3.A return StreamingResponse(
            async for chunk in sse_consumer(...): 由 StreamingResponse.__call__ 驱动
                await send({"type": "http.response.body", "body": chunk.encode(), "more_body": True})

            sse_consumer(...):
                async for entry in bridge.subscribe(run_id, ...):
                    if entry is END_SENTINEL:
                        yield format_sse("end", None) 发出 SSE end，结束响应
                        return
                    yield format_sse(entry.event, entry.data, event_id=entry.id or None)
        )

    3.B Gateway 的事件循环运转到 worker(2.5.5)
        3.1 metadata_task = asyncio.create_task(_ensure_thread_metadata(...)) 创建“获取线程元数据”的协程
        3.2 abort_task = asyncio.create_task(record.abort_event.wait()) 创建“监听用户取消”的协程
        3.3 等协程metadata_task或者协程abort_task，设置5s超时时间，以先完成的为准。
        3.4 await run_agent(...)
            1. journal = RunJournal(...) 创建 维护运行日志的对象。
            2. 等同一会话里正在收尾的旧 run 完成，再把新 run 从 "pending" 转到 "running"
            3. await bridge.publish(run_id, "metadata", {"run_id": run_id, "thread_id": thread_id}) 将元信息写进该 run 的 RedisStream
            4. 调用run_assembly线程池组装 agent(含回调journal，模型和工具回调向 journal 提交事件，由 journal 分批写入 run_events)。
            5. await _stream_once(graph_input, config) 执行一轮图
               async with _checkpoint_thread_lock(thread_id): 获取该 thread 的 checkpoint 锁
               	   stream = agent.astream(...) 创建异步流
                   async for chunk in _graph_stream_events(stream, ...):
                       if record.abort_event.is_set(): break
                        模型和工具回调向 journal 提交事件，由 journal 分批写入 run_events
                       await bridge.publish(run_id, event_name, payload) 写进该 run 的 Redis Stream
                   finally: await close_agent_stream(stream) 收尾
            6. await detect_pending_pause() 检查图有没有停下来等用户（例如工具调用要等审批）
               while 图没在等用户、run 没被取消、模型也没出错:
                    # goal 模式
                   await _stream_once(continuation_input, ...) 同一个 run 可能执行多轮图
                   await detect_pending_pause() 再检查这一轮有没有停下来等用户
               if 图停在工具审批等需要用户操作的地方:
                   本次 run 记为 "waiting_for_input"，进入第 7 步收尾并结束 SSE，新请求带 Command(resume=...) 从 checkpoint 接着执行，
            7. await _pin_run_checkpoint(record, checkpointer, invocation_id) 一个run的
                   checkpoint = await checkpointer.aget_tuple(...) 获取当前 thread 的根 checkpoint
                   if checkpoint.metadata 中的 invocation_id == 本轮图执行的 invocation_id:校验 invocation_id 确认属于本次图执行
                       record.final_checkpoint_id = checkpoint_id 记住本次 run 对应的最终 checkpoint，供 4.2 读取
               await run_manager.set_status_if_not_cancelled(...)
               根据执行结果暂存 success、waiting_for_input 或 error 等状态
            8. finalizer = asyncio.create_task(finalize(), ...) 调度收尾
                   await journal.flush() 把剩余日志写入 run_events
                   写入交付记录、执行耗时并持久化 run 状态；确认当前 worker 仍持有 run 且终态已经持久化
                   await bridge.publish_end(run_id) 写入内部 END，让 3.A 的 consumer 返回 True
                   释放生产者租约，清理相关资源
                   调度 60 秒后清理 Redis Stream，默认 300 秒后清理本地 RunRecord
            9. await _drain_run_finalization(finalizer, ...) 等收尾完成
               # 内部用 asyncio.shield，让 worker 收到取消后也能等正在进行的收尾完成
```

- Idempotency-Key的作用：比如第一次发送消息带了 `Idempotency-Key: send-123`。Gateway 已经创建了 `run_1`，但前端还没收到响应就断线了。前端用原来的 `send-123` 重发同一条消息，Gateway 就会查找并尝试复用 `run_1`。
- `async with goal_thread_lock(thread_id):` 的作用：如果 B 是 A 的幂等重试，B 可能拿到 A 刚建的同一个 `RunRecord`，把 `idempotency_reused` 改成 `True`。如果 A 这时才读这个字段，就可能把自己新建的 run 当成复用的，直接返回，结果没人给它挂后台任务。

#### 2.2.1主Agent组装

```python
assemble_lead_agent() -> _assemble_lead_agent() 
_assemble_lead_agent(config, app_config=..., skill_storage=...) -> LeadAgentAssembly: # agents/lead_agent/agent.py:1030
  cfg = _get_runtime_config(config)  # 运行时配置
  resolved_user_id = resolve_config_user_id(config)  # 确定本轮读取 Agent/skill/MCP 的用户
  agent_config = load_agent_config(agent_name, user_id=resolved_user_id)  # 指定名称时加载自定义 Agent
  # 委派和交互策略在这里确定；启用子 Agent 时，未覆盖则并发上限为 3，本轮累计委派上限为 6 agent.py:1066
  model_name = _resolve_model_name(requested_model_name or agent_model_name, ...)  # 按请求、Agent 配置、全局默认选模型；
  resolved_reasoning = resolve_reasoning_request(...)  # 根据所选模型的能力调整推理参数
  enabled_skills = _load_enabled_available_skills(...)  # 加载本用户、本 Agent 可见且已启用的技能
  chat_model = create_chat_model(...)  # 创建本轮使用的模型客户端
  raw_tools = get_available_tools(...)  # 收集配置工具、内置工具、插件工具和可用的 MCP 工具 
    ExtensionsConfig.from_file()  # MCP 工具装配从这里读取服务配置；当前共享 mcpServers 为空
  # 按交互策略裁剪工具，并按需加入项目文档等辅助工具 agent.py:1444
  append_task_continuity_tools(authorization_candidates, resolved_app_config)  # 加入 task_note/history_search/history_read
  authorized_tools, _authz_provider = apply_tool_authorization(...)  # 当前启用 RBAC，按本轮用户的角色筛选工具
  final_tools, setup = assemble_deferred_tools(...)  # 当前开启 tool_search，为发现的 MCP 工具准备按需发现目录
  final_tools.extend(late_tools)  # 合并授权处理后保留的辅助工具 agent.py:1463

  middlewares = build_middlewares(...)  # 装配中间件
  system_prompt = apply_prompt_template(...)  # 装配系统提示词（skill, tool,运行策略）
  bound_middlewares = normalize_middleware_state_schemas(middlewares, mode)  # 根据mode把已经组装好的中间件列表复制一份，交给 Agent
  graph = create_agent(model=chat_model, tools=final_tools, middleware=bound_middlewares, system_prompt=system_prompt, schema)
  return _complete_assembly(...)
```

#### 2.2.2可视化提示词组装

```txt
START  lead_agent / ecnu-plus

① 创建 Agent 时装配基础 system_prompt
  lead_prompt_overlay.prepend
    Use our organization's terminology in reports.

  SYSTEM_PROMPT_TEMPLATE.format(...)
    <role>  DeerFlow 2.0
    用户输入边界与上下文规则
    <thinking_style> 与 <clarification_system>
    <skill_system>  当前启用延迟发现，有可用技能时列出 <skill_index>
    <available-deferred-tools>  有延迟加载的 MCP 工具时出现
    <subagent_system>  Ultra 且允许委派时出现
    <working_directory>  上传、工作区和产物路径
    <response_style>、<citations>、<critical_reminders>

  lead_prompt_overlay.append
    Conclude with decisions and unresolved questions.

  PromptOverlay.apply() 用空行连接以上三部分
  create_agent(system_prompt=system_prompt, tools=final_tools, ...)

② 准备本轮消息状态
  本轮有附件时，把 <current_uploads> 加入用户消息
  日期作为 SystemMessage；可注入的 <memory> 作为 HumanMessage
  历史达到 32,000 token 触发条件时生成或更新 summary_text

③ 每次模型调用前组装 ModelRequest
  清洗用户输入、脱敏、裁剪工具结果视图
  按本轮设置加入项目、文档索引、客户端能力和语言偏好
  用户输入 /技能名时，加入该技能的 SKILL.md 正文
  按需注入 <durable_context_data>
    包括摘要、目标、已加载技能、产物索引和任务笔记
  按本轮权限、知识范围和延迟发现结果调整可见工具

④ 合并并发送
  SystemMessageCoalescingMiddleware
    把 ① 的基础 system_prompt 与运行时 SystemMessage 合并到首条消息
    prepend 和 append 都在基础块内，日期等运行时系统内容可继续拼在其后
  model_.ainvoke([合并后的 SystemMessage, *其余消息])

END
```

#### 2.2.1 可视化中间件组装

```python
① 初始化  before_agent
  KnowledgeScopeMiddleware   确定本轮知识库检索范围
  ThreadDataMiddleware       准备线程的文件目录
  UploadsMiddleware          将本轮附件信息加入用户消息
  SandboxMiddleware          绑定沙箱和技能作用域
  ToolProgressMiddleware     重置本轮工具进展跟踪
  DynamicContextMiddleware   按需加入日期和记忆
  TodoMiddleware             初始化计划相关状态 [Pro / Ultra]
  LoopDetectionMiddleware    初始化循环检测
  TokenBudgetMiddleware      初始化本次 Run 的 token 预算

② 模型循环

  2.1 准备这一轮  before_model
    RunInputAdmissionMiddleware     接收运行中到达的新输入
    SandboxMiddleware              满足条件时在后台预热沙箱
    Mentions                      处理团队 @ 提及 [agent-teams 加载成功时装配]
    ArtifactCaptureMiddleware      从已有工具结果登记产物
    DurableContextMiddleware       保存供后续模型步骤使用的上下文
    DeerFlowSummarizationMiddleware 按阈值压缩长对话历史
    TodoMiddleware                 整理计划状态 [Pro / Ultra]
    DeferredToolFilterMiddleware   更新延迟工具的本轮状态 [有延迟 MCP 工具]

  2.2 调用模型  awrap_model_call，外层到内层
    InputSanitizationMiddleware          清洗用户输入并标记边界
    KnowledgeScopeMiddleware             按本轮知识范围处理消息和工具列表
    ToolOutputBudgetMiddleware           控制送给模型的工具结果长度
    PiiRedactionMiddleware               脱敏敏感信息
    DanglingToolCallMiddleware           修补缺少结果的历史工具调用
    LLMErrorHandlingMiddleware           处理模型异常，按条件重试
    ToolReceiptMiddleware                按配置呈现工具执行回执
    ReadBeforeWriteMiddleware            压缩被「先读后写」拦截的历史参数
    ToolProgressMiddleware               加入工具停滞提示
    ToolErrorHandlingMiddleware          整理历史工具结果的模型视图
    DynamicContextMiddleware             加入项目、客户端和语言上下文
    SkillActivationMiddleware            按需载入显式激活的技能正文
    DurableContextMiddleware             加入摘要、技能和产物等上下文
    TodoMiddleware                       按计划状态调整模型请求 [Pro / Ultra]
    DeferredToolFilterMiddleware         隐藏尚未发现的工具 schema [有延迟 MCP 工具]
    SystemMessageCoalescingMiddleware    合并为一条置顶系统消息
    LoopDetectionMiddleware              加入重复调用提示
    TokenBudgetMiddleware                加入预算提醒并实施预算限制
    ModelContentCompatibilityMiddleware  适配模型支持的消息格式
    RunInputMiddleware                   按当前输入状态调整可见工具

    MODEL  调用本次选中的模型，默认 ecnu-plus
    返回   模型结果沿已进入的包装层逆序退出

  2.3 检查模型输出  after_model
    ClarificationMiddleware         如果要向用户澄清，去掉同批的其他工具调用
    SafetyFinishReasonMiddleware    处理模型供应商报告的安全终止
    ModelLengthFinishReasonMiddleware 处理模型输出达到长度上限
    TerminalResponseMiddleware      对工具执行后的空白终结回复提供兜底
    CompletedSubagentUsageMiddleware 回填已完成子 Agent 的用量
    TokenBudgetMiddleware           检查本轮结果与累计预算
    SubagentLimitMiddleware         限制委派数量 [Ultra 且允许委派]
    LoopDetectionMiddleware         记录工具调用模式，判断是否重复
    TitleMiddleware                 按条件生成会话标题
    TokenUsageMiddleware            记录模型用量
    TodoMiddleware                  更新计划状态 [Pro / Ultra]
    DurableContextMiddleware        收集后续步骤需要保留的上下文
    RunInputAdmissionMiddleware     如果新输入让旧计划失效，跳回 2.1 重新规划

③ 有待执行工具时，执行工具  awrap_tool_call，外层到内层
  KnowledgeScopeMiddleware          按本轮知识范围约束检索
  ToolOutputBudgetMiddleware        对过长结果外置或截断
  ToolResultSanitizationMiddleware   清洗工具返回内容
  PiiRedactionMiddleware            脱敏工具返回内容
  SandboxMiddleware                 管理工具执行期间的沙箱租约
  ToolReceiptMiddleware             生成执行回执，也记录内层拦截结果
  ArtifactResolutionMiddleware      将产物句柄解析为具体参数
  GuardrailMiddleware               用当前 RBAC 检查调用权限
  SandboxAuditMiddleware            审查 bash 命令
  ReadBeforeWriteMiddleware         拦截尚未读取当前版本的文件写入
  HarnessGuardMiddleware            检查重复错误等执行异常模式
  ToolProgressMiddleware            跟踪实际工具结果，必要时提示换策略
  ToolErrorHandlingMiddleware        将工具异常转换成可读的工具结果
  DeferredToolPromotionAuditMiddleware 记录工具发现结果 [有延迟 MCP 工具]
  DeferredToolFilterMiddleware      拦截尚未发现的延迟工具 [有延迟 MCP 工具]
  ClarificationMiddleware           接管 ask_clarification
  RunInputMiddleware                协调运行中新输入、子任务与计划更新

  TOOL  执行实际工具，或由包装层提前返回结果
  返回  工具结果沿已进入的包装层逆序退出

  普通工具完成 → 回到 2.1，模型读取工具结果
  满足直接返回条件 → 进入 ④，例如澄清问题直接交给用户

④ 进入图退出分支时收尾  after_agent
  RunInputMiddleware      先检查是否还有新输入或回执；有则回到 2.1
  TokenBudgetMiddleware   清理本次预算跟踪状态
  LoopDetectionMiddleware 清理本轮循环检测状态
  MemoryMiddleware        将本轮内容交给记忆更新流程
  TitleMiddleware         必要时补齐会话标题
  TodoMiddleware          收尾计划状态 [Pro / Ultra]
  SandboxMiddleware       按生命周期规则释放沙箱资源

END
```

### 2.3 run/wait

```python
@router.post("/{thread_id}/runs/wait", response_model=dict)
async def wait_run(thread_id, body: RunCreateRequest, request, idempotency_key):
    1. get 流式输出 bridge(RedisStreamBridge) & 运行管理器 run_mgr(RunManager)
       按当前用户和 thread 限定幂等键范围
    2. started = await start_run_reporting_reuse(...)
       2.1 读取 config.yaml & app.state，组装 run_ctx(RunContext) 运行时上下文
       2.2 agent_factory = get LangGraph 图组装函数 assemble_lead_agent
       2.3 graph_input = 规范化后的普通输入，恢复中断时用 Command(resume=...)
       2.4 读取 body、app.state、thread_id 等，组装 config 运行时配置
       2.5 async with goal_thread_lock(thread_id): 串行化同一 thread 的准入
           2.5.1 run_events 还没有消息且 checkpoint 有消息时，补录旧消息
           2.5.2 为当前请求生成候选 admission_run_id
           2.5.3 await bridge.start_producer_lease(admission_run_id) 尝试登记 Redis 生产者租约
           2.5.4 record = await admit_run(...) 创建或复用 run record
                 幂等命中且请求一致时直接 return RunStart(record, created=False, reused=True)
                 新 run 才执行下面两步
           2.5.5 worker = run_after_metadata(record) 创建 worker 协程
           2.5.6 record.task = asyncio.create_task(worker) 把协程交给 Gateway 的事件循环
                 从这里开始 3.A 和 3.B 并发推进，两边通过 run_id 对应的 Redis Stream 交接
       2.6 return RunStart(record, created=True, reused=False)

    3.A record, reused = started.record, started.reused
		# MemoryStreamBridge 的特殊处理
        3.2 if record.task is not None(当前 Gateway 持有运行任务的对象) or record.store_only(当前 Gateway 拿到的是从 RunStore 还原的运行记录):
                completed = await wait_for_run_completion(bridge, record, request, run_mgr, apply_on_disconnect=started.created记录客户端携带同一个幂等键)
                    1. if await _terminal_record_stream_missing(bridge, record):run 已结束且对应的 Redis Stream 是否已清理
                           return True
                    2. consumer = asyncio.ensure_future(_consume_until_terminal(...))创建“监听 run 执行结束”的协程
                        while True:
                            async for entry in bridge.subscribe(run_id, last_event_id=resume_from_event_id):
                                1. END_SENTINEL：收到 Worker 发布的结束信号，return True正常结束等待。
                                2. StreamGap：历史事件已被淘汰或清理。if 确认运行已结束且无保留事件return True, else resume_from_event_id = 最新的事件 break
                                3. HEARTBEAT_SENTINEL：定时心跳。检查worker是否已被孤儿恢复机制处理，满足安全退出条件则结束等待。
                                # 3通常是正在执行一个耗时 60 秒的工具调用，期间没有向 Redis 写入任何消息，这时候就需要通过心跳判断worker是否已经死亡
                                # Redis 订阅意外结束且没有收到 END 或 StreamGap 时抛出异常
                                # 每次退出订阅都会通过 aclose() 关闭异步生成器
                       watcher = asyncio.ensure_future(_wait_for_client_disconnect(...))创建“客户端断开连接”的协程
                 	3.while True:
                      	done, pending = await asyncio.wait(waiting, return_when=asyncio.FIRST_COMPLETED)当前 HTTP 请求协程挂起，等待两个任务中任意一个完成
					    if consumer in done: return True
					    if watcher 正常完成: return False
                        # 如果 watcher 被取消或者发生异常，于是把 watcher 从等待集合中移除。
                        # 两个任务同时完成时优先处理 consumer
                    4. finally:
                           stop_watching.set()停止两个监听任务
                           # 先找出仍在执行的监听任务，向未完成的协程发送取消请求
                           if 客户端断开、本次请求创建了 run、run 仍在本地执行:
                               if record.on_disconnect == "cancel"观察到客户端断开或 HTTP 请求任务被取消:
                                   await await_drained(run_mgr.cancel(record.run_id))
                                       record.abort_event.set() 通知 worker 停止执行
                                       record.task.cancel() 取消正在运行的 worker
                                       将 run 状态更新为 interrupted
                               if record.on_disconnect == "continue": 后台 worker 继续执行
                           # on_disconnect 默认是 cancel，幂等重试请求断开连接时不会取消原来的 run
                           # HTTP 请求协程本身被取消时，也会执行断开处理并重新抛出 CancelledError
            else:
                completed = True
    3.B Gateway 的事件循环运转到 worker(2.5.5)
        ...

    4. 3.A 的 wait_for_run_completion(...) 返回，继续执行 wait_run()
       if completed:
           4.1 record = await _refresh_store_backed_run(run_mgr, record)刷新 RunRecord 的运行状态
               if not record.store_only: return record 当前请求与本地 worker 共享同一个 RunRecord
               row = await run_mgr._store.get(record.run_id)
               从 PostgreSQL 的 runs 表刷新 record.status、error、stop_reason
           4.2 if not reused:判断是否为幂等重试
                   return await read_wait_run_result(request, record)
                       if record.status != error and record.final_checkpoint_id and not record.ownership_lost:
                           accessor, config = await abuild_checkpoint_state_accessor(..., checkpoint_id=record.final_checkpoint_id) 获取checkpoint访问器
                           snapshot = await accessor.aget(config)从 checkpoint 中还原本次 run 的最终图状态
                               await graph.aget_state(config)
                           if checkpoint_exists(snapshot):序列化 messages 等状态数据，作为完整 JSON 返回给客户端
                               return serialize_channel_values_for_api(snapshot.values) 
                       return serialize_wait_run_status(record)
                       # 缺少最终 checkpoint、读取失败或 run 出错时，回退到运行状态
                       # 使用 3.B 第 7 步记录的 final_checkpoint_id
                       # 避免同一 thread 后续的 run 更新 checkpoint，导致当前请求读到其他 run 的结果
    5. return serialize_wait_run_status(record)
       # 幂等重试或客户端提前断开时走到这里
       # result = {"status": record.status.value, "error": record.error, "__error__": {"error": name, "message": record.error}}	return result
```

- 多 Gateway 部署下，同一个 Run 只由一个 Worker 执行，但幂等重试请求可能被转发到另一个 Gateway。该 Gateway 从数据库获取 `store_only=True` 的运行快照，并通过 Redis 订阅事件流等待执行结束。由于不同 Gateway 之间不共享内存，且 END 仅表示事件流结束，不携带最终运行状态，因此收到 END 后需要重新查询数据库，刷新 `record.status`、`error` 和 `stop_reason`，再返回给客户端。

- 我发现的issue和解决方案：

  - ```python
    Gateway                         Worker 清理任务
       │                                 │
       ├─ 获取 record.status = success    │
       ├─ 检查事件流存在                  │
       │                                 ├─ 删除事件流（包含 END）
       ├─ 创建并调度 consumer             │
       ├─ 开始订阅事件流                  │
       ├─ 收到心跳                        │
       ├─ 收到心跳                        │
       └─ 无限等待……                     │
        
    Consumer                         Redis
        │                              │
        ├── EXISTS run_id ────────────→│
        │←────────────── 返回 1 ────────┤
        │                              │
        │                         DEL run_id  ← cleanup
        │                              │
        ├── 首次读取 ──────────────────→│
        │←────────────── 空结果 ─────────┤
        │                              │
        ├── XREAD BLOCK ──────────────→│
        │←────────────── 超时 ──────────┤
        └── 产生 HEARTBEAT
        
        
    RedisStreamBridge 内部有一个变量：
    stream_observed = False 用于记录消费者是否已经观察到事件流。
    
    情况一：已经读取过数据，之后 Stream 被删除
    读取 metadata
        ↓
    stream_observed = True
        ↓
    Stream 被删除
        ↓
    下一次读取发现 Stream 不存在
        ↓
    产生 StreamGap
        ↓
    Gateway 通过已有逻辑处理
    这种情况原本就能处理。
    
    情况二：首次读取之前 Stream 就被删除
    EXISTS 返回存在
        ↓
    Stream 被删除
        ↓
    首次读取为空
        ↓
    stream_observed = False
        ↓
    RedisStreamBridge 认为生产者可能还没发布消息
        ↓
    持续阻塞读取，产生 HEARTBEAT
        ↓
    无限等待
    ```

  - ```python
    completed = await wait_for_run_completion(...)
    
        # 🔴 删除原来的第 1 步，移动到消费者内部
    
        consumer = asyncio.ensure_future(_consume_until_terminal(...))
    
            # 🟢 修改一：在消费者内部检查流是否已清理	修改一：缩小竞态窗口。 将存在性检查移入消费者内部，消除额外的任务调度间隙，但 EXISTS 和首次读取仍然不是原子操作。
            if await _terminal_record_stream_missing(bridge, record):
                return True
    
            while True:
                stream_entry_seen = False  # 🟢 新增
    
                async for entry in bridge.subscribe(...):
    
                    1. END_SENTINEL：
                        return True
                    
    
                    2. StreamGap：
                        # 原有逻辑不变
    
                    3. if entry is HEARTBEAT_SENTINEL:
    
                        # 🟢 修改二：首次收到数据前，复查事件流 修改二：解决竞态发生后的无限等待。 即使事件流恰好被删除，也能通过心跳复查发现，并安全结束等待。
                        if not stream_entry_seen and await _terminal_record_stream_missing(bridge, record)判断流是否还存在:
                            return True
    
                        # 原有孤儿恢复逻辑不变
    
                    4. else: 普通事件
                        stream_entry_seen = True  # 🟢 新增
    
        watcher = asyncio.ensure_future(_wait_for_client_disconnect(...))
            # 原有逻辑不变
    ```

  - 

#### 2.3.1 RedisStreamBridge

```python
Run 执行完成
    ↓
持久化运行结果
    ↓
发布 END
    ↓
60 秒后清理 Stream
    ↓
客户端可能再次请求历史 Run
```

