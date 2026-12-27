# Docker 镜像构建方案

## 1. 目标与组成

本仓库提供 MirrorStrike 任务容器镜像，面向渗透测试、CTF、代码审计与 Pwn 场景：

- **base**（`container/Dockerfile.base`）：Kali 工具面、pinned 资产、Android 栈、JDK8、Node 24/pnpm、Playwright 浏览器层与运行占位目录。
- **agent**（`container/Dockerfile`，`FROM base`）：base + qemu-user/-static + libc6-dbg + semgrep + pi-coding-agent。
- **tsec-hosted**（`container/Dockerfile.tsec-hosted`）：自足 `FROM kali-rolling` 的 all-in-one 托管镜像，内置 PostgreSQL、Redis、tini、调度器与知识库。
- `container/sextant-bootstrap`：独立的 DSH/Sextant 引导脚本，不参与镜像构建。

## 2. 仓库结构

```
.
├── container/
│   ├── Dockerfile.base
│   ├── Dockerfile
│   ├── Dockerfile.tsec-hosted
│   └── sextant-bootstrap
├── docs/
│   └── docker-build-plan.md
├── .github/workflows/docker-build.yml
├── AGENTS.md
└── README.md
```

## 3. 构建拓扑

```
base ──> agent
tsec-hosted（独立 FROM kali-rolling）
```

- CI 先构建并推送 `:base`，再以 `BASE_IMAGE` 指向本次 base 构建 agent。
- 同仓 PR 的 base 使用 `:base-pr-<num>`；fork PR 只构建 base。
- tsec-hosted 不在本仓库 CI 构建，由 mirrorstrike 的 `deploy/hosted/build-image.sh` 构建并导出。

## 4. 组件与差异矩阵

| 组件 | base | agent | tsec-hosted |
| --- | --- | --- | --- |
| Kali 渗透/CTF/Pwn/逆向 apt 工具面 | ✅ | ✅ 继承 | ✅ 超集（无 qemu/libc6-dbg） |
| pinned 资产（chisel/grpcurl/httpx/jwt_tool/php_filter_chain_generator/jadx/apktool/capa/capa-rules/JDK21/Node24） | ✅ | ✅ 继承 | ✅ 同源同值 |
| qemu-user / qemu-user-static / libc6-dbg | ❌ | ✅ | ❌ |
| semgrep | ❌ | ✅（pip `--user`） | ❌ |
| pi-coding-agent + MCP SDK | ❌ | ✅ 1.12.0 | ✅ 1.12.0 |
| Playwright 浏览器层（chromium + npm 包） | ✅（`WITH_PLAYWRIGHT` 门控） | ✅ 继承 | ✅（`WITH_PLAYWRIGHT` 门控） |
| PostgreSQL / Redis server / tini | ❌ | ❌ | ✅ |
| 系统字体/预装字典 | 无预装 | 无预装 | 无预装 |
| 入口 | `CMD ["/bin/bash"]` | `CMD ["/bin/bash"]` | `tini + entrypoint.sh` |

## 5. 公共基线

- **apt 源**：固定 `kali.download`，避免默认源重定向到失效镜像。
- **零 GitHub 下载**：只允许 URL+SHA256 固定的 pinned 资产；capa-rules 使用 capa v9.4.0 子模块 commit 的 tarball + SHA256。nuclei 模板指向 `/opt/kb/kb-resource/nuclei-templates`。
- **Node**：base 使用 pinned Node 24.9.0（覆盖 pi 的 `>=22.19`），并预置 corepack + pnpm 12.16.1 / 11.28.5。全局 npm 安装统一走 `/opt/node24/bin/npm`。
- **Java**：交互 Java 仅 JDK 8（SDKMAN Zulu）；jadx/apktool 通过 wrapper 使用 jlink 裁剪的 JRE21。ghidra 等 JDK21 逆向工具由 mirrorstrike `deploy/reverse-static` 专用镜像承载。
- **浏览器**：系统 Chromium（`/usr/bin/chromium`）+ playwright + `@playwright/mcp` + `@playwright/cli`；`playwright-cli` wrapper 使用 `/opt/playwright-cli/.playwright/cli.config.json`。
- **Pwn 分析**：`seccomp-tools` 1.7.1（Ruby gem，安装层内编译并清理 `ruby-dev`）。
- **工具门控**：`WITH_EXPLOITDB=1`、`WITH_KUBECTL=1`、`WITH_CLOUD=0`、`WITH_PLAYWRIGHT=1` 为默认值。
- **字典**：不预装系统字典；由平台 `skills/dicts` 技能承担。

## 6. 运行时挂载

| 路径 | 用途 |
| --- | --- |
| `/opt/tools` | 工具发布根（agent 为只读挂载；tsec-hosted 为镜像内 `deepstrike-kit`） |
| `/opt/kb` | 知识库与 nuclei 模板（agent 为只读挂载；tsec-hosted 为最小化语料 + 现场索引） |
| `/opt/workspace` | 任务工作区（平台按任务挂载） |
| `/opt/traffic` | 流量存档（平台写入） |
| `/opt/mirrorstrike/pi-agent` | pi 执行器共享层（agent 只读挂载；tsec-hosted 随 `app/` 预置） |
| `/opt/mirrorstrike/skills` | 平台技能（含 `skills/dicts`） |
| `/opt/mirrorstrike/bin` | 平台二进制 |
| `/opt/mirrorstrike/prompts` | 平台提示词 |
| `<任务工作区>` | `/opt/workspace/projects/<pid>/tasks/<tid>`，`dicts/` 为平台字典只读别名 |
| `/workspace/project` | interactive 任务项目根 |

tsec-hosted 的 `/opt/mirrorstrike`、`/opt/kb` 随镜像提供；`/opt/workspace`、`/opt/traffic` 仍运行时注入。

## 7. 构建

```bash
# 构建上下文统一为 container/
docker build -f container/Dockerfile.base -t ghcr.io/hanc00l/mirrorstrike-container:base container/
docker build -f container/Dockerfile -t ghcr.io/hanc00l/mirrorstrike-container:latest container/

# 指定 base
docker build --build-arg BASE_IMAGE=ghcr.io/hanc00l/mirrorstrike-container:base \
  -f container/Dockerfile -t mirrorstrike-agent:local container/

# tsec-hosted（在 mirrorstrike 仓库执行；组装 app/、kb/、bin/，跑镜像自检和 3GB 压缩门禁）
bash deploy/hosted/build-image.sh -t mirrorstrike-agent:local
```

国内构建可通过 `--build-arg HTTP_PROXY=... --build-arg HTTPS_PROXY=...` 传递代理。

## 8. CI

`.github/workflows/docker-build.yml` 在推送/合并到 `main`/`master` 时触发：

- 构建并推送 `base`（同仓 PR 为 `:base-pr-<num>`）。
- 构建并推送 agent（`:latest` 与提交标签），通过 `BASE_IMAGE` 使用同次 base。
- fork PR 只构建 base。
- tsec-hosted 由 mirrorstrike 仓库单独构建。

## 9. 当前实现说明

- tsec-hosted 保持独立 `FROM kali-rolling`，尚未改为 `FROM :base`；其 Node 使用 Kali apt 版本，pi-coding-agent 要求 `>=22.19`。agent 使用 base 的 pinned Node 24.9。
- base 与 agent 不安装 PostgreSQL/Redis server、tini；这些由平台侧提供。
- 所有镜像构建期均会校验资产哈希；失败即终止。
