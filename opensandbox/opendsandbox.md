# 1. Opensandbox 使用

Python SDK使用

生成初始 Docker 配置

```bash
uvx opensandbox-server init-config your-project/config/.sandbox.toml --example docker
# uvx: 在隔离的 Python 环境中运行命令行工具
# opensandbox-server	OpenSandbox 服务端程序
# init-config	初始化配置文件
# your-project/config/.sandbox.toml	配置文件的保存路径
# --example docker	使用官方提供的 Docker 配置模板

openssl rand -hex 32 # 写入 config/.env；不需要在 .sandbox.toml 中写入 api_key = "${OPEN_SANDBOX_API_KEY}"
```



创建沙箱

```bash
uv add opensandbox
```



```python
import asyncio
from datetime import timedelta

from opensandbox import Sandbox
from opensandbox.config import ConnectionConfig
from opensandbox.exceptions import SandboxException


async def main() -> None:
    config = ConnectionConfig(
        domain="localhost:8080",
        api_key="your-api-key",  # or set OPEN_SANDBOX_API_KEY
    )
    try:
        sandbox = await Sandbox.create(
            "ubuntu:24.04",
            timeout=timedelta(minutes=10),
            connection_config=config,
        )
        try:
            execution = await sandbox.commands.run("echo 'Hello Sandbox!'")
            print(execution.logs.stdout[0].text)
        finally:
            await sandbox.destroy()
    except SandboxException as exc:
        print(f"Sandbox Error [{exc.error.code}]: {exc.error.message} (request_id={exc.request_id})")


if __name__ == "__main__":
    asyncio.run(main())

```



```bash
# 终端一，启动服务端
uvx --env-file ./config/.env opensandbox-server --config ./config/.sandbox.toml

# 终端二，运行客户端
docker pull ubuntu:24.04
docker pull opensandbox/execd:v1.1.0
uv run --env-file ./config/.env test1.py
```





## 1.1 核心用法

```python
OpenSandbox Python SDK
│
├── ConnectionConfig              连接配置
│   ├── domain                    服务端地址
│   ├── api_key                   身份认证
│   └── request_timeout           请求超时时间
│
├── Sandbox                       操作单个沙箱
│   │
│   ├── 生命周期管理
│   │   ├── create()              创建沙箱
│   │   ├── get_info()            查询沙箱信息
│   │   ├── renew()               续期
│   │   ├── pause()               暂停
│   │   ├── resume()              恢复
│   │   ├── connect()             重新连接
│   │   ├── close()               关闭本地连接
│   │   └── destroy()             销毁沙箱
│   │
│   ├── 网络访问
│   │   ├── get_endpoint()        获取端口访问地址
│   │   └── health_check          自定义健康检查
│   │
│   ├── commands                  命令管理
│   │   ├── run()                 执行命令
│   │   ├── set_env()             设置环境变量
│   │   ├── create_session()      创建 Bash 会话
│   │   ├── run_in_session()      在会话中执行命令
│   │   ├── delete_session()      删除会话
│   │   ├── get_command_status()  查询命令状态
│   │   └── get_background_command_logs()
│   │                             获取后台命令日志
│   │
│   ├── files                     文件管理
│   │   ├── write_files()         写入文件
│   │   ├── read_file()           读取文件
│   │   ├── list_directory()      查看目录
│   │   ├── search()              搜索文件
│   │   ├── delete_files()        删除文件
│   │   └── read_bytes_stream()   流式读取文件
│   │
│   └── get_metrics()             获取资源使用情况
│
└── SandboxManager                统一管理多个沙箱
    ├── list_sandbox_infos()      查询沙箱列表
    ├── get_sandbox_info()        查询指定沙箱
    ├── pause_sandbox()           暂停指定沙箱
    ├── resume_sandbox()          恢复指定沙箱
    └── kill_sandbox()            销毁指定沙箱
```

### 1.1.1 生命周期管理与网络访问

```python
import asyncio
from datetime import timedelta

from opensandbox import Sandbox
from opensandbox.config import ConnectionConfig


async def main() -> None:
    config = ConnectionConfig(domain="localhost:8080")
    sandbox = await Sandbox.create(
        "ubuntu:24.04",
        timeout=timedelta(minutes=10),
        connection_config=config,
    )

    try:
        # 1. 续期并查询 TTL。到期时间 = 当前时间 + 指定时长，创建时传 timeout=None 可禁用自动过期。
        await sandbox.renew(timedelta(minutes=30))
        info = await sandbox.get_info()

        # 2. 获取应用端口的访问地址，发送请求时需携带 endpoint.headers。
        endpoint = await sandbox.get_endpoint(8080)
        url = f"{sandbox.connection_config.protocol}://{endpoint.endpoint}/health"

        # 3. 暂停沙箱，等待状态变为 Paused 后再恢复。
        await sandbox.pause()
        while (await sandbox.get_info()).status.state != "Paused":
            await asyncio.sleep(1)

        resumed = await Sandbox.resume(sandbox_id=sandbox.id, connection_config=config)
        await sandbox.close()
        sandbox = resumed

        # 4. 通过 ID 连接到已运行的沙箱。
        attached = await Sandbox.connect(sandbox.id, connection_config=config)
        await attached.close()
    finally:
        # 5. 清理沙箱
        await sandbox.destroy()


if __name__ == "__main__":
    asyncio.run(main())
```

### 1.1.2 命令执行、会话与流式传输

```python
import asyncio
from datetime import timedelta

from opensandbox import Sandbox
from opensandbox.config import ConnectionConfig
from opensandbox.models.execd import ExecutionHandlers, RunCommandOpts


async def main() -> dict[str, str]:
    config = ConnectionConfig(domain="localhost:8080", request_timeout=timedelta(minutes=5))
    sandbox = await Sandbox.create("ubuntu:24.04", connection_config=config)
    try:
        # 1. 流式输出：每收到一段标准输出，SDK 就调用一次 on_out。
        stdout = []
        async def on_out(msg):
            stdout.append(msg.text)
        await sandbox.commands.run(
            "for i in 1 2 3; do echo step-$i; sleep 0.2; done",
            handlers=ExecutionHandlers(on_stdout=on_out),
        )

        # 2. 直接传参：跳过 Shell 解析，$HOME 会保留原文。
        argv_result = await sandbox.commands.run(["printf", "%s\n", "$HOME", "hello world"])

        # 3. Bash 会话：APP_ENV 对后续命令生效，STEP 只在当前会话中生效。
        await sandbox.commands.set_env("APP_ENV", "staging")
        session_id = await sandbox.commands.create_session(working_directory="/tmp")
        try:
            await sandbox.commands.run_in_session(session_id, "export STEP=1")
            session_result = await sandbox.commands.run_in_session(
                session_id, 'echo "$APP_ENV:$STEP $(pwd)"'
            )
        finally:
            await sandbox.commands.delete_session(session_id)
        # 4. 后台任务：用任务 ID 查询状态，用游标读取新增日志。
        bg = await sandbox.commands.run(
            "echo job-start; sleep 1; echo job-done",
            opts=RunCommandOpts(background=True, timeout=timedelta(minutes=5)),
        )
        logs = []
        cursor = 0
        while True:
            status = await sandbox.commands.get_command_status(bg.id)
            while True:
                page = await sandbox.commands.get_background_command_logs(bg.id, cursor)
                if not page.content or page.cursor is None or page.cursor == cursor:
                    break
                logs.append(page.content)
                cursor = page.cursor
            if status.running is False:
                break
            await asyncio.sleep(0.5)

        return {
            "streaming": "".join(stdout),
            "argv": argv_result.text,
            "session": session_result.text,
            "background": "".join(logs),
        }
    finally:
        await sandbox.destroy()


if __name__ == "__main__":
    asyncio.run(main())

```

### 1.1.4文件操作

```python
import asyncio
from contextlib import aclosing
from datetime import timedelta

from opensandbox import Sandbox
from opensandbox.config import ConnectionConfig
from opensandbox.models.filesystem import DirectoryListEntry, SearchEntry, WriteEntry


async def main() -> None:
    config = ConnectionConfig(domain="localhost:8080")
    sandbox = await Sandbox.create(
        "ubuntu:24.04",
        timeout=timedelta(minutes=10),
        connection_config=config,
    )

    try:
        # 1. 写入并读取文本文件。权限 644 表示所有者可读写，其他用户只读。
        await sandbox.files.write_files([
            WriteEntry(path="/tmp/hello.txt", data="Hello World", mode=644)
        ])
        content = await sandbox.files.read_file("/tmp/hello.txt")

        # 列出 /tmp 下的第一层目录项，再搜索匹配 *.txt 的文件。
        entries = await sandbox.files.list_directory(DirectoryListEntry(path="/tmp", depth=1))
        matches = await sandbox.files.search(SearchEntry(path="/tmp", pattern="*.txt"))

        # 删除原文件前，先为下面的流式下载示例准备压缩包。
        await sandbox.commands.run("tar -czf /tmp/archive.tar.gz -C /tmp hello.txt")
        await sandbox.files.delete_files(["/tmp/hello.txt"])

        # 2. 分块读取压缩包并统计字节数。即使提前退出循环，aclosing 也会关闭数据流。
        downloaded_bytes = 0
        async with aclosing(await sandbox.files.read_bytes_stream("/tmp/archive.tar.gz")) as chunks:
            async for chunk in chunks:
                downloaded_bytes += len(chunk)

        # 3. 创建使用指定 Linux 用户 ID 和组 ID 的文件客户端，原来的 sandbox.files 不受影响。
        user_files = sandbox.files_with_identity(1001, 1001)
    finally:
        await sandbox.destroy()


if __name__ == "__main__":
    asyncio.run(main())

```

### 1.1.5 管理与指标

```python
import asyncio
from datetime import timedelta

from opensandbox import Sandbox
from opensandbox.config import ConnectionConfig
from opensandbox.manager import SandboxManager
from opensandbox.models.sandboxes import SandboxFilter


async def main() -> None:
    config = ConnectionConfig(domain="localhost:8080")
    sandbox = await Sandbox.create(
        "ubuntu:24.04",
        timeout=timedelta(minutes=10),
        connection_config=config,
    )

    try:
        # 1. 从当前沙箱的 execd 获取实时 CPU 和内存使用情况。
        metrics = await sandbox.get_metrics()

        # 2. 通过管理器向服务端查询沙箱列表，无需逐个连接沙箱内的 execd。
        async with await SandboxManager.create(connection_config=config) as manager:
            # 只查询运行中的沙箱，每页最多 20 条。
            page = await manager.list_sandbox_infos(
                SandboxFilter(states=["Running"], page_size=20)
            )

            for item in page.sandbox_infos:
                print(item.id, item.status.state)
    finally:
        # 只销毁本示例创建的沙箱。
        await sandbox.destroy()


if __name__ == "__main__":
    asyncio.run(main())

```