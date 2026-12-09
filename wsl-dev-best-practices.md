# WSL 开发最佳实践

在 Windows 上用 WSL 写代码时，性能、聊天历史和 Agent 行为，往往取决于「仓库放哪、怎么打开、工具跑在哪一层」。这份文档整理一套可复用的默认策略，重点覆盖：

- 通用 WSL 习惯（文件系统、工具链、Git）
- Cursor 经典 IDE 与 Agents Window 怎么选、怎么协作
- Docker Desktop 与远程 / SSH
- **WSL 下使用 Dev Containers 的推荐路径**（着重）

> 说明：Cursor / Agents Window 对 WSL 的支持仍在演进。文中标了「截至 2026-12」的产品现状；若你本机版本行为不同，以状态栏实际连接方式为准。

---

## 一、一句话默认策略

```text
仓库只放 Linux 文件系统（~/projects/...）
  → 用 Remote-WSL 打开（cursor . / WSL: Connect to WSL）
    → 日常编码：经典 IDE + Agent 面板
    → 需要隔离依赖 / 统一环境：再进 Dev Container
    → 云端并行、多仓编排、集中看 PR：Agents Window
    → 配置落在项目 .cursor/ 与 WSL 的 ~/.cursor/
```

核心原则只有三条：

1. **一层文件系统**：源码在 WSL 的 Linux 盘，不在 `/mnt/c` 或 `C:\`。
2. **一种打开身份**：始终 Remote-WSL（或再叠一层 Dev Container），不要和 `\\wsl$\...` 混开同一仓。
3. **工具跟工作区走**：Git / Node / Python / Docker CLI 在「当前 Remote 环境」里，而不是 Windows PATH 混进来。

---

## 二、环境基线

### 1. 该装什么

| 组件 | 建议 |
| --- | --- |
| WSL | **WSL 2**，保持更新（`wsl --update`）。Docker Desktop 官方要求至少约 2.1.5；Enhanced Container Isolation 需要更新内核（约 WSL 2.6+）。 |
| 发行版 | Ubuntu 等常用发行版即可；一个主力发行版，少开「同仓多发行版」。 |
| Cursor | 装在 **Windows 宿主机**，不要在 WSL 里装 GUI 版 Cursor。 |
| Docker | **Docker Desktop + WSL 2 backend**；在 Settings → Resources → WSL integration 里打开你的发行版。 |
| 资源 | 给 WSL / Docker VM 留够内存；机器吃紧时在 `.wslconfig` 里限制 `memory` / `processors`，避免 `vmmem` 拖死宿主机。 |

### 2. 仓库放哪

| 位置 | 评价 |
| --- | --- |
| `~/projects/my-app`（WSL 家目录） | **推荐**。Linux I/O、inotify、权限都正常。 |
| `/mnt/c/Users/...` 或 `C:\Users\...` | **避免作为主仓**。跨 OS 挂载慢，文件监听常失效，容器 bind mount 更差。 |
| `\\wsl$\Ubuntu\home\...` 从资源管理器打开进 Cursor | **避免作为日常入口**。会变成 Windows `file://` workspace，和 Remote-WSL 的聊天 / 扩展 / Agent 身份拆开。 |

克隆示例：

```bash
mkdir -p ~/projects && cd ~/projects
git clone <repo-url>
cd <repo>
cursor .    # 或 code .
```

### 3. 工具链与 Git

- Node、Python、uv、pnpm、JDK 等装在 **WSL**（或后面的 Dev Container）里。
- 同一仓库只用 **一套 Git**（WSL 里的 `git`），不要一边用 Git for Windows、一边用 Linux git 碰同一工作树。
- 换行用 `.gitattributes` 固化；需要时再配 `core.autocrlf`。团队协作优先显式规则，而不是各人本地默认。
- 密钥用环境变量或密钥管理，不要写进对话、规则文件或 `devcontainer.json` 明文。

### 4. 性能与忽略

- 大目录写进 `.gitignore` / `.cursorignore`（`node_modules`、构建产物、缓存）。
- Remote 窗口里关掉用不到的扩展，减轻扩展宿主压力。
- 文件监听失灵、热更新不触发：先检查是不是在 `/mnt/c` 或从 Windows 侧挂进容器。

---

## 三、Cursor：IDE 与 Agents Window

### 1. 三个界面各自擅长什么

| 界面 | 适合 | 不太适合 |
| --- | --- | --- |
| **经典 IDE + Agent 面板**（`Ctrl+I`） | WSL 日常改代码、调试、扩展、终端紧闭环 | 当多云端 Agent 的总控台 |
| **完整 IDE（Editor）** | 分屏、语言服务、调试器、Remote-WSL 稳定性 | 多仓并行编排 |
| **Agents Window** | 云端 / 并行 Agent、多工作区、diff 与 PR 编排、本机↔云交接 | **截至 2026-12**：新版对 WSL 仍可能不支持或有缺口；扩展 / MCP / 工作区根目录易错 |

两边都受官方支持，可用命令面板在 **Open Agents Window** / **Open IDE** 之间切换。见 [Agents Window 文档](https://cursor.com/docs/agent/agents-window)。

### 2. WSL 项目怎么选（推荐）

| 场景 | 用法 |
| --- | --- |
| 写代码、本地 Agent、查本仓历史 | **始终在 IDE 的 WSL 窗口** |
| 不依赖本机 WSL 的长任务、多 PR、云端跑 | **Agents Window** 或 [cursor.com/agents](https://cursor.com/agents) |
| Agents Window 丢了 WSL 根目录 / Agent 挂起 | 退回 IDE；先让 Editor 里 Remote-WSL 连稳，再决定要不要切 |

**截至 2026-12 的产品现状（员工论坛说明）：** 部分新版 Agents Window **尚未提供 Connect via WSL**，WSL 聊天仍留在编辑器侧存储。这时不要在 Agents Window 里硬找 WSL 历史；在 IDE 的 WSL 窗口用 **Show Chat History**。参见 [论坛讨论](https://forum.cursor.com/t/agents-window-no-connect-via-wsl-option-with-nixos-wsl-and-migration-filed-wsl-chats-under-c-home-nixos/179697)。

### 3. 协作时不要踩的坑

- **同一物理目录，不同打开方式 = 不同 workspace ID** → 聊天历史分裂。固定用 `cursor .` / Connect to WSL。
- 从 IDE「切到 Agents Window」后，有时会落到 Windows 主目录而不是 WSL 项目；Agent 随后无法访问仓库。不稳就别切，或先确认状态栏仍是 `WSL: ...`。
- MCP：跨窗切换后，Agents Window 有可能解析到 **Windows 宿主机** 的 MCP，而不是 WSL。缓解方式：把 MCP 写在**项目** `.cursor/mcp.json`（WSL 工作区里）。
- 规则 / skills：优先项目级 `.cursor/rules/`；用户级文件直接改 WSL 的 `~/.cursor/...`。Customize UI 在 Remote 上曾误写到 `C:\home\...` 一类假路径，以实际打开的文件路径为准。
- AI 请求经 **本机 Windows** 出网；Remote 侧 CPU/内存耗尽也会表现为断连。SSH/WSL 网络问题可参考 Cursor 的 [network troubleshooting](https://docs.grok.com/build/agents-window/help/troubleshooting/network.md)。

### 4. 配置落点速查

| 内容 | 推荐位置 |
| --- | --- |
| 项目规则、团队约定 | 仓库 `.cursor/rules/`、`AGENTS.md` |
| 项目 MCP | 仓库 `.cursor/mcp.json` |
| 个人 skills / 用户规则 | WSL `~/.cursor/`（在已连接 WSL 的窗口里编辑） |
| Dev Container 定义 | 仓库 `.devcontainer/devcontainer.json`（及 Dockerfile） |
| worktree 初始化 | 仓库 `.cursor/worktrees.json`（若使用 Agents worktree） |

---

## 四、WSL 下的 Dev Containers（着重）

目标：Windows 负责 GUI；WSL 负责源码与 Linux 语义；**容器**负责可复现的工具链。推荐链路是：

```text
Windows 上的 Cursor
  → Remote-WSL（打开 ~/projects/repo）
    → Dev Containers: Reopen in Container
      → 在容器内编码 / 跑测试 / 开 Agent
```

官方 Windows 说明见 [Set up Dev Containers on Windows](https://learn.microsoft.com/en-us/windows/dev-environment/docker/dev-containers)；VS Code 侧见 [Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers) 与 [Improve disk performance](https://code.visualstudio.com/remote/advancedcontainers/improve-performance)。Cursor 沿用同一套 Remote / Dev Containers 模型。

### 1. 为什么要「先 WSL，再进容器」

| 做法 | 结果 |
| --- | --- |
| 源码在 WSL → 再 Reopen in Container | Docker 用 Linux 原生 I/O；inotify、权限、安装依赖都正常。**推荐。** |
| 源码在 `C:\` → 直接 Open Folder in Container | 经跨 OS 文件共享，`npm install` / 文件监听明显变慢。 |
| 源码在 WSL，但从 Windows 侧用 `\\wsl$\` 当普通文件夹打开再进容器 | 身份混乱，历史与扩展宿主容易错层。 |

Microsoft / Docker 的共识一句话：**bind mount 的源文件要在 Linux 文件系统上**，不要从 `/mnt/c` 挂进 Linux 容器。Docker Desktop 说明见 [WSL 2 best practices](https://docs.docker.com/desktop/features/wsl/best-practices)。

### 2. 推荐操作步骤

1. Docker Desktop：启用 **Use WSL 2 based engine**；在 **WSL integration** 打开你的发行版。
2. WSL 终端进入仓库：`cd ~/projects/my-app && cursor .`
3. 确认状态栏是 **WSL: &lt;发行版&gt;**，不是普通 Windows 文件夹。
4. 命令面板：**Dev Containers: Reopen in Container**（有 `.devcontainer` 则构建并重连；没有则按向导添加）。
5. 进容器后，终端、语言服务、Agent 命令都应落在容器内。需要回到 WSL 宿主时用 **Reopen Folder Locally**（对 Remote-WSL 场景即回到 WSL 层）。

备选：命令面板 **Dev Containers: Open Folder in Container...**，选 WSL 路径。仍建议路径落在发行版家目录下，而不是 Windows 盘符。

### 3. `devcontainer.json` 实践要点

- **把环境写进仓库**：镜像、特性（Features）、`postCreateCommand`、默认扩展、端口转发，让同事和新机器可复现。
- **不要把密钥写进镜像或 json**：用 `remoteEnv` 引用已有环境变量，或运行时注入。
- **高写入目录用 named volume**，避免只靠 bind mount：

```json
{
  "mounts": [
    "source=${localWorkspaceFolderBasename}-node_modules,target=${containerWorkspaceFolder}/node_modules,type=volume"
  ],
  "postCreateCommand": "sudo chown node node_modules"
}
```

（非 root 用户时按官方示例处理权限；已构建过的容器改完配置后要 **Rebuild Container**。）

- 纯实验、不想污染本地树时，可用 **Clone Repository in Container Volume**：代码落在 Docker volume 里，Windows/macOS 上往往更快，但日常改同一 WSL 工作树时，仍优先「WSL 源码 + Reopen in Container」。
- `forwardPorts` / `appPort` 按服务需要声明；从容器访问宿主机服务时注意 Docker Desktop 的 host 网关地址，不要假设 `localhost` 语义与裸 WSL 完全相同。

### 4. Dev Container 与 Agent / Cursor

- 先保证 **WSL 窗口稳定**，再进容器；扩展宿主未就绪时 Agent 容易超时。
- 项目规则、MCP 尽量放在**仓库内**（会随 workspace 进容器），减少「规则在 Windows、命令在容器」的错层。
- Agents Window 对 Dev Container / WSL 的组合支持弱于经典 IDE。容器内日常 Agent：**优先 IDE**。
- 容器重建会丢掉未写入 volume / 未提交的容器内状态；依赖安装写进 `postCreateCommand` / `postStartCommand`，或 volume，而不是「某次手动装过就算了」。

### 5. 何时用 Dev Container，何时只用 WSL

| 用 Dev Container | 只用 Remote-WSL 即可 |
| --- | --- |
| 团队要锁定 Node/Python/系统库版本 | 个人仓库、工具链简单且已在 WSL 装好 |
| CI 与本地要同一 Dockerfile / 特性集 | 临时脚本、文档仓、轻量改动 |
| 需要隔离数据库、中间件、额外 daemon | 不想承担镜像构建与重建成本 |
| 多项目工具链互相污染 | 单项目、系统包已够用 |

---

## 五、Docker、SSH 与多机

### Docker Desktop + WSL

- 引擎：WSL 2 backend；integration 打开**实际开发用的那个发行版**（以及 Docker 自己的 distro）。
- 在 WSL 里用 `docker` / `docker compose`，确认 `docker context` 指向 Desktop 集成，而不是过期的旧上下文。
- bind mount 示例：在 WSL shell 里用 `docker run -v ~/my-project:/sources ...`，不要 ` -v /mnt/c/Users/...`。
- 内存告警：在 Docker Desktop 或 `.wslconfig` 限制资源；WSL 过旧会导致 Desktop 卡顿、`vmmem` 吃满内存等，优先升级 WSL。

### SSH / 远程机

- Remote-SSH 时，AI 请求仍从**本机**发往 Cursor；远端主要提供文件与终端。本机断网或远端资源耗尽都会表现为 Agent 异常。
- Agents Window 里 Self-Hosted / 机器池按机器分组（约 3.25+）；搜索历史时分清 **This Computer / Cloud / 某台远程机器**。
- WSL 与「自托管云端机器」不是同一概念：前者是本机 Linux 环境，后者是你登记的 runner。不要用错过滤项导致「对话消失」。

### 远程相关发布能力（摘要）

- 约 3.23：可向 SSH / WSL / Dev Container 中的 Agent 投放本机附件（复制到工作区外 uploads）。
- 约 3.27：远端够不着 Cursor 服务时，请求可经本机转发并显示重连。
- 具体以你安装版本的 release notes 为准。

---

## 六、推荐工作流（串起来）

### 日常单仓

1. Windows Terminal → WSL → `cd ~/projects/app && cursor .`
2. 状态栏确认 `WSL: ...`
3. 需要隔离环境 → **Reopen in Container**
4. `Ctrl+I` 开 Agent；规则走仓库 `.cursor/`
5. 提交、推送仍在当前 Remote 终端里用 Linux `git`

### 需要并行或云端时

1. 本机 WSL / 容器里把可合并的小改做完，或把任务边界写清
2. 打开 **Agents Window**（或网页 Agents）跑不绑本机 WSL 的长任务
3. 回 IDE 审查、跑测试、处理冲突
4. 不在 Agents Window 里假设能看到全部 WSL 历史

### 换机器或重装后

1. 仍用同一打开方式（Remote-WSL），避免路径与创建时间变化导致 IDE 侧栏历史对不上
2. 侧栏空了先 **Show Chat History** / 搜标题；索引丢了，transcript 可能仍在磁盘（阅读用，不能一键导回侧栏）
3. 远端扩展宿主异常时，可按社区建议清理对应 `~/.cursor-server` 后重连（先备份再删）

---

## 七、常见问题速查

| 现象 | 先查什么 |
| --- | --- |
| Agent / 终端特别慢，热更新不触发 | 仓库是否在 `/mnt/c`？是否从 Windows 盘 bind 进容器？ |
| 同一仓聊天「丢了一半」 | 是否混用了 Remote-WSL 与 `\\wsl$\`？ |
| Agents Window 里没有 WSL 项目 / 没有 Connect WSL | 当前版本是否尚未支持；改回 IDE + Show Chat History |
| 切到 Agents Window 后根目录变成 `C:\Users\...` | 工作区上下文丢失；回 IDE，确认 WSL 连接后再说 |
| MCP 在 IDE 正常、Agents Window 失效 | 是否读到了 Windows 侧配置？改为项目级 `mcp.json` |
| Customize 新建规则跑到 `C:\home\...` | 在 WSL 窗口直接编辑 `~/.cursor`；删掉 Windows 侧误创建目录 |
| Dev Container 里 `npm i` 很慢 | 源码是否在 WSL；`node_modules` 是否改用 named volume |
| Docker 命令在 WSL 里失败 | Desktop 是否启动；WSL integration 是否打开该发行版 |
| SSH 下 Agent 偶发断 | 本机网络、远端 CPU/内存、SSH keepalive、整窗重启 Cursor |

---

## 八、发出前 / 开工前检查清单

### 环境

- [ ] WSL 2，且已 `wsl --update`
- [ ] 仓库在 `~/...`，不在 `/mnt/c/...`
- [ ] Cursor 从 WSL 用 `cursor .` 或 Connect to WSL 打开
- [ ] 状态栏显示 `WSL: ...`（进容器后则为容器上下文）

### Docker / Dev Container

- [ ] Docker Desktop 使用 WSL 2 engine，并 integration 了当前发行版
- [ ] 进容器前先处于 Remote-WSL，再 **Reopen in Container**
- [ ] 高写入目录（如 `node_modules`）已考虑 named volume
- [ ] 密钥未写进镜像 / `devcontainer.json`

### Cursor / Agent

- [ ] 日常 Agent 在 IDE；云端并行才用 Agents Window
- [ ] 项目规则与 MCP 在仓库 `.cursor/` 下
- [ ] 未混用 `\\wsl$\` 打开同一仓
- [ ] `.cursorignore` 覆盖了沉重目录

---

## 九、参考链接

- [Cursor Agents Window](https://cursor.com/docs/agent/agents-window)
- [Cursor network troubleshooting](https://docs.grok.com/build/agents-window/help/troubleshooting/network.md)
- [Microsoft: Dev Containers on Windows](https://learn.microsoft.com/en-us/windows/dev-environment/docker/dev-containers)
- [VS Code: Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers)
- [VS Code: Improve Dev Container disk performance](https://code.visualstudio.com/remote/advancedcontainers/improve-performance)
- [Docker Desktop: WSL 2 best practices](https://docs.docker.com/desktop/features/wsl/best-practices)
- 论坛： [WSL 聊天历史分裂](https://forum.cursor.com/t/chat-history-fragmented-under-wsl-multiple-workspace-ids-for-the-same-physical-folder/163456)、[Agents Window 与 WSL 上下文](https://forum.cursor.com/t/wsl-workspace-context-lost-when-switching-to-agents-window-still-present-in-3-1/157640)、[新版 Agents Window 与 WSL](https://forum.cursor.com/t/agents-window-no-connect-via-wsl-option-with-nixos-wsl-and-migration-filed-wsl-chats-under-c-home-nixos/179697)

---

## 十、和本仓库其他文档的关系

- 多 Agent 怎么选机制：见 [multi-agent-practices.html](multi-agent-practices.html)
- 任务提示词怎么写：见 [task-prompt-best-practices.md](task-prompt-best-practices.md)
- 本文只回答：**在 WSL（以及 WSL + Dev Container）这条路上，环境与 Cursor 界面怎么摆，才少踩坑。**
