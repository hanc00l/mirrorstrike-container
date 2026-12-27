# mirrorstrike-container

MirrorStrike Docker 容器环境，基于 Kali Linux 构建，面向 **渗透测试 / CTF / 代码审计 / Pwn** 四类任务场景：**AI 执行器仅 pi-coding-agent**、**无 metasploit**、**零 GitHub 下载工具**（仅允许 URL+SHA256 锁定的 pinned 资产，集中定义在 `container/Dockerfile.base`；capa-rules 已固定为 tarball+SHA256）、**交互单 JDK8**（jadx/apktool 等需新 JVM 的工具经 wrapper 绑定独立 JVM 隔离），重量级自研/敏感工具与 nuclei 模板在 agent 版经运行时挂载（`/opt/tools`、`/opt/kb` 等）提供、在 tsec-hosted 随镜像预置。

## 项目结构

```
.
├── container/
│   ├── Dockerfile.base            # 公共 base：apt 工具面 + pinned 资产 + Android 栈 + JDK8 + Node24/pnpm
│   ├── Dockerfile                 # agent 执行镜像（FROM base）：qemu/libc6-dbg + semgrep + pi-coding-agent
│   ├── Dockerfile.tsec-hosted     # tsecbench 托管 all-in-one（自足 FROM kali-rolling）
│   └── sextant-bootstrap          # 独立引导脚本（不参与镜像构建）
├── docs/
│   └── docker-build-plan.md       # 镜像构建方案、挂载契约与环境说明
├── .github/
│   └── workflows/
│       └── docker-build.yml       # base → agent 串联构建（BASE_IMAGE 传递）
├── AGENTS.md
└── README.md
```

## 镜像变体

- **公共 base**（`container/Dockerfile.base`）：Kali 渗透/CTF/Pwn/逆向 apt 工具面（**不含** qemu 系，由 agent 变体补）、pinned 资产（chisel/grpcurl/httpx/jwt_tool/php_filter_chain_generator/jadx/apktool/capa/capa-rules/Temurin JDK21，URL+SHA256）、Android 栈 `/opt/android` + capa `/opt/capa`、JDK8、pinned Node 24.9 + corepack/双版本 pnpm、kali 用户 + sudo、nmap 入口修复、nuclei 离线配置、`/opt/*` 占位。**pinned 版本与 SHA256 只在此文件定义**。
- **agent**（`container/Dockerfile`，`FROM base`）：在 base 上只追加 qemu-user/-static + libc6-dbg（跨架构 Pwn）、semgrep（代码审计）、pi-coding-agent 1.12.0（版本断言）；无 ENTRYPOINT。
- **tsec 托管版**（`container/Dockerfile.tsec-hosted`，唯一最终版，自足 `FROM kali-rolling`）：all-in-one 托管仿真（内置 PG/Redis server、tini、调度器）。
  - 体积收敛：去 qemu-user/-static、`libc6-dbg`、semgrep、chisel-common-binaries；JDK8 安装后剔除 JavaFX。
  - nmap 入口修复：`setcap` 削掉 `cap_net_admin`，`/usr/local/bin/nmap` 对非 root 强制 `--unprivileged`。
  - 零预装系统字典：字典由平台 `skills/dicts` 技能承担，镜像只带工具本体。
  - 门控：`WITH_KUBECTL=1` 默认开；`WITH_CLOUD=0` 默认关（awscli/trivy）；`WITH_PLAYWRIGHT=1` 默认开。
  - 构建统一走 mirrorstrike `deploy/hosted/build-image.sh`（导出 + **3GB 压缩门禁**）。

## 任务场景与工具

- **渗透测试**: nmap, masscan, httpx, nuclei, naabu, sqlmap, gobuster, ffuf, feroxbuster, katana, arjun, sstimap, wpscan, netexec, certipy, krb5-user(kinit), smbmap, responder, coercer, bloodyad, enum4linux-ng, evil-winrm, impacket, smbclient, hydra, john, proxychains4, sshpass, chisel, whatweb, wafw00f, searchsploit（exploitdb）, grpcurl, 数据库客户端（mysql/psql/redis-cli）, kubectl（fscan、gsl5-cli、mdut-cli、ysoserial、JNDIExploit、suo5、frp 等经 `/opt/tools` 挂载提供）
- **CTF**: pwntools, ROPgadget, ropper, one_gadget, pycryptodome, pycryptodomex, z3-solver, binwalk, foremost, steghide, exiftool, hashid, fcrackzip, scapy, unicorn, gmpy2
- **Java 反序列化 / JWT / PHP 利用链**: jwt_tool, phpggc, php_filter_chain_generator, ysoserial/JNDIExploit（kit 或 `/opt/tools`）
- **代码审计**: semgrep（`~/.local/bin`）, gitleaks, nuclei
- **Pwn / 逆向**: gdb + gdb-multiarch + gdbserver, strace, radare2, yara, patchelf, qemu-user / qemu-user-static, ROPgadget, ropper, seccomp-tools, one_gadget, upx-ucl, nasm, gcc-multilib/g++-multilib, libc6-dbg, jadx, apktool, capa（jadx 1.5.6 / apktool 3.0.2 / capa v9.4.0 + jlink 裁剪 JRE21；完整版落 `/opt/android`、`/opt/capa`，tsec-hosted 落 `/opt/tools/android`、`/opt/tools/capa`；ghidra 等正式逆向管线由 mirrorstrike `deploy/reverse-static` 专用镜像经 `run_reverse_tool` 承载）
- **AI 代理**: 仅 `@earendil-works/pi-coding-agent`（+ `@modelcontextprotocol/sdk` 解析兜底）
- **浏览器自动化**: playwright + @playwright/mcp + `@playwright/cli`（`playwright-cli` agent CLI）+ wrapper（两镜像同：浏览器走 apt chromium 固定 `/usr/bin/chromium`，无头；`PWTEST_CLI_GLOBAL_CONFIG=/opt/playwright-cli`；平台 `mcp/mcp.json` 以 `--executable-path` 接线；有头场景用 `xvfb-run` 兜底）

## 预装工具清单（两镜像对照）

> `✅`=预装，`❌`=不预装（有意排除与原因见下节），括注差异形态。两镜像均**零预装系统字典**（平台 `skills/dicts` 技能承担）。

| 用途 | 工具或命令 | Dockerfile（完整版） | Dockerfile.tsec-hosted（tsec 托管版） |
| --- | --- | --- | --- |
| 端口与服务发现 | `nmap`、`masscan`、`naabu`、`arping` | ✅ | ✅ |
| Web 扫描与 HTTP 探测 | `nuclei`、`sqlmap`、`gobuster`、`ffuf`、`feroxbuster`、`katana`、`httpx`、`arjun`、`sstimap`、`wpscan` | ✅ | ✅ |
| 域与 Windows 枚举、利用 | `netexec`、`certipy`（certipy-ad）、`krb5-user`、`smbmap`、`responder`、`enum4linux-ng`、`bloodyad`、`coercer`、`impacket`、`evil-winrm`、`smbclient`、`ldapsearch`、`ldap3`、`pyspnego` | ✅ | ✅ |
| 口令与凭据 | `hydra`、`john`、`hashid`、`fcrackzip`、`gitleaks` | ✅ | ✅ |
| 连接与隧道 | `nc`、`ncat`、`socat`、`sshpass`、`proxychains4`、`chisel`、`rlwrap`、`tmux`、`openssh-client` | ✅（chisel=pinned 单架构 amd64 deb） | ✅（同左） |
| 集群运维 | `kubectl` | ✅（`WITH_KUBECTL=1` 默认开） | ✅（同左） |
| Pwn 与二进制分析 | `gdb`、`gdb-multiarch`、`gdbserver`、`radare2`、`binutils`、`xxd`、`ltrace`、`strace`、`patchelf`、`qemu-user`/`qemu-user-static`、`gcc`、`make`、`checksec`、`ropper`、`seccomp-tools`、`upx-ucl`、`nasm`、`gcc-multilib`/`g++-multilib`、`libc6-dbg`、`libc6-dev` | ✅（qemu 系 + libc6-dbg 保留） | ✅（qemu-user/-static、`libc6-dbg` ❌ 有意排除；`libc6-dev`/`make`/`checksec` ✅） |
| 逆向（Android / 恶意样本） | `jadx`、`apktool`、`adb`、`apksigner`、`aapt`/`aapt2`、`zipalign`、`capa`、`yara` | ✅（jadx/apktool pinned + jlink 裁剪 JRE21 落 `/opt/android`；capa v9.4.0 落 `/opt/capa`） | ✅（同版 pinned，落 `/opt/tools/android`、`/opt/tools/capa`） |
| Java 反序列化 / JWT / PHP 利用链 | `ysoserial`、`jndi-injection-exploit`、`jwt_tool`、`phpggc`、`php_filter_chain_generator` | `ysoserial` 独立 `/opt/tools` 可选，不属于 kit；jwt_tool/phpggc/php_filter_chain_generator 预装 | 不随当前 ZIP/hosted 分发独立 ysoserial；JNDIExploit 由 kit 提供；jwt_tool/phpggc/php_filter_chain_generator 预装 |
| 取证与隐写 | `binwalk`、`foremost`、`steghide`、`exiftool`、`unzip`、`zip`、`7z`、`unrar-free`、`xz`、`dexdump`、`zbar-tools`、`qpdf`、`poppler-utils`、`lsof`、`tree`、`time`、`net-tools`、`openvpn`、`inetutils-telnet` | ✅ | ✅ |
| 抓包与 DNS 枚举 | `tshark`、`tcpdump`、`dnsutils`、`dnsrecon`、`whois` | ✅ | ✅ |
| 文件搜索与数据处理 | `rg`、`fd`、`jq`、`yq`、`file`、`bc`、`sqlite3` | ✅ | ✅ |
| OCR 与 WAF 指纹 | `tesseract`(+chi-sim)、`wafw00f`、`whatweb` | ✅ | ✅ |
| CVE 检索与 gRPC 探测 | `searchsploit`（exploitdb）、`grpcurl` | ✅（`WITH_EXPLOITDB=1` 默认开；grpcurl pinned deb） | ✅（同左） |
| 浏览器自动化 | `chromium`、`xvfb`、`playwright`、`@playwright/mcp`、`@playwright/cli`、`playwright-cli` | ✅（`WITH_PLAYWRIGHT=1` 默认开；`playwright-cli` = `@playwright/cli` wrapper，固定系统 Chromium） | ✅（同左） |
| 代码审计 SAST | `semgrep` | ✅（pip `--user`，`~/.local/bin`） | ❌（有意排除） |
| 语言与常用库 | Python 3（`pwntools`、`ROPgadget`、`z3`、`pycryptodome`、`requests`、`bs4`、`paramiko`）、Node.js + npm、Ruby、Java JDK 8（sdkman zulu） | ✅ | ✅（JDK8 剔除 JavaFX） |
| Python 扩展库 | `numpy`、`sympy`、`Pillow`、`lxml`、`PyJWT`、`pymongo`、`psycopg2`、`pymysql`、`pg8000`、`scapy`、`aiohttp`、`websockets`、`grpcio`、`unicorn`、`lief`、`androguard`、`keystone-engine`、`gmpy2`、`flask`、`itsdangerous`、`pydash`、`yaml`、`termcolor`、`ratelimit`、`pycryptodomex`、`php-cli`、`php-xml`、`php-mbstring` | ✅（pg8000/pycryptodomex 走 pip） | ✅（同左） |
| 数据库客户端 | `mysql`、`psql`、`redis-cli` | ✅（客户端直装，无 server 端组件） | ✅（随 postgresql/redis-server 带入） |
| 服务端与常驻 | `postgresql`、`redis-server`、`tini` | ❌（平台侧提供；无 ENTRYPOINT） | ✅（all-in-one，ENTRYPOINT=tini） |
| 基础命令行 | `git`、`curl`、`wget`、`sudo`、`less`、`vim-tiny`、`psmisc` | ✅ | ✅（`psmisc` ❌） |

### 有意排除（缺失即预期）

**两镜像共同**：
- **一切预装系统字典**（seclists/dirb/wordlists(rockyou)/PasswordDic）：由平台 `skills/dicts` 技能承担；`dnsrecon` 字典部分移除，DNS 枚举工具本体保留。
- **metasploit / hashcat / nikto / dirsearch**：显式最小清单；web 面由 nmap+sqlmap+gobuster/ffuf/feroxbuster+nuclei 覆盖，口令由 john 覆盖（无 GPU）。
- **ghidra / pwndbg / dalfox / cloudfox / kerbrute / nuclei-templates 等**：零 GitHub 下载约定；ghidra 类 JDK21 逆向管线走 `deploy/reverse-static` 专用镜像 `run_reverse_tool`。
- **docker CLI / docker.sock**：agent 本就运行在任务容器内。

**完整版独有不装**：
- **postgresql / redis-server / tini**：PG/Redis 由平台侧提供；数据库客户端完整直装。
- **nikto / dirsearch**：web 面覆盖足够。

**tsec-hosted 独有不装**：
- **qemu-user / qemu-user-static / libc6-dbg**：跨架构 PWN/仿真不做；agent 保留。
- **chisel-common-binaries**：换 pinned 单架构 amd64 deb。
- **semgrep**：tsec 托管场景不含代码审计管线。
- **JavaFX 产物**：JDK8 安装后剔除。

**当前实现说明**：tsec-hosted 仍独立 `FROM kali-rolling`（不合用 `Dockerfile.base`）；其 Node 使用 Kali apt 版本，pi-coding-agent 版本要求 `>=22.19`。agent 使用 base 的 pinned Node 24.9。

## 关键约定（修改 Dockerfile 必读）

- **运行时挂载点**: 完整版的 `/opt/tools`、`/opt/kb`、`/opt/workspace`、`/opt/traffic` 由平台运行时 `-v` 挂载（kb/tools 只读）；这些目录仅建占位目录并 chown 给 kali，不可往里装工具。tsec-hosted 例外：`/opt/tools`、`/opt/kb` 为构建期 COPY 的同一 `deepstrike-kit.zip` 安装内容与最小化语料，`/opt/workspace`、`/opt/traffic` 仍运行时注入。
- **零 GitHub 下载（pinned 资产集中在 base，两镜像同源）**: 除 URL+SHA256 锁定的 pinned 资产（chisel/grpcurl/httpx/jwt_tool/php_filter_chain_generator/jadx/apktool/capa/capa-rules/Temurin JDK21，升级须同步更新哈希；**定义只在 `Dockerfile.base`**）外，构建期禁止任何 GitHub release / git clone 依赖（dalfox/cloudfox/kerbrute/trivy/ysoserial/jdwp-shellifier/pwndbg/nuclei-templates 均不在镜像内）；nuclei 模板指向挂载路径 `/opt/kb/kb-resource/nuclei-templates`（`NUCLEI_TEMPLATES_DIR` + `~/.config/nuclei/config.yaml`，禁联网更新），capa 规则随镜像同禁联网更新（完整版 `/opt/capa/rules`、tsec-hosted `/opt/tools/capa/rules`）。
- **JDK 策略**: 交互 java 仅 JDK 8（sdkman `current`，`ENV JAVA_HOME/PATH` 让非交互 shell 生效）；jadx/apktool 在 base 统一 pinned 1.5.6 / 3.0.2 + jlink 裁剪 JRE21，wrapper 显式指向（完整版 `/opt/android/jre`、tsec-hosted `/opt/tools/android/jre`——`/opt/tools` 在完整版为运行时 :ro 挂载点，故另择 `/opt/android`），与 JDK8 互不污染；Kali apt 版 jadx/apktool 及其传递带入的 JVM25 依赖链已在完整版移除。ghidra 等 JDK21 工具不在本镜像。
- **sudo 免密**: 运行用户 kali(uid 1000) 带 `NOPASSWD:ALL` sudo——平台高安全档以镜像默认用户运行，低权限工具链依赖 sudo 提权。
- **npm 全局安装**: 一律用 `/opt/node24/bin/npm` 绝对路径。sudo 的 `secure_path=/usr/sbin:/usr/bin:/sbin:/bin` 不含 `/usr/local/bin`，裸 `sudo npm` 会命中 apt 版并装到 `/usr/local/lib/node_modules`，与非 sudo 的 `npm root -g`（`/opt/node24/lib/node_modules`）失配，导致 `/opt/mirrorstrike/node_modules` 软链指向空目录、pi 扩展 ESM 裸导入 `ERR_MODULE_NOT_FOUND`。base 构建期断言 `npm root -g`，agent 构建期断言软链目标内含 `@earendil-works/pi-coding-agent` 与 `@modelcontextprotocol/sdk`。
- **无 server 端组件（完整版）**: 不装 postgresql/redis-server/tini 等；PG/Redis 由平台侧提供。平台 Worker 以 `docker run --init --entrypoint tail … -f /dev/null` 拉起容器，生命周期随 Agent 期望；容器内 tmux/nohup/本地监听不保证跨 Agent 存活。tsec-hosted 是 all-in-one 例外，内置 PG/Redis/tini。
- **无 ENTRYPOINT（完整版）**: 完整版只留 `CMD ["/bin/bash"]`，平台 Worker 统一覆盖 entrypoint、经 `docker exec` 拉起 Agent；tsec-hosted 使用 `tini + entrypoint.sh` 启动内置服务与调度器。
- **apt 源**: 固定到 `kali.download`，避免默认 `http.kali.org` 重定向到失效 mirror（neusoft）；CI 与本地都受益。
- **pi 执行器依赖**: `@earendil-works/pi-coding-agent`（`PI_VERSION=1.12.0`，构建期断言实际安装版本防 npm latest 漂移）与 `@modelcontextprotocol/sdk` 随镜像全局安装；`/opt/mirrorstrike/node_modules` 软链到 `/opt/node24/lib/node_modules`（构建期断言两个包存在），供 pi 扩展（完整版运行时位于宿主机挂载的 `/opt/mirrorstrike/pi-agent`、可能不含 node_modules；tsec-hosted 随 `app/` 预置）做 ESM 裸导入解析。**Node 基线 >= 24.9（pinned 24.9.0 tarball，构建期断言；pi 的 >=22.19 被覆盖）**。
- **pi 挂载点**: `/opt/mirrorstrike/pi-agent` 为只读共享层（extensions/CLAUDE.md 等）；平台 Worker 的 Agent 会话根在任务工作区 `.mirrorstrike/pi-agents`（随任务目录整删），不再挂载独立的全局 `pi-agent/agents` 会话卷（共享层只读挂载内历史 `agents/` 即使存在也仅只读）。tsec 托管调度器（entrypoint 直驱 guard.py）例外使用镜像内 `/opt/mirrorstrike/pi-agent/agents` 作为可写会话层，两者不要混用。Dockerfile 仅建占位目录，不可向其中安装工具。
- **WORKDIR 中立**: 镜像默认 `WORKDIR /opt/mirrorstrike`，仅影响 `docker run/exec` 的默认 shell 位置；Agent 进程 cwd 由 wrapper 设置为 pi-agent，修改 WORKDIR 不影响执行器。

## 自动化构建

推送或合并 PR 到 `main`/`master` 分支时，GitHub Actions 自动构建并推送镜像至 `ghcr.io/hanc00l/mirrorstrike-container`（`container/**` 或 workflow 变更触发）：
- 先建 `base`（`Dockerfile.base`）并推送 `:base`（同仓 PR 为 `:base-pr-<num>`，不污染 `:base`）
- 再由 agent job 消费同一 base（`--build-arg BASE_IMAGE=…`）：`:latest`（agent）
- fork PR：`GITHUB_TOKEN` 只读，base 只构建不推送、agent job 跳过
- tsec-hosted 不在本仓库 CI（由 mirrorstrike `deploy/hosted/build-image.sh` 构建）

## 参考

[Cairn](https://github.com/oritera/Cairn)
