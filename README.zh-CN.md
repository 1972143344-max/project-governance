# Project Governance

[English](./README.md)

这是一个面向 Codex 的技能仓库，用于在长周期项目里初始化、接管、维护和重入项目级治理体系。

## 仓库内容

- `SKILL.md`：治理工作流约束
- `agents/openai.yaml`：技能入口元数据
- `assets/`：治理、context、task、summary 相关模板
- `references/governance-workflow.md`：工作流参考
- `references/acceptance-scenarios.md`：验证场景

## 适用场景

当项目需要稳定处理以下问题时，可以使用这个技能：

- authority 路由
- 治理文档初始化与接管
- task record 与 audit 同步
- route-first 阅读与渐进式披露
- 在压缩、暂停、切会话、交接后继续维护 context / recovery
- 为 docs、review、probe、implementation、结构性维护轮次选择合适 lane

这个技能围绕几条稳定原则组织：

- 仓库文档仍然是项目真相来源
- `AGENTS.md` 负责持久协作规则
- skill 提供的是工作流、路由和维护方法
- 先 route，再只展开到最小必要材料
- 当一轮工作改变未来阅读行为时，同步治理、task、recovery 面

## 安装

把本仓库目录复制到 Codex 的 skills 目录下，并命名为 `project-governance`。

目录结构应为：

```text
<CODEX_HOME>/skills/project-governance/
```

## 说明

- 这个技能刻意保持仓库无关，不依赖某一个固定项目结构，只依赖文档里约定的治理面。
- 具体的 recovery surface 通常落在 `docs/<project-scope>/context/`，但如果仓库本地治理定义了更严格布局，应以仓库本地规则为准。
- `assets/` 中的模板只是起点，不会自动覆盖仓库本地 authority。
