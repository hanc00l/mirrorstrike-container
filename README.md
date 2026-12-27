# mirrorstrike-container

基于 Kali Linux 的 MirrorStrike Docker 容器环境，面向 **渗透测试 / CTF / 代码审计 / Pwn** 四类任务场景：**AI 执行器仅 pi-coding-agent**、**无 metasploit**、**零 GitHub 下载工具**（仅允许 URL+SHA256 锁定的 pinned 资产，集中定义在 `container/Dockerfile.base`；capa-rules 已固定为 tarball+SHA256）、**交互单 JDK8**（jadx/apktool 等需新 JVM 的工具经 wrapper 绑定独立 JVM 隔离），重量级工具与 nuclei 模板在 agent 版经运行时挂载提供、在 tsec 托管版随镜像预置。

## 镜像变体

| 变体 | 标签 | 用途 | 大小（实测） |
|------|------|------|------------|
| **公共 base** | `base` | agent 共享层：apt 工具面、pinned 资产（chisel/grpcurl/httpx/jwt_tool/php_filter_chain_generator/jadx/apktool/capa/capa-rules/JDK21）、Android 栈、JDK8、pinned Node 24.9 + 双版本 pnpm、kali 用户、nmap 入口修复、nuclei 离线配置 | 5.58 GB 未压缩 |
| **agent** | `latest` | `FROM base` + qemu 系/libc6-dbg + semgrep + pi-coding-agent 1.12.0；四场景显式最小清单，tsec-hosted 工具面超集 | 6.65 GB 未压缩 |
| **tsec 托管版** | `20261227`（另打 `latest`） | tsecbench 托管 all-in-one（内置 PG/Redis server），仅用于托管仿真环境；含 nmap 入口修复与工具面收敛 | 6.38 GB 未压缩 / 2532 MB 压缩（构建脚本 3GB 门禁） |

## 快速开始

```bash
# agent
docker pull ghcr.io/hanc00l/mirrorstrike-container:latest
docker run -it ghcr.io/hanc00l/mirrorstrike-container:latest

# tsec 托管版：由主仓 deploy/hosted/build-image.sh 构建，
# run-hosted-sim.sh 按 all-in-one 方式启动（内置 PG/Redis + guard 调度器）
```

## 设计要点（base + agent）

| 要点 | 说明 |
|------|------|
| 分层 | 公共 `base`（`Dockerfile.base`）承载 agent 共享层与全部 pinned 版本；agent 只追加 qemu/libc6-dbg + semgrep + pi |
| 显式最小 apt 清单 | 无元包、无 metasploit，按四场景显式列出工具 |
| 零预装系统字典 | seclists/dirb/wordlists(rockyou) 不随镜像；平台 `skills/dicts` 技能承担（agent 由 Worker 同步并 ro 挂载，tsec-hosted 随 `app/` 入镜像） |
| 零 GitHub 下载 | 仅允许 URL+SHA256 锁定的 pinned 资产（chisel/grpcurl/httpx/jwt_tool/php_filter_chain_generator/jadx/apktool/capa/capa-rules/JDK21/Node24，**定义只在 base**）；nuclei/naabu/katana/ropper 等用 Kali 源版本 |
| Node 工具链统一 | pinned Node 24.9 tarball（`/opt/node24`，构建期断言 >=24.9，覆盖 pi 的 >=22.19）+ corepack 0.36 + 双版本 pnpm（12.16.1 / 11.28.5 DSH workspace）；全局 npm 安装固定 `/opt/node24/bin/npm` |
| AI 执行器 pi-only | 仅 `@earendil-works/pi-coding-agent`（**版本锁定 1.12.0** + 漂移断言；+ MCP SDK 解析兜底） |
| 单 JDK8 | SDKMAN Zulu（交互/Agent 面唯一 JDK，安装后剔除 JavaFX）；jadx/apktool 经 wrapper 绑定 `/opt/android/jre`（jlink 裁剪 JRE21，pinned 1.5.6/3.0.2）运行 |
| playwright 可选内置 | `WITH_PLAYWRIGHT=1` 默认开：apt chromium + npm playwright/@playwright/mcp + `@playwright/cli@0.1.27` + `playwright-cli` wrapper（固定 `/usr/bin/chromium`，全局配置 `/opt/playwright-cli`），经平台 `mcp/mcp.json` 接线 |
| sudo 免密 | 运行用户 kali(uid 1000)，适配平台高安全档（镜像默认用户 + sudo 提权） |
| 无 server 端组件 | 不装 postgresql/redis-server/tini；数据库客户端完整直装（mysql/psql/redis-cli），PG/Redis 服务端由平台侧提供 |
| /opt 全挂载 | agent：`tools`/`kb`/`workspace`/`traffic` 仅建占位目录，运行时 `-v` 注入；tsec-hosted：`tools`/`kb` 为镜像内 COPY/最小化语料，`workspace`/`traffic` 仍运行时注入 |

## 运行时挂载点

容器预留以下路径。agent 通过运行时 `-v` 注入（镜像内不安装任何工具到这些目录）；tsec-hosted 的 `tools`/`kb`/`app` 随镜像预置，`workspace`/`traffic` 仍由运行时注入。

| 路径 | 用途 |
|---|---|
| `/opt/tools` | 第一方工具发布根（agent 为只读挂载；tsec-hosted 为镜像内 COPY） |
| `/opt/kb` | 知识库与 nuclei 模板（agent 为只读挂载；tsec-hosted 为镜像内最小化语料 + 现场索引） |
| `/opt/workspace` | 项目工作区（`projects/<pid>`，平台按任务目录细粒度挂载） |
| `/opt/traffic` | 流量存档（平台 Worker 侧写入；任务容器只挂 CA 公钥证书单文件 ro） |
| `/opt/mirrorstrike/pi-agent` | pi 执行器共享层（只读；extensions/CLAUDE.md 等；tsec-hosted 随 `app/` 预置） |
| `/opt/mirrorstrike/skills` | 平台技能（只读；含 `skills/dicts` 数据面；tsec-hosted 随 `app/` 预置） |
| `/opt/mirrorstrike/bin` | 平台二进制（只读；mcp-server/kb 等；tsec-hosted 随 `app/` 预置） |
| `/opt/mirrorstrike/prompts` | 平台提示词（只读；tsec-hosted 随 `app/` 预置） |
| `<任务工作区>` | `/opt/workspace/projects/<pid>/tasks/<tid>` rw；`dicts/` 为平台字典 ro 别名 |
| `/workspace/project` | interactive 任务的项目根 rw（普通任务不挂） |

**pi 会话目录**：平台 Worker 的 Agent 会话根在任务工作区 `.mirrorstrike/pi-agents`，随任务目录整删；独立的全局 `pi-agent/agents` 会话卷与 Agent 日志不再挂给任务容器（pi-agent 共享层仍以只读层注入，其历史 `agents/` 路径如存在也仅只读）。tsec 托管调度器是例外：entrypoint 直驱 guard.py，使用镜像内 `/opt/mirrorstrike/pi-agent/agents` 作为可写会话层（`run-hosted-sim.sh` 会单独挂载观测目录），两者不要混用。

镜像默认 `WORKDIR` 为 `/opt/mirrorstrike`（中立位置）；Agent 进程的实际工作目录由 Worker 设置为 `/opt/mirrorstrike/pi-agent`。agent 无 ENTRYPOINT，平台 Worker 统一以 `--entrypoint tail … -f /dev/null` 拉起容器并经 `docker exec` 拉起 Agent；容器生命周期随 Agent 期望（有在途 Agent 保活，全部退出后回收，Planner 补位后重建）。tsec-hosted 使用 `tini + entrypoint.sh` 启动内置 PG/Redis 与 guard 调度器。

## agent 工具链

> 公共 base 工具面 + agent 层追加（qemu-user/-static + libc6-dbg、semgrep、pi-coding-agent）。

### 渗透测试
nmap、masscan、httpx、nuclei（模板走 `/opt/kb/kb-resource/nuclei-templates` 挂载）、naabu、sqlmap、gobuster、ffuf、feroxbuster、katana、arjun、sstimap、wpscan、netexec、certipy、krb5-user（kinit）、smbmap、responder、coercer、bloodyad、enum4linux-ng、evil-winrm、impacket、smbclient、hydra、john、proxychains4、sshpass、chisel、whatweb、wafw00f、searchsploit（exploitdb）、grpcurl、kubectl、数据库客户端（mysql/psql/redis-cli）；fscan、gsl5-cli、mdut-cli、JNDIExploit、suo5、frp 经 `/opt/tools/deepstrike-kit` 挂载提供；独立 ysoserial 如节点保留，则只走 `/opt/tools/ysoserial` bash 路线

### CTF
pwntools、ROPgadget、ropper、one_gadget、pycryptodome、pycryptodomex、z3-solver、binwalk、foremost、steghide、exiftool、hashid、fcrackzip、scapy、unicorn、gmpy2、requests、beautifulsoup4

### Java 反序列化 / JWT / PHP 利用链
jwt_tool、phpggc、php_filter_chain_generator；JNDIExploit 由 `/opt/tools/deepstrike-kit` 提供（tsec-hosted 随镜像）

### 代码审计
semgrep（`~/.local/bin`）、gitleaks、nuclei（DAST）

### Pwn 与逆向
gdb + gdb-multiarch + gdbserver、strace、radare2、yara、patchelf、qemu-user / qemu-user-static、ROPgadget、ropper、seccomp-tools、one_gadget、upx-ucl、nasm、gcc-multilib/g++-multilib、libc6-dbg、jadx 1.5.6 / apktool 3.0.2（pinned + jlink 裁剪 JRE21，落 `/opt/android`）、capa v9.4.0 + 离线规则（落 `/opt/capa`）、adb/apksigner/zipalign/aapt；ghidra 等正式逆向管线由 mirrorstrike `deploy/reverse-static` 专用镜像经 `run_reverse_tool` 承载

### AI 代理与浏览器
- [pi-coding-agent](https://github.com/earendil-works/pi-mono)（`pi` CLI；1.12.0 版本锁定；Node 基线 >= 24.9（pinned 24.9.0 tarball，构建期断言，覆盖 pi 的 >=22.19））
- Playwright + @playwright/mcp + @playwright/cli（`playwright-cli` agent CLI；浏览器走 apt chromium，无头；有头场景用 `xvfb-run` 兜底）

pi 扩展经 `pi-agent/extensions/mirrorstrike-mcp.ts` 注册 MCP 工具；镜像内置 `@modelcontextprotocol/sdk`，并把 `/opt/mirrorstrike/node_modules` 软链到 `/opt/node24/lib/node_modules`，供 `/opt/mirrorstrike/pi-agent` 下的扩展做 ESM 依赖解析兜底（agent 运行时由宿主机只读挂载，tsec-hosted 随 `app/` 入镜像）。全局 npm 安装一律用 `/opt/node24/bin/npm` 绝对路径：sudo 的 `secure_path` 不含 `/usr/local/bin`，裸 `sudo npm` 会命中 apt 版并装到 `/usr/local/lib/node_modules`，与上述软链失配。

## JDK 策略（base）

- 仅 JDK **8**（Zulu，供 ysoserial 等老反序列化工具）— 由 sdkman 管理，`ENV JAVA_HOME/PATH` 已设，非交互 shell / agent 调用同样生效；fx 变体安装后剔除 JavaFX 产物（反射链不触，省 ~100MB）。
- 单 JDK 是刻意的：反序列化利用链对新 JDK 兼容差；jadx/apktool 经 wrapper 绑定 `/opt/android/jre`（jlink 裁剪 JRE21）运行，与 JDK8 互不污染；ghidra 等需要 JDK 21 的工具不在本镜像。

## 构建

```bash
# 构建上下文统一为 container/
# 0) 先建公共 base
docker build -f container/Dockerfile.base -t ghcr.io/hanc00l/mirrorstrike-container:base container/

# 1) agent
docker build -f container/Dockerfile -t ghcr.io/hanc00l/mirrorstrike-container:latest container/

# 指定 base tag
docker build --build-arg BASE_IMAGE=ghcr.io/hanc00l/mirrorstrike-container:base \
  -f container/Dockerfile -t mirrorstrike-agent:local container/

# tsec 托管版（在主仓执行；脚本会组装 app/、kb/、bin/ 并跑镜像内自检 + 3GB 门禁）
# 镜像定义：container/Dockerfile.tsec-hosted（自足 FROM kali-rolling）
bash deploy/hosted/build-image.sh -t mirrorstrike-agent:local
```

> CI（GitHub Actions，国外网络）可直接构建。**国内本地构建**较慢，需配置代理并预拉基础镜像，例如：
> `docker build --build-arg HTTP_PROXY=http://192.168.52.1:7890 --build-arg HTTPS_PROXY=http://192.168.52.1:7890 ...`（socks5 同端口亦可用）。

## 自动化构建

推送或合并 PR 到 `main`/`master` 分支时（`container/**` 或 workflow 变更触发），GitHub Actions 按 **base → agent** 顺序构建并推送至 `ghcr.io/hanc00l/mirrorstrike-container`：
- `base`（公共层；同仓 PR 发 `base-pr-<num>`，不覆盖 `:base`）
- `latest`（agent，`FROM` 同一次构建的 base）

fork PR 因 `GITHUB_TOKEN` 只读只构建 base、agent job 跳过；tsec-hosted 不在本仓库 CI（由主仓 `deploy/hosted/build-image.sh` 构建）。

## 参考

[Cairn](https://github.com/oritera/Cairn)

## 许可

本项目仅用于合法的安全测试和教育目的。
