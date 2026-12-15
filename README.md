# AI 与 Agent 最佳实践

记录和分享我在使用 AI、Agent 等工具过程中积累的最佳实践。内容会随着实践持续补充，不局限于某一个主题。

## 当前内容

| 文件 | 主题 | 格式 | 简介 |
| --- | --- | --- | --- |
| [how-to-turn-ideas-into-ai-agents.html](how-to-turn-ideas-into-ai-agents.html) | 如何把想法变成 AI Agent | 单文件 HTML，可离线打开 | 从一个想法到生产环境的 5 个阶段、13 个步骤（Anthropic 工程师实践的中文译文）；原文：<https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents> |
| [multi-agent-practices.html](multi-agent-practices.html) | 多 Agent 协作 | 单文件 HTML，可离线打开 | Skill、子 Agent、Workflow、Project 四种机制怎么选、怎么配合，附典型场景与速查表（基于 Cursor） |
| [task-prompt-best-practices.md](task-prompt-best-practices.md) | 任务提示词 | Markdown | 提示词五要素、写法对比、用 agent 补全与纠错、检查清单 |
| [wsl-dev-best-practices.md](wsl-dev-best-practices.md) | WSL 开发 | Markdown | WSL 打开方式、Cursor IDE / Agents Window 协作、Docker / SSH，以及 WSL 下 Dev Containers 推荐路径 |
| [ai-coding-subscription-best-practices.md](ai-coding-subscription-best-practices.md) | AI 编程订阅与选型 | Markdown | 预算约 $20/月内的订阅平台、API 网关、IDE/CLI 与多角色 Agent 选型，以及中国大陆直连的混合方案 |

## 如何查看

- 文档目录：<https://xxilong.github.io/best-practices-for-ai/>（GitHub Pages 的 `index.html`）。
- HTML 在线版：
  - <https://xxilong.github.io/best-practices-for-ai/how-to-turn-ideas-into-ai-agents.html>
  - <https://xxilong.github.io/best-practices-for-ai/multi-agent-practices.html>（可直接以网页形式打开；支持「演示模式」：`←` `→` 切换，`Esc` 退出）
- HTML 本地版：下载或克隆本仓库后，用浏览器直接打开。页面无外部依赖，断网可看。
- Markdown 预览：目录页会进入 `preview.html#文件名.md` 渲染阅读（用 hash 传参，避免 `serve` 去掉 `.html` 时丢掉查询串）；源文件仍是 `.md`。也可在 GitHub / Gitee 页面直接阅读。
- 本地预览 Markdown：不要用 `file://` 直接双击（浏览器会拦本地 fetch）。在仓库根目录启动静态服务后再打开，例如 `npx --yes serve .`，再从目录页点进预览。

## 仓库结构

```
best-practices-for-ai/
├── README.md                       # 仓库介绍（本文件）
├── index.html                      # 文档目录（GitHub Pages 入口）
├── preview.html                    # Markdown 预览页
├── assets/marked.min.js            # 预览用 Markdown 渲染库
├── how-to-turn-ideas-into-ai-agents.html  # 如何把想法变成 AI Agent（译文）
├── multi-agent-practices.html      # 多 Agent 协作
├── task-prompt-best-practices.md   # 任务提示词
├── wsl-dev-best-practices.md       # WSL 开发（含 Dev Containers）
└── ai-coding-subscription-best-practices.md  # AI 编程订阅与选型
```

后续新增的记录按主题放在仓库根目录或单独的子目录中，并在「当前内容」表格与 `index.html` 里补充索引。
