# Linux 单机 Docker 部署 DeerFlow、OpenSandbox 和 WeKnora

**部署顺序：创建 `deerflow-docker` → 安装宿主机依赖 → 启动 OpenSandbox → 启动 WeKnora → 从官方仓库部署 DeerFlow → 验收聊天、沙箱和知识库。**

| 组件 | 来源与用途 |
| --- | --- |
| OpenSandbox | Server 和 execd 使用 `release-1.2.1`，Python SDK 使用 `1.2.1`；任务镜像为 `python:3.11` |
| WeKnora | 腾讯官方仓库的 `v0.8.3`，用于文档解析、索引和检索 |
| DeerFlow | [官方仓库 `bytedance/deer-flow`](https://github.com/bytedance/deer-flow) |
| Nginx、前端、Gateway、Redis | 使用上述提交的生产 Compose |
| PostgreSQL 16 | 通过 DeerFlow 官方仓库的 Compose 覆盖文件加入；不发布数据库端口 |

## 0. 创建部署目录并安装依赖

### 0.1 新建部署目录

系统初始化完成后，以有 `sudo` 权限的普通用户登录服务器。**先建工作目录**，后续三个组件各用自己的目录和 `.env`：

~~~bash
# 在当前 Linux 用户的家目录下新建部署目录，后面的三个组件都放在这里。
cd "$HOME"
mkdir deerflow-docker
cd deerflow-docker
~~~

部署完成后目录如下：

~~~text
~/deerflow-docker/
├── opensandbox/  # 独立 Compose、sandbox.toml、.env
├── WeKnora/      # WeKnora 官方仓库、网络覆盖文件、.env
├── deer-flow/    # DeerFlow 官方仓库、配置和生产 Compose 覆盖文件
├── login.json    # WeKnora 和 DeerFlow 的初始登录信息
├── README.md     # 容器管理、镜像构建和日志查看说明
└── data/
    └── .deerflow/ # 默认的 DeerFlow 运行数据目录
~~~

### 0.2 安装系统工具、Docker Engine 和 Compose

下列命令在 Ubuntu 24.04 上添加 Docker 官方 APT 源。

~~~bash
# 更新 Ubuntu 的软件包索引，再装本指南用到的下载、Git、构建和检测工具。
sudo apt update
sudo apt install -y ca-certificates curl git make openssl iproute2 python3

# 准备 APT 密钥目录，下载 Docker 官方签名公钥，并让 APT 能读取它。
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 添加 Docker 官方软件源；系统代号和 CPU 架构从当前 Ubuntu 主机读取。
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && printf '%s' "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# 让 APT 读入刚添加的源，再安装 Docker Engine、Buildx 和 Compose。
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
# 现在启动 Docker，并设为开机自动启动。
sudo systemctl enable --now docker
# 允许当前用户直接执行 docker；执行后退出并重新登录才会生效。
sudo usermod -aG docker "$USER"
~~~

退出并重新登录，让组成员资格生效。只把受信任的部署用户加入 `docker` 组；它拥有相当于 root 的权限。这里使用本机**非 rootless** Docker，因为 OpenSandbox Server 要访问默认的 `/var/run/docker.sock`。

~~~bash
# 重新登录后，先回到部署目录，检查 Docker 服务端及两个插件的版本。
cd "$HOME/deerflow-docker"
docker version
docker compose version
docker buildx version
# 运行一次测试容器，确认当前用户能连接 Docker、拉取镜像并启动容器。
docker run --rm hello-world
~~~

#### 可选：在 VS Code 中查看 Docker 容器

使用 VS Code Remote - SSH 连接这台 Linux 主机后，在扩展面板搜索并安装 Microsoft 的 [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) 扩展包。

如果VS Code 的 **Containers** 面板报 `permission denied`，快捷键`Ctrl + Shift + P`

1. **`Remote-SSH: Kill Current VS Code Server`**：结束当前远程 VS Code Server。
2. **`Developer: Reload Window`**：重新加载窗口并连回主机，让新进程取得当前用户的组权限。

### 0.3 安装 uv

uv 用于独立沙箱验收，以及准备 DeerFlow 的 Python 依赖和扩展。

~~~bash
# 在独立的 Bash 子进程中下载并运行 uv 官方安装器。
(
  set -eu
  # 把安装脚本放到临时文件，子进程退出时自动清理。
  installer="$(mktemp)"
  trap 'rm -f -- "$installer"' EXIT
  curl -fsSL https://astral.sh/uv/install.sh -o "$installer"
  sh "$installer"
)
# 让当前终端找到新装的 uv，并显示版本。
export PATH="$HOME/.local/bin:$PATH"
uv --version
~~~

## 1. 独立部署 OpenSandbox

### 1.1 创建目录、管理密钥和配置文件

~~~bash
# 在部署根目录下准备 OpenSandbox 的独立目录。
cd "$HOME/deerflow-docker"
mkdir -p opensandbox
cd opensandbox

# 查默认 Docker 网桥的网关 IP，稍后填到 sandbox.toml 的 host。
docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}'
# 检查 8080 是否已被监听；新机上没有输出就可以继续。
ss -H -ltn '( sport = :8080 )'

# 只在第一次生成 OpenSandbox 管理密钥，已有 .env 不覆盖。
(
  set -eu
  if [ ! -e .env ]; then
    key="$(openssl rand -hex 32)"
    printf 'OPEN_SANDBOX_API_KEY=%s\n' "$key" > .env
  fi
)
~~~

记下 Docker 默认网桥 IP，例如 `172.17.0.1`。管理密钥只用在 OpenSandbox Server 与 DeerFlow Gateway 之间。

在当前目录创建 `sandbox.toml`，将 `host` 换成刚查到的网桥 IP：

~~~toml
[server]
host = "172.17.0.1"
port = 8080

[runtime]
type = "docker"
execd_image = "opensandbox/execd:release-1.2.1"

[docker]
network_mode = "bridge"
host_ip = "127.0.0.1"
publish_host = "127.0.0.1"

[ingress]
mode = "direct"

[proxy]
resolve_internal = true

[store]
type = "sqlite"
path = "/var/lib/opensandbox/opensandbox.db"
~~~

创建 `compose.yaml`：

~~~yaml
services:
  opensandbox:
    image: opensandbox/server:release-1.2.1
    network_mode: host
    environment:
      OPENSANDBOX_SERVER_API_KEY: ${OPEN_SANDBOX_API_KEY:?set OPEN_SANDBOX_API_KEY}
    volumes:
      - ./sandbox.toml:/etc/opensandbox/config.toml:ro
      - sandbox-data:/var/lib/opensandbox
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped

volumes:
  sandbox-data:
~~~

Server 使用宿主网络但只绑定 Docker 网桥，任务容器由 Docker 管理，动态端口绑定宿主机回环地址。只给 OpenSandbox Server 挂载 Docker socket。

### 1.2 启动并验证

~~~bash
# 把 osb 定义为快捷命令；无论当前在哪个目录，都使用这套 OpenSandbox 配置。
osb() (
  # 忽略终端里可能已有的同名变量，只使用 OpenSandbox 自己的 .env。
  unset OPEN_SANDBOX_API_KEY
  cd "$HOME/deerflow-docker/opensandbox" || exit
  docker compose -p opensandbox-docker --env-file .env -f compose.yaml "$@"
)

# 先检查 Compose 配置，再后台启动并查询健康接口；任一步失败就停止。
# 启动时若连接暂时被拒绝，curl 会重试；成功应返回 healthy。
osb config --quiet &&
osb up -d &&
bridge_ip="$(docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}')" &&
curl -fsS --retry 10 --retry-connrefused --connect-timeout 3 "http://$bridge_ip:8080/health"
~~~

中间出现`curl: (7) Failed to connect to 172.17.0.1 port 8080 after 0 ms: Connection refused`  不重要，只要返回 **`{"status":"healthy"}`**证明部署成功。

## 2. 独立部署 WeKnora

### 2.1 从官方仓库准备 WeKnora

~~~bash
# 把 WeKnora v0.8.3 下载到部署根目录。
cd "$HOME/deerflow-docker"
git clone --branch v0.8.3 --depth 1 https://github.com/Tencent/WeKnora.git WeKnora
cd WeKnora
# 首次从示例复制 .env；不覆盖已有文件。
test -f .env || cp .env.example .env
# 共享网络不存在时才创建，后续 DeerFlow Gateway 通过它访问 WeKnora。
docker network inspect deerflow-weknora-link >/dev/null 2>&1 ||
  docker network create deerflow-weknora-link
~~~

编辑当前目录的 `.env`，将下面的值**更新**对应的现有条目。后三个值各用一次 `openssl rand -hex 32` 生成。

~~~dotenv
WEKNORA_VERSION=v0.8.3
FRONTEND_PORT=127.0.0.1:18980
APP_PORT=127.0.0.1:18981
DB_PASSWORD=<新数据库密码>
REDIS_PASSWORD=<新Redis密码>
JWT_SECRET=<新JWT签名密钥>
~~~

保留官方 `docker-compose.yml` 不变，在同一目录创建 `compose.deerflow.yaml`。它仅让 WeKnora API 与 DeerFlow Gateway 共享一张专用网络：

~~~yaml
services:
  app:
    networks:
      WeKnora-network: {}
      deerflow-weknora-link:
        aliases: [weknora-api]
networks:
  deerflow-weknora-link:
    external: true
~~~

~~~bash
# 把 wk 定义为快捷命令，始终同时加载 WeKnora 官方 Compose 和共享网络配置。
wk() (
  cd "$HOME/deerflow-docker/WeKnora" || exit
  docker compose --env-file .env -f docker-compose.yml -f compose.deerflow.yaml "$@"
)

# 先校验配置，再后台启动，最多等待 180 秒；最后检查宿主机上的 API 健康接口。
wk config --quiet &&
wk up -d --wait --wait-timeout 180 &&
curl -fsS http://127.0.0.1:18981/health
~~~

### 2.2 访问网页、创建知识库和 Key

如果从另一台电脑访问，在**客户端**另开终端执行 SSH 转发，将 `用户名@服务器地址` 换成实际登录目标。保持该连接运行

~~~bash
# 在访问网页的客户端执行，而不是在服务器执行；把末行换成真实 SSH 登录地址。
# 转发 WeKnora 的 18980 和 DeerFlow 的 2026；查看网页时保持这个终端连接。
ssh -NT -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:18980:127.0.0.1:18980 \
  -L 127.0.0.1:2026:127.0.0.1:2026 \
  用户名@服务器地址
~~~

在客户端浏览器打开 [WeKnora](http://127.0.0.1:18980/)，完成首次账户设置。

推荐本次部署将 WeKnora 和 DeerFlow 的登录地址、邮箱和初始密码保存在部署根目录的 `login.json` 中。

用 WeKnora 空间 Owner 登录「API 集成 → API Keys」，为 DeerFlow 准备专用的**能力授权** Key。

| 用途 | DeerFlow `.env` 中的变量 | 在 WeKnora 中授权 |
| --- | --- | --- |
| 共享库目录和聊天检索 | `WEKNORA_USER_KEY` | 检索知识空间（用户使用） |
| 管理员从知识中心导入或处理文档 | `WEKNORA_ADMIN_KEY` | 管理知识空间（管理员可用） |

![image-20261204171323424](./assets/image-20261204171323424.png)

进入WeKnora 设置，打开空间管理，找到空间 ID

![image-20261204191419246](./assets/image-20261204191419246.png)

## 3. 从官方仓库部署 DeerFlow

### 3.1 拉取源码、初始化配置和密钥

~~~bash
# 从官方 bytedance/deer-flow 仓库克隆代码到 deer-flow 目录。
cd "$HOME/deerflow-docker" &&
git clone https://github.com/bytedance/deer-flow.git &&
cd deer-flow
# 本文采用的官方提交 830027f1d03d0bd3c107395f21b0f25a3a7253ed
~~~

#### 第一步：复制附录里的三份配置

把第 8 节附录里的三个代码块分别复制到 `deer-flow/` 仓库根目录。附录 JSON 中的 `"_comments"` 只是说明，复制后可以删掉这个字段。

#### 第二步：在 `config.yaml` 中填写模型配置

附录的 `models` 是模板，不能直接用于启动。打开复制好的 `config.yaml`，修改 `models` 下的示例条目：

- `name`：`ecnu-plus` 只是示例标识，可换成你选的 DeerFlow 内部名称；配置多个模型时，名称不能重复。
- `display_name`：把 `your-display-name` 换成网页上要显示的名称。
- `model`：把 `your-model` 换成服务商提供的实际模型 ID，不要填网页显示名。
- `base_url`：把 `your-model-base-url` 换成服务商给出的 OpenAI 兼容 API 基础地址，不要附加 `/chat/completions`。
- `use` 和 `api_key`：使用 OpenAI 兼容接口时，保留 `langchain_openai:ChatOpenAI` 和 `$OPENAI_API_KEY`；真实 Key 只填到第二步的 `.env`。
- `supports_thinking`：填写不带引号的 `true` 或 `false`，不要保留 `true or false`。先测试普通聊天时，可填 `false` 并删掉 `when_thinking_enabled`、`when_thinking_disabled` 两段。如果模型支持切换、且你要在界面启用思考，再填 `true` 并按服务商的接口格式配置这两段；附录的 `extra_body.thinking.type` 并不通用。

#### 第三步：在 `.env` 中换成本机的路径和 Key

~~~bash
# 建默认数据目录，并显示它的绝对路径。
mkdir -p "$HOME/deerflow-docker/data/.deerflow"
realpath "$HOME/deerflow-docker/data/.deerflow"
~~~

在复制好的 `.env` 中修改已有行：

- `DEER_FLOW_HOME`：填上面打印的绝对路径。也可以使用自己建好的其他绝对路径；已有部署换目录前要先备份并迁移数据。
- `OPEN_SANDBOX_API_KEY`：复制第 1 节 OpenSandbox 的 `.env` 中的同名值，不要重新生成。
- `OPENAI_API_KEY`：填第四步要接入的模型服务商发给你的 API Key，和那一步填的 `model`、`base_url` 配套。
- `WEKNORA_USER_KEY`：填第 2.2 节创建的「检索知识空间」Key。
- `WEKNORA_ADMIN_KEY`：填第 2.2 节创建的「管理知识空间」Key。
- `DEER_FLOW_POSTGRES_PASSWORD`：执行一次 `openssl rand -hex 32`，把输出填入 

`BIND_HOST=127.0.0.1`、`PORT=2026` 和 `UV_EXTRAS=opensandbox` 保持不变。

在官方工作区的后端项目中声明并锁定沙箱 SDK：

~~~bash
# 把 OpenSandbox SDK 1.2.1 锁定到后端的可选依赖中，供构建 Gateway 镜像使用
uv add --project backend --no-sync --optional opensandbox 'opensandbox==1.2.1'
~~~

这一步更新本次部署副本的 `backend/pyproject.toml` 和 `backend/uv.lock`。构建时 `UV_EXTRAS=opensandbox` 安装 SDK，官方 PostgreSQL 覆盖文件自动追加 `postgres`

### 3.2 配置网络并启动基础服务

#### 3.2.1 接入 WeKnora 网络

保留官方 `docker/docker-compose.yaml` 和 `docker/docker-compose.postgres.yaml` 不变。另建 `docker/docker-compose.weknora.yaml`，接入 WeKnora 网络，并让 Compose 从 `.env` 读取 PostgreSQL 初始化密码：

~~~yaml
services:
  gateway:
    environment:
      DEER_FLOW_POSTGRES_BOOTSTRAP_PASSWORD: ""
    networks:
      deer-flow: {}
      deerflow-weknora-link: {}
  provisioner:
    environment:
      DEER_FLOW_POSTGRES_BOOTSTRAP_PASSWORD: ""
networks:
  deerflow-weknora-link:
    external: true
secrets:
  postgres_bootstrap_password: !override
    environment: DEER_FLOW_POSTGRES_BOOTSTRAP_PASSWORD
~~~

`!override` 让 PostgreSQL 从 `.env` 对应的 Compose secret 读取初始化密码。Gateway 和 Provisioner 也会加载同一份 `.env`，所以上面用空值覆盖了这两个容器中的管理员密码变量。

#### 3.2.2 启动生产 Compose

> **首次部署先禁用所有插件。** 在 DeerFlow 的 `config.yaml` 中，把顶层 `plugins:` 下每个条目与 `name` 同级的 `enabled` 都设置为 `false`，包括 `required: true` 的条目。不要改插件内部的 `config.enabled`，也不必删除插件配置。YAML 缩进使用空格。

在服务器 Bash 中定义以下命令，新开终端时需要重新定义。启动、升级和查看日志时都用同一组文件，避免调用未加载覆盖文件的默认命令。先确认 `ss -H -ltn '( sport = :2026 )'` 无输出：

~~~bash
# 把 deerflow_prod 定义为生产部署的快捷命令
deerflow_prod() (
  cd "$HOME/deerflow-docker/deer-flow" || exit
  # 数据目录和初始化密码以仓库 .env 为准，不继承终端里的同名变量。
  unset DEER_FLOW_HOME DEER_FLOW_POSTGRES_BOOTSTRAP_PASSWORD
  # 明确指定两份配置文件在宿主机上的位置。
  export DEER_FLOW_CONFIG_PATH="$PWD/config.yaml"
  export DEER_FLOW_EXTENSIONS_CONFIG_PATH="$PWD/extensions_config.json"
  # 固定 Compose 项目名和文件顺序：官方基础配置、官方 PostgreSQL、WeKnora 共享网络。
  docker compose --env-file .env -p deerflow-docker \
    -f docker/docker-compose.yaml \
    -f docker/docker-compose.postgres.yaml \
    -f docker/docker-compose.weknora.yaml "$@"
)

# 新部署只生成一次初始化管理员密码；已有值不覆盖。
(
  set -e
  cd "$HOME/deerflow-docker/deer-flow"
  test -f .env
  if ! grep -q '^DEER_FLOW_POSTGRES_BOOTSTRAP_PASSWORD=' .env; then
    bootstrap_password="$(openssl rand -hex 32)"
    printf '\nDEER_FLOW_POSTGRES_BOOTSTRAP_PASSWORD=%s\n' "$bootstrap_password" >> .env
  fi
) &&
# 先校验配置，再构建镜像并后台启动指定服务；最多等待 180 秒。
deerflow_prod config --quiet &&
deerflow_prod up -d --build --wait --wait-timeout 180 postgres redis gateway frontend nginx
~~~

启动后运行 `deerflow_prod ps gateway`，确认 Gateway 显示 `healthy`。**基础服务正常后，再按第 3.3 节下载并安装 Knowledge Suite；其他扩展在 3.4 节安装。** 

### 3.3 安装 Knowledge Suite：知识中心与 WeKnora 检索

#### 3.3.1 获取并安装扩展

先按第 3.2.2 节启动基础服务，并在同一个 Bash 终端定义好 `deerflow_prod`。如果是从旧插件切换，先停用已启用的 `knowledge-center`、`knowledge-platform`、`knowledge-management` 和 `weknora`。

**首次安装：**把插件下载到 DeerFlow 的 `examples/` 目录，跟随公开仓库的 `main`，再用 DeerFlow 官方扩展管理器安装。

~~~bash
# 指定 DeerFlow 和插件目录，再下载公开仓库的 main。
export DEERFLOW_DIR="$HOME/deerflow-docker/deer-flow"
export KNOWLEDGE_SUITE_DIR="$DEERFLOW_DIR/examples/deerflow-extension-knowledge-suite"
git clone --branch main https://github.com/rangeegnar/deerflow-extension-knowledge-suite.git "$KNOWLEDGE_SUITE_DIR"

# 下载成功后，在 DeerFlow 的后端目录安装插件。
(
  cd "$DEERFLOW_DIR/backend" || exit
  DEER_FLOW_CONFIG_PATH="$DEERFLOW_DIR/config.yaml" \
    uv run --frozen --no-group extensions deerflow extensions install \
      "$KNOWLEDGE_SUITE_DIR" --yes --required
)
~~~

**已有部署：**将 `KNOWLEDGE_SUITE_DIR` 指向实际的插件源码目录。该目录检出公开仓库 `main` 且工作区干净时，先执行 `git -C "$KNOWLEDGE_SUITE_DIR" pull --ff-only`，再到 DeerFlow 仓库根目录运行 `make extension-upgrade SOURCE="$KNOWLEDGE_SUITE_DIR"`。已有连接和授权可以沿用。

在 DeerFlow 的部署 `.env` 中核对以下五项；如已设置 `DEER_FLOW_COMPOSE_ENV_FILE`，则核对它指定的文件。 `WEKNORA_TENANT_ID` 是空间的数字 ID；`WEKNORA_ADMIN_KEY` 只用于已显式授权的管理操作。

~~~dotenv
WEKNORA_BASE_URL=http://weknora-api:8080
KNOWLEDGE_PLATFORM_DATABASE_URL=${DATABASE_URL}
WEKNORA_TENANT_ID=<实际空间数字 ID>
WEKNORA_USER_KEY=<第 2.2 节的检索 Key>
WEKNORA_ADMIN_KEY=<第 2.2 节的管理 Key>
~~~

#### 3.3.2 初始化数据库并开启连接管理权限

插件已在第 3.3.1 节安装。首次部署先初始化数据库，再开启已有 WeKnora 连接的管理权限。这样配合第 3.3.3 节的插件开关，DeerFlow 管理员才能管理知识库。

| 场景 | 操作 |
| --- | --- |
| 首次部署，或还缺建表、连接登记或数据库授权 | 先执行下方的 `--init-db-only`，再开启连接管理权限 |
| 现有连接能读，但管理员不能管理 | 跳过初始化，直接执行下方「开启已有连接的管理权限」 |
| 现有连接和所需权限均已就绪 | 跳到第 3.3.3 节，沿用现有策略 |
| WeKnora 地址或空间发生变化 | 使用 `--init-db-only --replace-connection`；完成后核对连接管理权限 |

**如果要切换 WeKnora 地址或空间，先停止使用这份连接策略的所有 Gateway，包括其他机器上的副本。** 然后更新部署环境中的地址、空间 ID 和两把 Key。刷新成功后，再让 Gateway 以新环境启动，避免旧 Key 被发到新地址。若地址和空间都没变、只是换 Key，只更新环境并重建 Gateway 容器，不需要刷新数据库或重建镜像。

在已定义 `deerflow_prod`、`DEERFLOW_DIR`、`KNOWLEDGE_SUITE_DIR` 的 Bash 终端执行。**PostgreSQL 容器必须运行，Gateway 不必运行。** 本示例针对指南中的 Compose 数据库。

~~~bash
(
  set +x
  set -euo pipefail
  cd "$KNOWLEDGE_SUITE_DIR"

  # 两把 WeKnora Key 由 Gateway 使用，不传给安装器。
  unset WEKNORA_USER_KEY WEKNORA_ADMIN_KEY

  # 从 Compose 读取 Gateway 的数据库连接串，只存入变量，不打印配置或密码。
  suite_dsn="$(
    deerflow_prod config --format json | python3 -c '
import json
import sys

gateway = json.load(sys.stdin)["services"]["gateway"]
dsn = gateway.get("environment", {}).get("KNOWLEDGE_PLATFORM_DATABASE_URL")
if not dsn:
    sys.exit("未设置 KNOWLEDGE_PLATFORM_DATABASE_URL，请检查部署环境文件。")
print(dsn)
'
  )"

  # 只初始化数据库和授权，不重复安装插件。更换连接时另加 --replace-connection。
  DEER_FLOW_PROJECT_ROOT="$DEERFLOW_DIR" \
  DEER_FLOW_CONFIG_PATH="$DEERFLOW_DIR/config.yaml" \
  KNOWLEDGE_PLATFORM_DATABASE_URL="$suite_dsn" \
  PGDATABASE=deerflow \
  PGUSER=postgres \
    bash ./install.sh --init-db-only \
      --postgres-container deerflow-docker-postgres-1 --runtime-role deerflow
)
~~~

- **普通登记**：只在 `revision=0` 的空策略中登记一条只读连接。`UPDATE 1` 表示登记成功；`UPDATE 0` 表示本次未写入，不会覆盖现有连接。
- **替换连接**：只更新 `knowledge_platform.state` 中的那一条 WeKnora 连接。看到 `WeKnora connection updated.` 表示已更新，`WeKnora connection unchanged.` 表示无变化。
- **数据库权限**：`--runtime-role deerflow` 必须是已存在、且与 DSN 里的用户名一致的 Gateway 应用账号。上面命令已授予 `knowledge_platform` 的 `USAGE` 和 `state` 表的 `SELECT`、`UPDATE`。

**开启已有连接的管理权限**

先确认 DeerFlow 的 `.env` 已填入同一 WeKnora 空间的两把 Key，且 `WEKNORA_ADMIN_KEY` 具备所需的管理权限。下面的命令只给本指南登记的单条 `weknora` 连接管理权限，不重装插件、不重新初始化数据库，也不更改地址、空间或 Key。

~~~bash
# 只修改已有连接的管理开关；已开启时不重复写入。
deerflow_prod exec -T --user postgres postgres \
  psql -X -U postgres -d deerflow -v ON_ERROR_STOP=1 <<'SQL'
UPDATE knowledge_platform.state
SET document = jsonb_set(document, '{connections,0,management_enabled}', 'true'::jsonb, false),
    revision = revision + 1
WHERE singleton
  AND document->>'authorization_mode' = 'tenant_roles'
  AND CASE WHEN jsonb_typeof(document->'connections') = 'array'
           THEN jsonb_array_length(document->'connections') = 1 ELSE false END
  AND document->'connections'->0 @> '{
    "id": "weknora",
    "provider": "weknora",
    "tenant_wide_access": true,
    "management_enabled": false,
    "read_api_key_env": "WEKNORA_USER_KEY",
    "api_key_env": "WEKNORA_ADMIN_KEY"
  }'::jsonb;

-- 只显示连接 ID 和管理开关，不显示密钥。
SELECT document->'connections'->0->>'id' AS connection,
       document->'connections'->0->>'management_enabled' AS management_enabled
FROM knowledge_platform.state
WHERE singleton;
SQL
~~~

确认查询结果为 `weknora | true`，再继续第 3.3.3 节。若 `UPDATE 0` 但查询已显示 `weknora | true`，不必再改；若仍显示 `false`，核对是否只有一条 `weknora` 连接及两把 Key 对应的变量名；若未登记连接，先核对 `WEKNORA_TENANT_ID` 是否为第 2.2 节的真实空间 ID，再完成登记。若只做浏览和检索，跳过开启命令，并将第 3.3.3 节里的插件 `management_enabled` 设为 `false`。

#### 3.3.3 合并配置并只重建 Gateway

安装器会生成或启用 `knowledge-suite` 条目。核对附录已经存在的 `knowledge_base`、`tools` 和 `plugins`，修改对应条目即可。

~~~yaml
knowledge_base:
  enabled: true
  scope_selection_enabled: true
tools:
  - name: knowledge_search
    group: knowledge
    use: deerflow.knowledge.tools:knowledge_search_tool
    provider: weknora
plugins:
  - name: knowledge-suite
    package: deerflow-extension-knowledge-suite
    use: deerflow_extension_knowledge_suite:install
    enabled: true
    required: true
    config:
      management_enabled: true
      retrieval:
        use_platform_catalog: true
        # 可选：取消注释开启重排；省略或设为 false 表示关闭。
        # rerank: true
~~~

重排跟随 PostgreSQL 中已登记的连接和空间。开启后由 WeKnora 选择重排模型；没有可用模型时，照常返回普通检索结果。

等正在执行的任务结束后，从第 3.2.2 节定义的同一个 Compose 项目构建并重建 Gateway：

~~~bash
# 校验当前 Compose 配置，构建含新插件的 Gateway 镜像，再重建这一个容器。
deerflow_prod config --quiet &&
deerflow_prod build gateway &&
deerflow_prod up -d --no-deps --no-build --force-recreate --wait --wait-timeout 180 gateway &&
curl -fsS http://127.0.0.1:2026/health/ready
~~~

#### 3.3.4 可选：知识中心单文件上传到 50 MiB

插件和 WeKnora 都允许 50 MiB 时，还要让入口 Nginx 放行。官方 Nginx 配置中，知识中心上传走通用 `/api/` 路由，默认请求体上限为 1 MiB。需要上传大文件时，按[插件 README 的上传配置](https://github.com/rangeegnar/deerflow-extension-knowledge-suite/blob/main/README.md#文档上传上限docker-部署)，在 DeerFlow 的 `docker/nginx/nginx.conf` 只放宽知识中心的上传路由。聊天附件沿用原有配置。

~~~bash
# 让 Nginx 重新读取宿主机上的配置；这一步不重建 Gateway。
deerflow_prod config --quiet &&
deerflow_prod up -d --no-deps --no-build --force-recreate nginx &&
deerflow_prod exec -T nginx nginx -t
~~~

### 3.4 其他扩展

下列是官方 DeerFlow checkout 自带的**可选**扩展，和第 3.3 节的 Knowledge Suite 可以独立安装。按实际需要选用，安装后核对 `config.yaml` 中对应条目的 `enabled: true`。在服务器上进入 DeerFlow 仓库根目录，然后按需执行对应的安装命令：

~~~bash
# 进入 DeerFlow 仓库并指定实际使用的配置文件。
cd "$HOME/deerflow-docker/deer-flow"
export DEER_FLOW_CONFIG_PATH="$PWD/config.yaml"

# 全局会话搜索。
make extension-install SOURCE="$PWD/examples/deerflow-extension-workspace-search"

# Office 文件预览。
make extension-install SOURCE="$PWD/examples/deerflow-extension-office-preview"

# Agent 团队。
make extension-install SOURCE="$PWD/examples/deerflow-extension-agent-teams"
~~~

**构建并重建 Gateway**

```bash
# 将刚安装的扩展打进 Gateway 镜像，再重建这一个容器。
deerflow_prod build gateway &&
deerflow_prod up -d --no-deps --no-build --force-recreate --wait --wait-timeout 180 gateway &&
curl -fsS http://127.0.0.1:2026/health/ready
```

### 3.5 验收数据库、聊天和沙箱

~~~bash
# 查看生产服务是否运行；有健康检查的服务应显示 healthy。
deerflow_prod ps
# 用 DeerFlow 的数据库应用账户实际执行一条 SQL，预期输出 deerflow。
deerflow_prod exec -T postgres sh -ec \
  'PGPASSWORD="$DEER_FLOW_POSTGRES_PASSWORD" psql -X -h 127.0.0.1 -U deerflow -d deerflow -Atqc "SELECT current_database();"'
# 确认 Redis 能接受命令，预期输出 PONG。
deerflow_prod exec -T redis redis-cli ping
# 从宿主机通过 Nginx 检查 Gateway 是否已就绪。
curl -fsS http://127.0.0.1:2026/health/ready
# 在 Gateway 容器内检查共享网络能否访问 WeKnora，预期输出 200。
deerflow_prod exec -T gateway python -c \
  'from urllib.request import urlopen; print(urlopen("http://weknora-api:8080/health", timeout=5).status)'
~~~

预期 PostgreSQL 返回 `deerflow`、Redis 返回 `PONG`、Gateway 就绪、WeKnora 返回 HTTP 200。

在浏览器打开 [DeerFlow](http://127.0.0.1:2026/)（远程访问用第 2.2 节的 SSH 转发），完成首次设置并登录管理员：

1. 发一句普通消息，确认配置的模型能回复。
2. 新建对话，发「在沙箱实际执行 `python --version`，把输出写入 `/mnt/user-data/outputs/check.txt` 并提供下载」。
3. 下载并打开 `check.txt`，核对实际写入的 Python 版本。

部署完成后，启动、关闭和重启容器、重建镜像以及查看和导出日志的命令，见部署根目录的 `README.md`。新开终端时，先按其中第 1 节定义快捷命令。

## 4.附录

## 1.`config.yaml`

```yaml
# 更新后推荐重启容器！

# 1. Config Version: 配置文件的版本号
config_version: 68

# 2. Prompt Overlay: 扩展现有系统提示词
# lead_prompt_overlay:  #  lead agent
#   prepend: "Use our organization's terminology in reports."
#   append: "Conclude with decisions and unresolved questions."
# subagents:
#   agents:
#     # subagents agent name: general-purpose
#     general-purpose:
#       prompt_overlay:
#         prepend: "..."
#         append: "Include evidence for research claims."
#     # subagents agent name: bash
#     bash:
#       prompt_overlay:
#         prepend: "Prefer reproducible, non-interactive commands."
# memory:
#   backend_config:
#     prompt_prepend: "Prefer concise summaries of lasting preferences."
#     prompt_append: "Preserve explicit corrections without redundant wording."

# 3. Logging: 配置日志级别、格式和请求追踪 ID
log_level: info # 记录常规运行信息、警告和错误，不输出 debug 级别的细节。
logging:
  enhance:
    enabled: false # 日志增强
    format: text

# 4. Agent Extensions: 在 DeerFlow 的核心中间件基础上添加自定义中间件，优先级高于extensions_config.json
# extensions:
#   middlewares:
#     - my_company.deerflow_middlewares:DomainGuardMiddleware
#     - class: my_company.deerflow_middlewares:LatencyStampingMiddleware
#       apply_to: lead  # both (default), lead, or subagent
#       kwargs:
#         header: X-DeerFlow-Latency

# 5. Tracing / Observability (Monocle): 可视化任务执行过程
# 在环境变量中 .env中配置Langsmith

# 6. Token Usage: 收集并展示 Token 用量
token_usage:
  enabled: true

# 7. Token Budget: 限制每次运行的 Token 用量
token_budget:
  enabled: false
  max_tokens: 200000 # 一次总预算
  max_input_tokens: null # 输入单侧不限制，受总预算限制
  max_output_tokens: null # 输出单侧不限制，受总预算限制
  warn_threshold: 0.8 # 达到 max_tokens * 0.8，提醒agent
  hard_stop_threshold: 1.0 # 达到 max_tokens * 1，强制停止

# 8. Recursion Limits: 限制一次运行的 LangGraph 超步数
recursion_limit: 100
max_recursion_limit: 1000

# 9. Models: 模型相关配置
models:
  - name: ecnu-plus
    display_name: 华东师范大学 / ecnu-plus
    use: langchain_openai:ChatOpenAI
    model: ecnu-plus
    api_key: $OPENAI_API_KEY
    base_url: https://chat.ecnu.edu.cn/open/api/v1
    supports_thinking: true
    when_thinking_enabled:
      extra_body:
        thinking:
          type: enabled
    when_thinking_disabled:
      extra_body:
        thinking:
          type: disabled
# 10. Knowledge Capability: 知识库
knowledge_base:
  enabled: true
  scope_selection_enabled: true # 支持显示 & 调整知识库范围

# 11. Tool Groups: 给工具分组
tool_groups:
  - name: web
  - name: file:read
  - name: file:write
  - name: bash
  - name: browser
  - name: knowledge

# 12. Tools: 定义工具
tools:
  - name: web_search
    group: web
    use: deerflow.community.ddg_search.tools:web_search_tool
    max_results: 5
  - name: web_fetch
    use: deerflow.community.jina_ai.tools:web_fetch_tool
    group: web
    timeout: 10
  - name: image_search
    group: web
    use: deerflow.community.image_search.tools:image_search_tool
    max_results: 5
  - name: ls
    group: file:read
    use: deerflow.sandbox.tools:ls_tool
  - name: read_file
    group: file:read
    use: deerflow.sandbox.tools:read_file_tool
  - name: glob
    group: file:read
    use: deerflow.sandbox.tools:glob_tool
    max_results: 200
  - name: grep
    group: file:read
    use: deerflow.sandbox.tools:grep_tool
    max_results: 100
  - name: write_file
    use: deerflow.sandbox.tools:write_file_tool
    group: file:write
  - name: str_replace
    use: deerflow.sandbox.tools:str_replace_tool
    group: file:write
  - name: bash
    use: deerflow.sandbox.tools:bash_tool
    group: bash
  # 知识库使用 WeKnora；通过插件提供检索。
  - name: knowledge_search
    group: knowledge
    use: deerflow.knowledge.tools:knowledge_search_tool
    provider: weknora

  # 没有接入的工具
  # read_conversation：读取本次 API 请求明确引用的旧会话。
  # list_knowledge_bases：列出 RAGFlow 的可用知识库。
  # jsonify_dataset_rows：读取预先配置的 Jsonify 数据集，返回 JSON 行。
  # web_capture：用 Browserless 打开一个 URL 并截图，保存为会话产物。
  # browser_navigate：打开网页，开始一个可交互的浏览器会话。
  # browser_snapshot：获取当前页面的可交互元素和编号。
  # browser_click：点击指定元素。
  # browser_type：在指定输入框填文字，可选是否提交。
  # browser_get_text：读取当前页面的可见文字。
  # browser_back：在浏览器会话中返回上一页。
  # browser_screenshot：截取当前交互状态，例如填表或切换选项后的页面。
  # browser_close：关闭当前浏览器会话。

# 13. Tool Search: 按需搜索和加载 MCP 工具，减少上下文占用。不开时，已配置且有权限使用的 MCP 工具会直接把参数说明交给模型。打开后，模型先看到可用工具的目录，需要时再调用 tool_search 获取具体工具的参数定义。
tool_search:
  enabled: true

# 14. Tool Output Budget Protection: 限制工具输出占用的上下文
tool_output:
  enabled: true
  externalize_min_chars: 12000 # 超过 12,000 字符时尝试把完整结果另存为文件
  preview_head_chars: 2000 #
  preview_tail_chars: 1000 #
  fallback_max_chars: 30000 # 无法保存完整结果时，普通回退路径里超过 30,000 字符的输出才触发截断
  fallback_head_chars: 8000 # 截断时保留首部的字符额度，中间省略。
  fallback_tail_chars: 3000 # 截断时保留尾部的字符额度，中间省略。
  storage_subdir: .tool-results # 完整结果会话输出目录
  exempt_tools: # 下面的工具读文件结果不走预算控制
    - read_file
    - read_file_tool
  elide_superseded_writes: false
  superseded_write_min_chars: 2000
  keep_recent_writes: 1

# 15. Tool Artifact Handle Registry: 工具生成了一个文件，系统会登记文件引用并分配 art_xxxxxxxx，即使前面的工具消息被压缩，模型之后仍可以用这个编号引用产物。
tool_artifacts:
  enabled: true
  max_entries: 100 # 会话最多保留 100 条登记，超出淘汰最旧的记录
  detect_refs_in_text: true
  inject_model_context: true
  resolve_handles_in_args: true

# 16. Suggestions: 生成回答后的追问建议
suggestions:
  enabled: true
  max_suggestions: 3

# 17. Input Polish: 发送前润色输入框里的草稿
input_polish:
  enabled: true
  max_chars: 4000
  model_name: null # 沿用默认聊天模型，不单独指定一个润色模型

# 18. Voice Input: 将录音转为文字
# voice_input:
#   base_url: https://speech.example.com/v1
#   model: your-transcription-model
#   api_key: $VOICE_INPUT_API_KEY  # Optional for services without authentication.
#   language: zh                 # Optional; omit to detect the spoken language.
#   max_audio_bytes: 10485760     # 10 MiB; must not exceed the provider's limit.
#   max_duration_seconds: 120    # Browser recording limit.
#   timeout_seconds: 60          # Total provider request timeout (1–120 seconds).

# 19. Loop Detection: 检测并中断重复的工具调用
loop_detection:
  enabled: true
  warn_threshold: 3
  hard_limit: 5
  window_size: 20
  max_tracked_threads: 100
  tool_freq_warn: 30
  tool_freq_hard_limit: 50

# 20. PII Redaction Middleware: 脱敏个人身份信息
pii_redaction:
  enabled: false

# 21. Tool Progress State Machine: 启用后，它会按聊天和工具跟踪结果：连续 3 次没进展会提醒模型换策略。
tool_progress:
  enabled: true
  stagnation_threshold: 3    # 同一个工具连续 3 次出现问题，就进入 WARNED（警告）。比如：错误/部分成功等
  warn_escalation_count: 2   # 警告后再连续出现 2 次问题，工具进入 BLOCKED 状态
  inject_assessment: true     # 把「结果重复」「没找到结果，换个查法」之类的提示交给模型
  jaccard_similarity_threshold: 0.8  
  min_word_count_for_similarity: 10 
  max_tracked_threads: 100
  exempt_tools:        # 不参与这次追踪的工具
    - ask_clarification
    - write_todos
    - present_files

# 22. Read-Before-Write File Gate: 修改已有文件前先读当前版本
read_before_write:
  enabled: true
  elide_blocked_payloads: true
  elide_min_chars: 2000

# 23. Harness Guard: 识别工具错误并提示改用其他方法
harness_guard:
  enabled: true
  write_verify_syntax: false
  block_on_syntax_error: true
  targeted_hints_enabled: true
  max_repeated_error_signatures: 2
  detect_alternating_loops: true
  max_loop_history: 20
  max_tracked_scopes: 1000

# 24. Projects: 管理项目的对话分组、项目指令和文档索引
projects:
  instructions_max_bytes: 8192
  shelf_index_max_entries: 50
  shelf_index_max_bytes: 4096
  trash_retention_days: 30
  summaries_enabled: true
  summary_max_bytes: 256
  summary_concurrency: 2
  summary_queue_size: 32
  summary_timeout_seconds: 60
  search_max_chars_per_document: 1000000
  search_max_total_chars: 8000000

# 25. Provider Safety Termination: 模型因安全原因终止时，不执行残缺的工具调用
safety_finish_reason:
  enabled: true

# 26. Uploads: 设置文件上传规则
uploads:
  max_files: 10
  max_file_size: 52428800
  max_total_size: 104857600
  auto_convert_documents: false # 不在 Gateway 自动转换 Office/PD
  pdf_converter: auto # ignore

# 27. Sandbox: 沙箱配置（OpenSandbox）
sandbox:
  use: deerflow.community.opensandbox:OpenSandboxProvider
  domain: host.docker.internal:8080
  protocol: http
  api_key: $OPEN_SANDBOX_API_KEY
  image: python:3.11
  use_server_proxy: true # deerFlow 不直接连沙箱容器，而是让 OpenSandbox 服务转发 Bash 命令、文件读写和健康检查。
  replicas: 10 # 沙箱软上限，超过10会优先删除空闲沙箱，而不是新建；新建沙箱直到资源不够用
  sandbox_timeout: 14400 # 不重要，OpenSandbox 给容器的服务端租期，创建时开始计时，执行命令等操作会续期
  idle_timeout: 900 # 沙箱用完后空闲满 15 分钟才会被定时回收

# 28. Subagent Runtime: 管理子 Agent 的运行参数
subagent_runtime:
  checkpoint_enabled: false
  max_running: 5
  max_queued: 64
  admission_policy: queue
  queue_timeout_seconds: 300

# 29. Subagents: 设置子 Agent 的预算与个别行为
subagents:
  timeout_seconds: 1800 # 子agent执行时间
  max_turns: 120
  max_total_per_run: 6 # 限主 Agent 整次运行委派多少个子任务
  token_budget:
    enabled: true
    max_tokens: 20000
    warn_threshold: 0.7 # 预算报警

  agents: # 官方 子agent
    general-purpose:
      timeout_seconds: 2700
      max_turns: 250
      token_budget:
        max_tokens: 30000
        # model: qwen3:32b    可以指定，默认lead_agent
      thinking_enabled: true # Enable thinking/reasoning for this subagent (default: false)
      reasoning_effort: medium # Use an effort value or alias supported by this model
      skills: # 允许使用的skills。不写skill这个key，默认是全部
        - web-search
        - data-analysis
    bash:
      timeout_seconds: 300
      max_turns: 80
      skills: [] # 不允许使用skill
  # 自定义 agent
  custom_agents:
    analysis:
      description: "Data analysis specialist for processing datasets and generating insights"
      system_prompt: |
        You are a data analysis subagent. Focus on:
        - Processing and analyzing datasets
        - Generating visualizations
        - Providing statistical insights
      tools: # 允许使用的tools,不写skill这个key，默认是全部
        - bash
        - read_file
        - write_file
      skills:
        - data-analysis
        - visualization
      model: inherit # 'inherit' uses parent's model
      thinking_enabled: true
      reasoning_effort: medium
      max_turns: 80
      timeout_seconds: 600

# 30. Subagent Batches: 持久化管理大批量子 Agent 委派
subagent_batches:
  enabled: true
  poll_interval_seconds: 1
  lease_seconds: 120
  max_items_per_batch: 5000
  default_max_live_items: 100
  max_live_items_per_batch: 1000
  default_max_running_items: 3
  max_running_items_per_batch: 64
  max_attempts: 3
  max_result_chars: 100000
  result_preview_max_chars: 2000

# 31. Tool Result Verification: 为工具结果生成可引用的执行回执，可选用模型复核验收条件
verification:
  receipts_enabled: true
  receipts_render_mode: delegation_only
  judge_enabled: false
  judge_model_name: null

# 32. HITL Tool Approval: 工具执行前的人工审批（当前不启用）
hitl_approval:
  enabled: false
  tools: []
  default_mode: ask
  allowed_modes:
    - ask
    - auto
  review_unknown_tools: true
  allow_tools: []
  deny_tools: []
  always_ask_tools: []
  reviewer_model: null
  reviewer_timeout_seconds: 30
  reviewer_max_input_bytes: 65536
  max_payload_bytes: 524288
  child_approval_timeout_seconds: 300
  non_interactive: deny
  max_actions: 32

# 33. ACP Agents: 配置可由 DeerFlow 调用的外部 ACP 兼容 Agent

# 34. Skills: 管理 Skill 及安全扫描
skills:
  container_path: /mnt/skills
skill_scan:
  enabled: true

# 35. Title Generation: 自动生成会话标题
title:
  enabled: true
  max_words: 6
  max_chars: 60
  model_name: null

# 36. Summarization: 达到阈值时压缩长对话历史，可选记录任务进展供后续对话使用
task_continuity:
  enabled: false
  max_batches: 32
  max_records_per_batch: 256
  max_record_chars: 16000
summarization:
  enabled: true
  model_name: null
  trigger:
    - type: tokens
      value: 32000
  keep:
    type: messages
    value: 10
  trim_tokens_to_summarize: 15564
  summary_prompt: null
  skill_file_read_tool_names:
    - read_file
    - read
    - view
    - cat

# 37. Memory: 管理 Agent 记忆
memory:
  enabled: true
  injection_enabled: true
  shutdown_flush_timeout_seconds: 30.0
  manager_class: deermem
  mode: middleware
  backend_config:
    storage_path: ""
    storage_class: file
    strict_user_scope: false
    manifest_filename: memory.json
    file_lock_timeout_seconds: 10
    retrieval_adapter: fts5
    retrieval_index_path: ""
    debounce_seconds: 30
    max_wait_seconds: 300
    queue_max_depth: 1000
    model: null
    max_facts: 100
    fact_confidence_threshold: 0.7
    fact_eviction_policy: confidence
    fact_eviction_shadow_enabled: false
    eviction_confidence_weight: 0.65
    eviction_confirmation_weight: 0.25
    eviction_access_weight: 0.1
    eviction_confirmation_half_life_days: 90
    eviction_access_half_life_days: 30
    eviction_correction_reserved_fraction: 0.1
    eviction_correction_reserved_max: 10
    eviction_reserved_categories:
      - correction
    eviction_decay_exempt_categories: []
    eviction_audit_max_entries: 200
    max_injection_tokens: 2000
    token_counting: tiktoken
    guaranteed_categories:
      - correction
    guaranteed_token_budget: 500
    staleness_review_enabled: true
    staleness_age_days: 90
    staleness_min_candidates: 3
    staleness_max_removals_per_cycle: 10
    staleness_protected_categories:
      - correction
    staleness_max_lifetime_multiplier: 20.0
    staleness_max_extension_days: 3650
    consolidation_enabled: false
    consolidation_min_facts: 8
    consolidation_max_groups_per_cycle: 3
    consolidation_max_sources: 8

# 38. Blob Storage: 按内容哈希存储二进制对象，去重并校验完整性
blob_storage:
  enabled: false
  backend: local_fs
  backend_config: {}

# 39. Agent Management API: 通过 Gateway HTTP API 管理自定义 Agent 的定义；存储方式见 #44
agents_api:
  enabled: true

# 40. Skill Self-Evolution: 允许 Agent 创建和改进 Skill
skill_evolution:
  enabled: false
  moderation_model_name: null
  security_fail_closed: true # 

# 41. Database: 配置应用数据库与 LangGraph 持久化后端
database:
  backend: postgres
  postgres_url: $DATABASE_URL

# 42. Inbound Webhook Dedupe Storage: 记录入站 Webhook 的去重状态，避免重复投递被重复处理 ？？？

# 43. Run Events: 配置运行事件的存储后端
run_events:
  backend: db

# 44. Agent Storage: 存储自定义 Agent 和托管子 Agent 的定义
agent_storage:
  backend: db

# 45. Scheduled Tasks: 管理定时任务
scheduler:
  enabled: true
  tool_enabled: true
  multi_instance: false
  poll_interval_seconds: 5
  lease_seconds: 120
  max_concurrent_runs: 3
  max_concurrent_runs_per_user: 2
  queue_timeout_seconds: 3600
  min_once_delay_seconds: 60
  recursion_limit: 1000

# 46. Per-Agent MCP Credentials: 为指定 Agent 配置访问 MCP 服务的专用凭据
mcp_agent_auth: {}
# Per-user browser OAuth for a deployment MCP service在 extensions_config.json中配置
mcp_tasks: # 提交远端任务后，Gateway 在后台继续查状态吗
  enabled: false
  poll_interval_seconds: 5
  lease_seconds: 120
  max_concurrent_polls: 8
  max_poll_backoff_seconds: 300
  input_required_poll_interval_seconds: 60
  tracking_degraded_after_errors: 3
  max_result_bytes: 65536
  result_preview_max_chars: 2000

# 47. Deployment Topology: 设置单实例或多实例部署（当前单机部署）
deployment:
  multi_instance: false

# 48. Run Ownership: 配置多实例下的运行归属租约和心跳（当前单机部署）
run_ownership:
  lease_seconds: 30
  grace_seconds: 10
  heartbeat_enabled: false

# 49. Stream Bridge: 将 Gateway 的运行事件转发给 SSE 客户端
stream_bridge:
  type: redis
  redis_url: redis://redis:6379/0
  queue_maxsize: 256
  heartbeat_interval_seconds: 15
  stream_ttl_seconds: 86400
  legacy_end_scan_enabled: true
  producer_lease_recovery_enabled: false
  recovered_stream_cleanup_delay_seconds: 60
  max_connections: 100

# 50. User-Owned IM Channel Connections: 管理登录用户与个人 IM 账号的绑定
channel_connections:
  enabled: true
  telegram:
    enabled: false
  slack:
    enabled: false
  discord:
    enabled: false
  feishu:
    enabled: false
  dingtalk:
    enabled: true
  wechat:
    enabled: true
  wecom:
    enabled: false

# 51. IM Channels: 配置飞书、Telegram 等即时通信平台的机器人连接与运行参数

# 52. Guardrails: 在执行工具前按规则检查，决定是否允许调用

# 53. TypeSafe (Jev) Client Defaults: 为使用 TypeSafe 的组件设置默认接口地址、模型、超时与重试

# 54. Authorization: 按角色限制工具、API 路由等资源的访问权限
authorization:
  enabled: false

# 55. Circuit Breaker: 模型服务连续失败时暂停调用，冷却后尝试恢复

# 56. LLM Call Concurrency: 限制单个 Gateway 进程内的模型调用并发，并设置重试策略

# 57. SSO / OIDC Authentication: 通过 OIDC 身份提供商启用单点登录

# 58. Local Authentication: 管理邮箱注册以及密码登录的失败次数与锁定时间

# 59. Plugins: 加载部署端已安装的后端插件
plugins:
  # 工作区搜索
  - name: workspace-search
    package: deerflow-extension-workspace-search
    use: deerflow_workspace_search:install
    enabled: true
    table_prefix: extension_workspace_search_
  # office 预览
  - name: office_preview
    package: deerflow-extension-office-preview
    use: deerflow_extension_office_preview:install
    enabled: true
    required: false
    config: {}
  # agent 团队
  - name: agent-teams
    package: deerflow-extension-agent-teams
    use: deerflow_extension_agent_teams:install
    enabled: true
    config:
      enabled: true
      storage_url: $DATABASE_URL
      storage_schema: agent_teams
  # 知识库套件
  - name: knowledge-suite
    package: deerflow-extension-knowledge-suite
    use: deerflow_extension_knowledge_suite:install
    enabled: true
    required: true
    config:
      management_enabled: true
      retrieval:
        use_platform_catalog: true
        rerank: true
  # 未在 plugins 中配置的仓库扩展：
  # bookmarks：收藏会话中的助手回复，并支持搜索和管理书签。
  # example：插件开发示例，演示如何注册不同类型的扩展功能。
  # jev-classify：通过 Jev 或兼容模型对一批文本进行分类。
  # jev-context：裁剪较早的只读工具结果，减少上下文占用。
  # jev-screening：对抓取的网页等外部内容做辅助风险筛查。
  # knowledge-example：使用内置模拟数据演示只读知识库，不连接真实知识源。
  # knowledge-center：提供知识中心页面，用于浏览知识库、上传文档和管理设置。
  # knowledge-management：提供文档导入、解析和模型管理等操作的后端适配能力。
  # knowledge-platform：管理知识库连接、访问权限和统一后端接口。
  # lightrag：接入 LightRAG，提供只读文档检索和实体关系查询。
  # report-sections：按章节编写、组织并汇总长报告。
  # retrieval：用内置演示语料展示检索和引用产物，不连接真实知识库。
  # run-postmortem：根据已结束的 Agent 运行记录生成复盘报告。
  # skill-evolution：根据运行证据提出并受控地应用技能改进。
  # weknora：接入 WeKnora，为聊天提供知识库范围选择和只读检索。
  # workflows：用受限脚本编排多个 Agent 的工作流程。
```



## 2.`.env`

```bash
# 原样复制.env.example的内容

# Absolute path to the DeerFlow data directory.
DEER_FLOW_HOME=/home/your-user-name/deerflow-docker/data/.deerflow

# Web UI listen address and port.
BIND_HOST=127.0.0.1
PORT=2026

# Enable the OpenSandbox SDK and reuse the server's API key.
UV_EXTRAS=opensandbox
OPEN_SANDBOX_API_KEY=your-opensandbox-api-key

# API key for the configured chat model.
OPENAI_API_KEY=your-openai-api-key

# PostgreSQL application password. Generate with: openssl rand -hex 32
DEER_FLOW_POSTGRES_PASSWORD=REPLACE_WITH_POSTGRES_APP_PASSWORD
DATABASE_URL=postgresql://deerflow:${DEER_FLOW_POSTGRES_PASSWORD}@postgres:5432/deerflow

# WeKnora retrieval and management API keys.
WEKNORA_BASE_URL=http://weknora-api:8080
KNOWLEDGE_PLATFORM_DATABASE_URL=${DATABASE_URL}
WEKNORA_TENANT_ID=your-tenant-id
WEKNORA_USER_KEY=your-weknora-user-key
WEKNORA_ADMIN_KEY=your-weknora-admin-key
```

## 3.`extensions_config.json`

这里的`"_comments"`仅提供注释的作用，复制时删除即可。

```json
{
  "_comments": {
    "ATTENTION!!!": "会实时更新",
    "middlewares": "额外的 Agent 中间件。若 config.yaml 显式设置 extensions.middlewares，则用 YAML 的整份列表，不与这里合并。",
    "mcpInterceptors": "在 MCP 调用前后做自定义处理。",
    "mcpServers": "按名称登记部署级共享 MCP 服务器。接入 MCP 工具时在这里添加，DeerFlow 会自动发现服务器提供的工具。",
    "skills": "按名称单独设置 Skill 的启用状态。空对象表示沿用默认设置，启动全部 Skill。"
  },
  "middlewares": [],
  "mcpInterceptors": [],
  "mcpServers": {},
  "skills": {}
}
```





