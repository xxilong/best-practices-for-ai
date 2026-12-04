# AI 与 Agent 最佳实践

记录和分享我在使用 AI、Agent 等工具过程中积累的最佳实践。内容会随着实践持续补充，不局限于某一个主题。

## 当前内容

| 文件 | 主题 | 说明 |
| --- | --- | --- |
| [multi-agent-practices-v2.html](multi-agent-practices-v2.html) | 多 Agent 协作最佳实践 · 图解版 | 第一篇记录，单文件，可离线打开 |
| [task-prompt-best-practices.md](task-prompt-best-practices.md) | 任务提示词最佳实践 | Markdown 文档，提示词要素、推荐工作流与检查清单 |

### 多 Agent 协作（第一篇）

`multi-agent-practices-v2.html` 是基于 Cursor 做的整理，其它 agent 工具的用法可能略有差别。

这篇文档梳理了多 Agent、多项目、跨仓库协作时的四种机制：

- **Skill**：一本说明书，教当前 agent 怎么做事
- **子 Agent**：派出一个分身，有独立上下文，可并行干活
- **Workflow**：一条流水线，脚本编排多个 agent，最后汇总成一份报告
- **Project**：跨周、跨仓库的项目经理，负责计划和派活

文中还包括：

- 怎么选：按问题判断该用哪种机制
- 怎么配合：组织图与各机制的分工
- 怎么对话：子 agent 之间如何传递消息，如何隔离并行修改
- 具体场景：仓库打包、参考其他仓库、旧分支拣修复、多模块多仓库、Project 分派
- 速查表

## 如何查看

1. 下载或克隆本仓库。
2. 图解页：用浏览器直接打开 `multi-agent-practices-v2.html`。顶部导航可以跳转到各个章节，点击「演示模式」可以一屏一节地放映（`←` `→` 切换，`Esc` 退出）。页面没有外部依赖，断网也能查看。
3. Markdown 文档：直接在 Gitee 页面阅读，或用任意 Markdown 查看器打开。

## 仓库结构

```
best-practices-for-ai/
├── README.md                       # 仓库介绍（本文件）
├── multi-agent-practices-v2.html   # 多 Agent 协作最佳实践 · 图解版
└── task-prompt-best-practices.md   # 任务提示词最佳实践
```

后续新增的记录会按主题放在仓库根目录或单独的子目录中，并在上面的「当前内容」表格里补充索引。
