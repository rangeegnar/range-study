# OpenSandbox 架构

## 1.系统架构 & 文件夹目录

### 1.1系统架构

![architecture-overview](./assets/architecture-overview.svg)

#### 1. APPLICATIONS, AGENTS & OPERATORS

| 组件                  | 用途                                     |
| --------------------- | ---------------------------------------- |
| Sandbox SDKs          | Python、Java、Go 等程序通过 SDK 操作沙箱 |
| Code Interpreter SDKs | 在沙箱中运行代码，支持有状态的代码解释器 |
| osb CLI               | 人通过命令行管理、操作沙箱               |
| MCP Server            | 让支持 MCP 的 AI Agent 调用沙箱工具      |

注意这一层下面有**两条不同颜色的箭头**，左边橙色，右边蓝色。

#### 2. LIFECYCLE CONTROL PLANE 生命周期控制面 🟠

OpenSandbox 的服务端，使用 FastAPI 实现

```
FastAPI lifecycle server
├── API auth              身份认证
├── tenant namespaces     租户隔离
├── orchestration         资源编排
├── Templates             模板管理
├── snapshots             快照管理
└── endpoint discovery    端点发现
```

旁边的 `Metadata store` 是 SQLite 或 PostgreSQL 数据库。数据库主要保存快照和模板的元数据。运行中的沙箱状态以 Docker 或 Kubernetes 中的实际资源为准。

#### 3. RUNTIME BACKENDS 运行时后端 🟠

Server 收到创建请求后，RUNTIME BACKENDS真正把沙箱创建出来。

```python
OpenSandbox Server 三种主要运行方式
│
├── Docker                         单机运行时
│   └── Container                  Docker 容器
│
└── Kubernetes                     集群运行时
    │
    ├── Container Providers        容器沙箱
    │   │
    │   ├── BatchSandbox           OpenSandbox 自研
    │   │   ├── 按需创建 Pod
    │   │   └── 从预热 Pool 分配 Pod
    │   │
    │   └── agent-sandbox          Kubernetes 社区提供
    │
    └── Fast Sandbox               虚拟机沙箱
        └── FastPath               快速调度服务
            └── Fastlet Pod        预热的 microVM 宿主
                ├── Firecracker microVM
                ├── Firecracker microVM
                └── Firecracker microVM
```

| 方式         | 隔离环境     | 适用场景                 |
| ------------ | ------------ | ------------------------ |
| Docker       | 容器         | 本地开发、单机部署       |
| Kubernetes   | Pod / 容器   | 集群部署、资源调度       |
| Fast Sandbox | 轻量级虚拟机 | 快速启动、高密度、强隔离 |

图中的 `Pool` 表示预热资源池，可以提前创建一批环境，收到请求时直接分配。

**OpenSandbox 提供统一的管理接口，底层运行环境可以替换。**

#### 4. SANDBOX ENVIRONMENT沙箱内部 ⭐

沙箱数据面（Sandbox Data Plane）负责具体任务的执行。

```
┌──────── Container / Pod / microVM ────────┐
│                                          │
│  ┌──────────┐  ┌────────┐  ┌──────────┐  │
│  │   User   │  │ execd  │─►│ Jupyter  │  │
│  │ workload │  │        │  │ Optional │  │
│  └──────────┘  └────────┘  └──────────┘  │
└──────────────────────────────────────────┘
```

**User workload（用户工作负载）**：用户实际运行的程序，例如 Python 脚本、Node.js 服务、Chrome 浏览器、AI Agent 生成的代码等。

**execd（执行守护进程）**：OpenSandbox 部署在每个沙箱内部的核心组件，使用 Go 实现，默认监听 `44772` 端口。负责接收外部请求，提供命令执行、文件读写、交互式终端（PTY）、资源监控和代码执行等能力。

 **Jupyter（可选）**：提供有状态的代码执行环境，支持多轮执行共享变量、函数和内存数据，适用于 AI Agent 数据分析等场景。

**Node Agent（节点级采集组件，可选）**：部署在宿主机节点上，负责多个沙箱的日志采集、系统调用审计和数据持久化。

#### 5. ENDPOINT ACCESS · ALTERNATIVE ROUTES访问沙箱 🔵

三种可选路径

```
方式一 Direct: SDK ───────────────────► Sandbox
方式二 Server Proxy: SDK ───► Server ───────► Sandbox
方式三 Ingress: SDK ───► Ingress ──────► Sandbox

              Resolved endpoint
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
       User workload             execd
       用户应用端口 8000        执行服务端口 44772
```

OpenSandbox 支持两类访问。

- **访问 execd**，例如执行 `ls`、上传文件、打开终端。
- **直接访问用户应用**，例如沙箱里面启动了一个监听 `8000` 端口的 Web 服务，外部可以通过解析出的端点访问它。

#### 6. OUTBOUND CONTROLS沙箱访问外部🟢

```
沙箱中的用户程序
       │
       ▼
    Egress
       │
       ├── DNS 域名策略
       ├── nftables 网络策略
       └── Credential Vault 凭据注入
       │
       ▼
External APIs & Services
```

Ingress 和 Egress对比

|          | Ingress                     | Egress                  |
| -------- | --------------------------- | ----------------------- |
| 中文     | 入口                        | 出口                    |
| 方向     | 外部 → 沙箱                 | 沙箱 → 外部             |
| 主要职责 | 请求路由                    | 出站访问控制            |
| 典型场景 | Agent 访问沙箱中的 Web 服务 | Python 程序调用外部 API |

#### 7.Protocols协议

图中最底部的 `Public contracts · specs/` 则是各组件共享的 OpenAPI 接口规范，规定了它们之间如何通信。

```
Python SDK ──┐
Go SDK ──────┼──► POST /v1/sandboxes ──► Server
Java SDK ────┘
```

#### 8.一次调用

```bash
Client / AI Agent
    │
    ├── ① 资源准备与生命周期管理 🟠
    │      │
    │      ▼
    │   POST /v1/sandboxes
    │      ├── image             容器镜像
    │      ├── snapshotId        快照
    │      └── templateId        microVM 模板
    │      │
    │      ▼
    │   OpenSandbox Server
    │      ├── 身份认证
    │      ├── 租户隔离
    │      └── 资源与策略校验
    │      │
    │      ▼
    │   Runtime Backends
    │      ├── Docker        → Container
    │      └── Kubernetes
    │            ├── Container Providers → Pod
    │            └── Fast Sandbox → Fastlet → microVM
    │      │
    │      ▼
    │   Sandbox Ready
    │      ├── 运行状态 Running
    │      └── execd 健康检查通过
    │
    ├── ② 端点解析与数据面执行 🔵
    │      │
    │      ▼
    │   GET /v1/sandboxes/{sandboxId}/endpoints/{port}
    │      │
    │      ▼
    │   Server 返回 Endpoint + 认证信息
    │      │
    │      ▼
    │   Endpoint Access
    │      ├── Direct
    │      ├── Server Proxy
    │      └── Ingress
    │      │
    │      ▼
    │   Sandbox Environment
    │      ├── execd (44772)
    │      │     ├── 命令执行 SSE
    │      │     ├── 文件操作
    │      │     ├── 交互式终端 WebSocket
    │      │     └── Jupyter 代码执行
    │      ├── Egress (18080)    出站策略管理
    │      └── User workload     用户应用服务
    │
    ├── ③ 出站策略与凭据注入 🟢
    │      │
    │      ▼
    │   User workload 发起外部请求
    │      │
    │      ▼
    │   Egress（启用时）
    │      ├── 平台安全基线校验
    │      ├── DNS 域名过滤
    │      ├── nftables 网络过滤
    │      └── networkPolicy 策略检查
    │      │
    │      ├── 拒绝 → 阻断请求
    │      └── 允许
    │            │
    │            ▼
    │         Credential Vault（可选）
    │            └── 注入认证凭据
    │            │
    │            ▼
    │         External APIs & Services
    │
    └── ④ 后续生命周期管理 🟠
           ├── Renew       续期
           ├── Pause       暂停
           ├── Resume      恢复
           ├── Snapshot    创建快照
           ├── Expiration  到期自动回收
           └── Delete      主动销毁
```

### 1.2 核心文件目录

```bash
OpenSandbox/
├── server/                    # 生命周期控制面（Python）
├── components/                # 运行时核心组件（Go）
│   ├── execd/                 # 沙箱内部执行引擎
│   ├── ingress/               # 入站网关
│   ├── egress/                # 出站网络控制
│   ├── nodeagent/             # 节点日志与审计采集
│   └── internal/              # 公共组件
├── sdks/                      # 客户端 SDK
│   ├── sandbox/               # 沙箱管理与操作
│   ├── code-interpreter/      # 代码解释器
│   └── mcp/                   # MCP 集成
├── kubernetes/                # Kubernetes Operator（Go）
├── specs/                     # OpenAPI 接口定义
├── cli/                       # osb 命令行工具
├── console/                   # Web 管理控制台
├── manifests/charts/          # Helm 部署配置
├── examples/                  # 使用示例
├── docs/                      # 官方文档
├── oseps/                     # 技术设计提案
├── benchmark/                 # 性能测试
└── tests/                     # 端到端测试
```

#### 1.2.1 components/

```
components/
├── execd/                  # 沙箱内部的执行守护进程（当前重点）
│   ├── main.go             # Go 程序入口
│   ├── bootstrap.sh        # Linux 容器启动脚本
│   ├── install.bat         # Windows 安装脚本
│   ├── Dockerfile          # execd 镜像构建
│   ├── configs/            # 配置文件
│   ├── native/             # 原生辅助程序
│   ├── pkg/                # 核心源码
│   │   ├── flag/           # 启动参数解析
│   │   ├── web/            # HTTP 路由、请求处理
│   │   ├── runtime/        # 命令执行、进程管理
│   │   ├── lifecycle/      # 生命周期钩子
│   │   ├── resources/      # CPU、内存资源采样
│   │   ├── isolation/      # 进程隔离
│   │   ├── jupyter/        # Jupyter 代码执行
│   │   ├── vfs/            # 虚拟文件系统
│   │   ├── watch/          # 文件变更监听
│   │   ├── binding/        # 运行时绑定
│   │   ├── sessionresource/
│   │   ├── cgroupfs/
│   │   ├── clone3compat/
│   │   ├── cabundle/
│   │   ├── ebpf/
│   │   ├── telemetry/      # 可观测性
│   │   ├── log/
│   │   └── util/
│   ├── docs/
│   └── tests/
│
├── egress/                 # 沙箱出站网络控制
│   ├── main.go
│   ├── pkg/
│   │   ├── dnsproxy/       # DNS 代理
│   │   ├── policy/         # 网络策略
│   │   ├── iptables/
│   │   ├── nftables/
│   │   ├── credentialvault/
│   │   └── ...
│   ├── mitmproxy/
│   ├── scripts/
│   └── tests/
│
├── ingress/                # 沙箱入站访问网关
│   ├── main.go
│   ├── pkg/
│   │   ├── proxy/          # 请求代理
│   │   ├── sandbox/        # 沙箱信息
│   │   ├── signature/      # 签名验证
│   │   ├── renewintent/    # 访问续期
│   │   └── ...
│   └── docs/
│
├── internal/               # 各 Go 组件共享的公共代码
│   ├── cmd/
│   ├── logger/
│   ├── safego/
│   ├── supervisor/
│   ├── telemetry/
│   └── version/
│
├── nodeagent/              # Kubernetes 节点日志及运行记录采集
│   ├── main.go
│   ├── cmd/
│   ├── internal/
│   ├── pkg/
│   └── test/
│
└── e2b-shim/               # E2B 兼容层（目前处于脚手架阶段）
    ├── main.go
    └── pkg/
        ├── config/
        └── service/
```

## 2.服务器内部架构 & 文件夹目录

### 2.1 服务器内部架构

<img src="./assets/server-architecture.svg" style="width:80%; display:block; margin:auto;" />

#### 1. CLIENTS 客户端 🟠

```
Sandbox SDKs ──┐
               │
osb CLI ───────┼──► Lifecycle API ──► FastAPI Server
               │
MCP Server ────┘
```

所有客户端通过统一的生命周期 API 与 Server 交互。

#### 2. MIDDLEWARE 中间件层 🟠

客户端的 HTTP 请求进入 Server 后，首先经过中间件处理。

```
Middleware
├── Auth               API Key 身份认证
├── Request ID         请求唯一标识
├── Date Header        HTTP 时间响应头
├── HTTP Metrics       请求指标采集
└── CORS               跨域访问控制
```

**Tenants（租户管理）** 为认证中间件提供租户身份解析能力。

```
API Key A ──► Tenant A ──► Namespace A
API Key B ──► Tenant B ──► Namespace B
API Key C ──► Tenant C ──► Namespace C
```

启用 Kubernetes 多租户模式后，不同租户通过独立的 Namespace 隔离沙箱资源。

#### 3. API LAYER · THIN ROUTERS 接口路由层 🟠

中间件处理完成后，请求进入对应的 API 路由。

| 模块           | 职责                      |
| -------------- | ------------------------- |
| Lifecycle      | 沙箱生命周期管理          |
| Proxy          | HTTP / WebSocket 反向代理 |
| Pool           | 资源池管理                |
| Templates      | 模板管理                  |
| Network Policy | 网络策略管理              |
| Devops         | 运维与诊断                |
| Metrics        | 监控指标                  |

图中的 `Thin Routers` 表示轻量级路由设计。

```
HTTP Request
    │
    ▼
API Router
    ├── 接收请求
    ├── 校验请求参数
    ├── 调用 Service
    └── 返回响应结果
```

**API 层负责接口处理，具体业务逻辑交给 Service 层。**

#### 4. SERVICE LAYER 服务层 🔵 ⭐

这是 Server 内部最核心的部分，负责沙箱生命周期管理、业务逻辑处理和运行时分派。

```
Service Layer
│
├── SandboxService                 统一生命周期接口
│   │
│   ├── DockerSandboxService
│   │   ├── Containers             容器管理
│   │   ├── Volumes                存储卷管理
│   │   └── Ports                  端口管理
│   │
│   └── CompositeSandboxService    Kubernetes 组合服务
│       ├── Container Providers
│       │   ├── BatchSandbox
│       │   └── agent-sandbox
│       └── FastSandboxService
│           └── FastPath → Fastlet → microVM
│
├── Snapshots                      快照管理
├── Templates                      模板管理
└── ExtensionService               扩展能力
```

**SandboxService（统一服务接口）**：定义创建、查询、删除、暂停、恢复等统一操作，上层 API 无需了解底层运行时的具体实现。

**CompositeSandboxService（组合服务）**：在 Kubernetes 模式下，根据请求参数将操作分派给不同的运行时实现。

| 请求参数或标识       | 分派目标             |
| -------------------- | -------------------- |
| `image`              | Kubernetes 容器沙箱  |
| `templateId`         | Fast Sandbox microVM |
| `snapshotId`         | 根据快照所属后端决定 |
| `fsb-` 前缀的沙箱 ID | FastSandboxService   |

#### 5. INTEGRATIONS 集成与后台任务 🟢

图中右侧的 Integrations 负责后台控制任务及可观测性集成。

```
Integrations
├── Renew-on-Access       访问时自动续期
├── Auto-Pause            空闲沙箱自动暂停
└── OpenTelemetry         链路追踪与指标导出
```

例如，启用访问时续期后，系统可以根据观测到的访问活动自动更新沙箱到期时间，减少客户端主动发送心跳的需要。

#### 6. REPOSITORIES · RECORDS ONLY 数据持久化层

Server 通过 SQLite 或 PostgreSQL 保存自身管理的目录数据。

```
Repositories
│
├── Snapshot Metadata      快照元数据
│
└── Template Catalog       模板目录
       │
       ▼
 SQLite / PostgreSQL
```

这里有一个非常重要的架构设计。

**Server 数据库只持久化自身管理的目录记录，运行中的沙箱状态由运行时维护。**

| 数据                | 权威数据来源        |
| ------------------- | ------------------- |
| Docker 沙箱状态     | Docker Container    |
| Kubernetes 沙箱状态 | Kubernetes CR       |
| Fast Sandbox 状态   | Fast Sandbox CR     |
| 快照元数据          | SQLite / PostgreSQL |
| 模板目录            | SQLite / PostgreSQL |

这样可以避免同时维护两份沙箱实时状态所产生的数据一致性问题。

#### 7. RUNTIME BACKENDS 运行时后端 🟠

Service 层完成业务逻辑处理后，将实际的资源操作委托给运行时后端。

```
Runtime Backends
│
├── Docker
│   ├── Containers              容器
│   ├── Volumes                 存储卷
│   └── Image Snapshots         镜像快照
│
├── Kubernetes Resources
│   ├── BatchSandbox            沙箱资源
│   ├── Pool                    预热资源池
│   └── SandboxSnapshot         快照资源
│
└── Fast Sandbox CRs
    ├── Sandbox                 microVM 沙箱资源
    ├── SandboxPool             Fastlet 容量管理
    └── SandboxTemplate         microVM 模板
```

图中的 `Source of Truth for Running Sandboxes` 表示运行时资源是判断沙箱实际状态的权威依据。

#### 8. 一次调用

以客户端创建沙箱为例。

```
Client / AI Agent
    │
    │ POST /v1/sandboxes
    ▼
FastAPI Server
    │
    ├── ① Middleware 中间件层 🟠
    │      ├── API Key 身份认证
    │      ├── Tenant 租户解析
    │      ├── Request ID
    │      └── HTTP Metrics
    │
    ├── ② API Layer 接口路由层 🟠
    │      ├── Lifecycle Router
    │      ├── 请求参数校验
    │      └── 调用 SandboxService
    │
    ├── ③ Service Layer 服务层 🔵
    │      │
    │      ├── runtime.type = docker
    │      │      └── DockerSandboxService
    │      │
    │      └── runtime.type = kubernetes
    │             └── CompositeSandboxService
    │                    ├── Container Providers
    │                    └── FastSandboxService
    │
    ├── ④ Runtime Backends 运行时后端 🟠
    │      ├── 创建 Docker Container
    │      ├── 创建或分配 Kubernetes Pod
    │      └── 分配 Firecracker microVM
    │
    ├── ⑤ 返回创建结果
    │      ├── Sandbox ID
    │      ├── Status
    │      └── expiresAt（如已配置）
    │
    └── ⑥ SDK 完成就绪检查
           ├── 获取 execd Endpoint
           └── execd 健康检查

                Sandbox Ready
```

#### 9. 核心设计原则

图中最底部强调了两条架构规则。

**Rule 1 — API 层通过 Service 层操作运行时**

```
API Router → SandboxService → Runtime Backend
```

将 Docker、Kubernetes、Fast Sandbox 的实现细节封装在服务层。

**Rule 2 — 运行时资源是沙箱状态的权威来源**

```
查询沙箱状态
    │
    ▼
SandboxService
    ├── Docker API       → 查询 Container
    ├── Kubernetes API   → 查询 Kubernetes CR
    └── Fast Sandbox     → 查询沙箱状态
```

数据库负责快照和模板目录的持久化，运行时负责维护沙箱的真实状态。

**整张 Server 架构图最值得学习的三个设计思想是分层架构、面向接口编程和运行时解耦。**

### 2.2 核心目录结构

```bash
opensandbox_server/
├── __init__.py          # Python 包初始化
├── main.py              # FastAPI 应用入口，组装各个模块
├── cli.py               # 命令行入口，启动服务、初始化配置
├── config.py            # 配置加载、定义与校验
├── constants.py         # 全局共享常量
├── logging_config.py    # 日志配置
├── startup_guard.py     # 服务启动安全检查
├── py.typed             # Python 类型支持标记
│
├── api/                 # API 路由层，接收 HTTP 请求
├── middleware/          # 中间件，认证、限流、请求追踪
├── services/            # 核心业务逻辑，沙箱生命周期与运行时管理
├── repositories/        # 数据持久化，快照与模板元数据存储
├── tenants/             # 多租户管理与租户身份解析
├── extensions/          # 沙箱扩展参数定义、校验与转换
├── integrations/        # 外部系统集成、自动续期、自动暂停、可观测性
└── examples/            # Docker、Kubernetes 配置及模板样例
```

#### 2.2.1 services/

```bash
services/
├── __init__.py                    # 服务模块初始化与公共接口导出
│
├── factory.py                     # 运行时工厂，根据配置创建沙箱服务
├── sandbox_service.py             # 沙箱生命周期抽象接口
├── composite_service.py           # Kubernetes 容器与 Fast Sandbox 请求分派
├── extension_service.py           # 沙箱扩展信息读取接口
├── activity_recorder.py           # 沙箱活动记录接口
├── runtime_resolver.py            # 安全运行时解析与校验（gVisor、Kata 等）
│
├── constants.py                   # 服务层常量、端口、标签、错误码
├── helpers.py                     # 通用辅助函数，资源与时间等数据转换
├── validators.py                  # 沙箱请求参数及业务规则校验
├── diagnostics.py                # 通用诊断模型与辅助方法
├── windows_common.py              # Windows 沙箱公共处理逻辑
│
├── endpoint_auth.py               # 端点访问认证与请求头构造
├── execd_auth.py                  # Execd 访问 Token 派生与验证
├── egress_signing.py              # Egress 调用方认证密钥与签名材料管理
├── jwks.py                        # JWKS 公钥读取与发布
├── signing.py                     # 入口路由签名、有效期编码与解码
│
├── snapshot_models.py             # 快照数据模型、状态与恢复配置
├── snapshot_repository.py         # 快照持久化抽象接口
├── snapshot_restore.py            # 快照恢复与创建参数解析
├── snapshot_runtime.py            # 快照运行时抽象接口
├── snapshot_runtime_factory.py    # 快照运行时工厂与后端分派
├── snapshot_service.py            # 快照生命周期管理、后台同步与恢复
│
├── docker/                        # Docker 容器运行时实现
│   ├── __init__.py                # 导出 DockerSandboxService
│   ├── docker_service.py          # 核心服务，创建、删除、暂停、恢复、续期与过期清理
│   ├── container_ops.py           # 镜像拉取、容器创建、资源限制、环境变量与启动
│   ├── runtime.py                 # Execd 注入、bootstrap.sh 与隔离工具安装
│   ├── networking.py              # 网络模式、端点解析、端口映射与 Egress 边车管理
│   ├── port_allocator.py          # 宿主机端口检测、分配、预留与释放
│   ├── metadata.py                # 文件持久化，沙箱元数据、到期时间与状态变更
│   ├── volumes.py                 # 存储卷校验、宿主机目录挂载、PVC 管理与清理
│   ├── ossfs_mixin.py             # OSSFS 对象存储校验与挂载管理
│   ├── snapshot_runtime.py        # Docker 镜像快照创建与运行时兼容性检查
│   ├── docker_diagnostics.py      # 容器运行状态、日志与事件诊断
│   └── windows_profile.py         # Windows 沙箱运行环境、启动配置与安装脚本适配
│
├── k8s/                           # Kubernetes 容器运行时实现
├── fast_sandbox/                  # Fast Sandbox microVM 运行时实现
└── templates/                     # Fast Sandbox 模板管理
```







## 3.Execd内部架构 & 文件夹目录

![execd-request-pipeline](./assets/execd-request-pipeline.svg)

#### 1. CLIENTS 客户端

```
SDKs ──────────────┐
                   │
osb CLI ───────────┤
                   ├──► execd API (44772)
MCP Server ────────┤
                   │
Lifecycle Server ──┘
```

所有客户端通过统一的 execd API 使用沙箱内部的执行能力。注意，Lifecycle Server 在这里也是 execd 的客户端，例如平台需要对沙箱进行运行时初始化。

#### 2. OBSERVABILITY 可观测性 🔵

请求进入 execd 后，首先经过日志和监控中间件。

```
Observability
├── Request Log        请求日志
├── OpenTelemetry      可观测性数据采集
└── HTTP Metrics       HTTP 请求指标
```

#### 3. RUNTIME-INIT GATE 运行时初始化检查 ⭐

启用 Runtime Init 模式时，execd 会检查沙箱是否已经完成初始化。

```
Runtime-init Gate
    │
    ├── 初始化完成 → 继续处理请求
    └── 尚未初始化 → 503 Service Unavailable
```

这一机制主要用于预热资源池（Pool）等场景。

预热 Pod 可以提前启动，此时 execd 已经运行，但尚未分配给具体用户。收到沙箱创建请求后，平台再注入运行时配置。

```
Runtime Initialization
├── Sandbox ID          沙箱标识
├── Access Token        访问凭据
├── Environment         环境变量
└── Lifecycle Hooks     生命周期钩子
```

**进程已经启动，不代表沙箱已经可以接收业务请求。**

以下接口在初始化完成前仍然可以访问。

| 接口                  | 用途                    |
| --------------------- | ----------------------- |
| `GET /ping`           | 检查 execd 进程是否存活 |
| `GET /ready`          | 检查沙箱是否完成初始化  |
| `POST /internal/init` | 平台内部运行时初始化    |

其中 `/ping` 和 `/ready` 无需访问令牌，`/internal/init` 的认证取决于平台配置。

#### 4. ACCESS TOKEN 访问认证 🔵

初始化检查通过后，execd 根据配置校验请求携带的访问令牌。

```
X-EXECD-ACCESS-TOKEN
        │
        ▼
    Token 校验
        │
        ├── 正确 → 继续处理请求
        └── 缺失或错误 → 401 Unauthorized
```

两个不同的认证凭据：

|          | Server API Key         | Execd Access Token     |
| -------- | ---------------------- | ---------------------- |
| 请求头   | `OPEN-SANDBOX-API-KEY` | `X-EXECD-ACCESS-TOKEN` |
| 认证对象 | 生命周期服务           | 沙箱内部执行服务       |
| 用途     | 创建、查询、管理沙箱   | 执行命令、操作文件等   |
| 所属平面 | 控制面                 | 数据面                 |

#### 5. REVERSE PROXY 反向代理 🔵

execd 内置反向代理能力，可以通过统一的入口访问沙箱内部其他端口上的服务。

```
Client
    │
    ▼
execd :44772
    │
    ├── /proxy/8000 → 127.0.0.1:8000 eg: FastAPI
    ├── /proxy/3000 → 127.0.0.1:3000 eg: React
    └── /proxy/8080 → 127.0.0.1:8080 eg: Jupyter
```

例如沙箱内部同时运行了 FastAPI、Node.js 和其他 Web 服务，可以通过 execd 的代理入口访问这些服务。

**普通业务请求继续进入对应的 API 路由，只有匹配 `/proxy/{port}` 的请求才会触发反向代理。**

#### 6. BUSINESS ENDPOINTS 业务接口 ⭐

通过前面的检查后，请求进入具体的业务处理模块。

| API 路由       | 功能         | 主要能力                       |
| -------------- | ------------ | ------------------------------ |
| `/command`     | 命令执行     | 执行、中断、查询状态、获取日志 |
| `/session`     | 持久化 Shell | 保留工作目录和环境变量         |
| `/code`        | 代码执行     | Jupyter 内核、代码上下文管理   |
| `/pty`         | 交互式终端   | WebSocket 实时交互             |
| `/files`       | 文件管理     | 上传、下载、搜索、权限修改     |
| `/directories` | 目录管理     | 创建、删除、查询目录           |
| `/metrics`     | 资源监控     | CPU、内存、实时指标            |
| `/v1/isolated` | 隔离会话     | 独立命名空间、隔离文件操作     |

这些公开接口由 `specs/execd-api.yaml` 定义。

#### 7. 一次调用

以 Agent 请求执行一条命令为例。

```
Client / AI Agent
    │
    │ POST /command
    ▼
execd :44772
    │
    ├── ① Observability 可观测性
    │      ├── Request Log
    │      └── OTel HTTP Metrics
    │
    ├── ② Runtime-init Gate 初始化检查
    │      ├── 未就绪 → 503
    │      └── 已就绪 → 继续
    │
    ├── ③ Access Token 身份认证
    │      ├── 认证失败 → 401
    │      └── 认证通过 → 继续
    │
    ├── ④ Reverse Proxy 代理判断
    │      ├── /proxy/{port} → 转发到用户应用
    │      └── 普通 API → 继续
    │
    ├── ⑤ Business Endpoints 业务接口
    │      └── /command
    │             ├── 创建进程
    │             ├── 执行命令
    │             ├── 采集 stdout / stderr
    │             └── 获取退出状态
    │
    └── ⑥ SSE 流式返回执行结果
               │
               ▼
          Client / AI Agent
```

#### 8. 核心设计原则

| 设计原则       | 含义                             |
| -------------- | -------------------------------- |
| 统一请求入口   | 所有操作通过 execd API 接入      |
| 可观测性优先   | 成功和失败的请求均纳入日志与监控 |
| 初始化检查优先 | 沙箱尚未就绪时拒绝业务请求       |
| 统一身份认证   | 在进入业务处理前完成 Token 校验  |
| 单端口复用     | 通过反向代理访问多个沙箱内部服务 |

图中最底部给出了整个中间件的执行顺序。

```
Request Log
    ↓
OTel HTTP Metrics
    ↓
Runtime-init Gate
    ↓
Access Token
    ↓
Reverse Proxy
    ↓
Business Handler
```

## 4.Docker 单机网络

![single-host-network](./assets/single-host-network.svg)

#### 1. DOCKER HOST Docker 宿主机

Docker Host 是运行 Docker Engine 和沙箱容器的物理机或虚拟机。

```
Docker Host
├── Client                客户端
├── Lifecycle Server      生命周期服务
├── Docker Engine         容器管理
└── iptables              网络地址转换与端口映射
```

同一台宿主机可以运行多个沙箱，每个沙箱在 Bridge 模式下拥有独立的网络命名空间。

#### 2. ENDPOINT LOOKUP 端点解析 🟠

客户端访问沙箱内部服务前，需要向 Lifecycle Server 查询访问地址。

假设需要访问沙箱内部的 `5900` 端口。

```
Client
    │
    │ get_endpoint(port=5900)
    ▼
Lifecycle Server
    │
    ├── 根据 Sandbox ID 查找容器
    ├── 读取容器的端口映射标签
    └── 获取宿主机代理端口 50428
    │
    ▼
返回 Endpoint
host:50428/proxy/5900
```

这里需要理解三个不同的端口。

| 端口    | 所属位置 | 用途                          |
| ------- | -------- | ----------------------------- |
| `50428` | 宿主机   | Docker 动态分配的代理访问端口 |
| `44772` | 沙箱内部 | execd 默认监听端口            |
| `5900`  | 沙箱内部 | 用户目标服务端口              |

其中 `50428` 是图中的示例端口，实际端口由系统分配。

#### 3. PORT MAPPING 端口映射 🔵

Docker 通过端口映射将宿主机收到的请求转发到沙箱内部的 execd。

```
Docker Host
    │
    │ 127.0.0.1:50428
    ▼
iptables
    │
    │ DNAT
    ▼
Sandbox Container
    │
    └── execd :44772
```

**DNAT（Destination Network Address Translation）**，即目标网络地址转换，将请求的目标 IP 和端口转换为容器对应的 IP 和端口。

例如：

```
宿主机地址                  容器地址
127.0.0.1:50428    ───►    172.17.0.2:44772
```

这一层负责将流量送到正确的沙箱。

#### 4. SANDBOX CONTAINER 沙箱容器 🔵 ⭐

请求进入沙箱后，由 execd 内置的 Reverse Proxy（反向代理）继续转发。

```
Sandbox Container
    │
    ▼
execd :44772
    │
    ├── /proxy/5900 → 127.0.0.1:5900
    ├── /proxy/8000 → 127.0.0.1:8000
    ├── /proxy/3000 → 127.0.0.1:3000
    └── /proxy/8888 → 127.0.0.1:8888
```

execd 根据 URL 中的 `/proxy/{port}` 提取目标端口，然后将请求转发到沙箱内部对应的服务。

| 代理路径      | 目标服务示例   |
| ------------- | -------------- |
| `/proxy/8000` | FastAPI        |
| `/proxy/3000` | Node.js        |
| `/proxy/8888` | Jupyter        |
| `/proxy/6080` | noVNC Web 服务 |

支持 HTTP、SSE 和 WebSocket 等协议。

注意，图中的 `5900` 用于说明端口转发过程。原生 VNC 使用 TCP 协议，通过 execd 的 HTTP 代理访问远程桌面时，需要使用 noVNC 等 WebSocket 网关。

#### 5. ONE HOST PORT PER SANDBOX 单端口复用 ⭐

这是整张图最核心的设计。

假设同一台宿主机运行了三个沙箱，每个沙箱内部都启动了 `8000` 和 `3000` 端口的服务。

```
Docker Host
│
├── 50428 ──► Sandbox A
│              └── execd :44772
│                   ├── /proxy/8000 → FastAPI
│                   └── /proxy/3000 → Node.js
│
├── 50429 ──► Sandbox B
│              └── execd :44772
│                   ├── /proxy/8000 → FastAPI
│                   └── /proxy/3000 → Node.js
│
└── 50430 ──► Sandbox C
               └── execd :44772
                    ├── /proxy/8000 → FastAPI
                    └── /proxy/3000 → Node.js
```

客户端可以通过不同的地址访问对应服务。

| 沙箱      | FastAPI                 | Node.js                 |
| --------- | ----------------------- | ----------------------- |
| Sandbox A | `host:50428/proxy/8000` | `host:50428/proxy/3000` |
| Sandbox B | `host:50429/proxy/8000` | `host:50429/proxy/3000` |
| Sandbox C | `host:50430/proxy/8000` | `host:50430/proxy/3000` |

**宿主机端口用于区分沙箱，URL 中的端口用于区分沙箱内部服务。**

这种设计避免了为每个应用服务单独分配宿主机端口。当前 Docker 实现还会为 `8080` 等特定端口提供独立映射。

#### 6. DOCKER NETWORK MODES 网络模式

| 网络模式                | 工作方式                    | 特点                     |
| ----------------------- | --------------------------- | ------------------------ |
| `bridge`                | 独立网络命名空间 + 端口映射 | 推荐，多沙箱隔离         |
| `host`                  | 直接共享宿主机网络          | 网络开销低，存在端口冲突 |
| `pasta` / `slirp4netns` | 用户态网络                  | 适用于 Rootless Podman   |
| `none`                  | 禁用外部网络                | 离线运行环境             |

不同网络模式下，端点解析结果也有所区别。

```
get_endpoint(port=8000)
    │
    ├── bridge
    │   └── host:50428/proxy/8000
    │
    ├── host
    │   └── host:8000
    │
    └── resolve_internal=True（可直达容器时）
        └── 172.17.0.2:8000
```

#### 7. 一次完整访问流程

以客户端访问沙箱内部的 FastAPI 服务为例。

```
Client / AI Agent
    │
    ├── ① Endpoint Lookup 端点解析 🟠
    │      │
    │      ▼
    │   Lifecycle Server
    │      ├── 查询 Sandbox ID
    │      ├── 读取端口映射标签
    │      └── 返回 host:50428/proxy/8000
    │
    └── ② Traffic 实际业务流量 🔵
           │
           │ GET /proxy/8000/health
           ▼
        Docker Host :50428
           │
           │ iptables DNAT
           ▼
        Sandbox Container
           │
           ▼
        execd :44772
           │
           │ Reverse Proxy
           ▼
        127.0.0.1:8000/health
           │
           ▼
        FastAPI Application
           │
           └── 返回响应 → execd → Client
```

#### 8. 核心设计原则

| 设计原则           | 作用                                        |
| ------------------ | ------------------------------------------- |
| 网络隔离           | 不同沙箱可以使用相同的内部端口              |
| 单端口复用         | 一个宿主机代理端口访问多个沙箱内部服务      |
| 控制面与数据面分离 | Server 负责端点解析，业务流量直接访问 execd |
| 动态端点发现       | 客户端无需提前知道容器 IP 和映射端口        |
| 内置反向代理       | 单机环境无需额外部署 Ingress Gateway        |

**整个单机网络架构可以归纳为两次转发。**

```
第一次转发：Docker 端口映射
宿主机端口 → 指定沙箱的 execd

第二次转发：execd 反向代理
/proxy/{port} → 沙箱内部的目标服务
```
