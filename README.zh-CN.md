# 梁霁舟 · 仓库索引

[English](README.md) · [中文](README.zh-CN.md)

学生。这里的仓库是与 AI Agent 协作的系统、方法与协议：记忆、角色、验证、出卷、数据主权。

## AI 系统

| 仓库 | 是什么 | 解决什么问题 |
|---|---|---|
| [self-evolving-agent](https://github.com/3loveljw2/self-evolving-agent) | 文件式 AI Agent 记忆系统：记忆分层、经验蒸馏、技能进化、边界守护 | 会话从零开始、平台记忆读不全也无法导出 |
| [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) | 10 个 AI 编码助手角色技能，含审查与蒸馏协议 | 一个助手兼所有角色，自己审自己并放行 |
| [trace-dig-method](https://github.com/3loveljw2/trace-dig-method) | 研究方法：结论 → 溯源 → 机制 → 根因 → 可行动 | 搜到的结论是二手信息，不是可核实的证据 |
| [autonomous-proposition](https://github.com/3loveljw2/autonomous-proposition) | 出卷闭环：人机决策分离、多层审查、答案独立验证、渲染后检查 | AI 出的题未经验证、难度失准，或答案泄漏进成品文件 |
| [skill-development-sop](https://github.com/3loveljw2/skill-development-sop) | 技能开发八阶段 SOP：用例 → 单任务验证 → SKILL.md → 蒸馏 | 技能还没人验证过能不能用就先写出来 |
| [review-and-governance](https://github.com/3loveljw2/review-and-governance) | 评审层与治理：三角色、裸评对照、裁决、任务分级、完整任务记录 | 一个 pass 自己审自己——没人裁决也没人签字 |

## 设计文档

| 仓库 | 是什么 |
|---|---|
| [sovereign-protocols](https://github.com/3loveljw2/sovereign-protocols) | 五份协议：数据主权（SDSP）、认知主权（CSG）、社会企业治理宪法、双生星轨教育、蒸馏方法论。设计文档，非生产软件 |
| [xinghe-plan](https://github.com/3loveljw2/xinghe-plan) | 16 章组织与教育设计企划，中英双语 |

附录：[验证权论纲](https://github.com/3loveljw2/sovereign-protocols/blob/main/panama-verification-right-thesis.md)——知识的可信度即可外部验证性。

## 写作（dev.to）

文章在 [dev.to/3loveljw2](https://dev.to/3loveljw2)：

- 《生成与评判绝不能共用一个 pass》— 2026-12-07
- 《上下文窗口不是记忆：四文件记忆设计》— 2026-12-09
- 《为什么「AI 评 AI」不管用（以及该拆什么）》— 2026-12-11
- 《验成品，不是验来源》— 2026-12-16
- 《数据主权是一种技术属性，不是法律属性》— 2026-12-18
- 《身份型 skill 给 Agent 的是一个角色，不是一份脚本》— 2026-12-22
- 《技能是产品，不是提示词片段——八阶段 SOP》— 2026-12-22
- 《评审层比图里多一把椅子》— 2026-12-22
- 《Anthropic 把书打成了纸浆，然后给费了钱的那个模型降了智》— 2026-12-22

## 技术栈

Python · Agent Skills · Agent 工作流 · PDF 渲染 · 数据清洗

## License

各仓库自述许可：MITNC-1.0（MIT 式条款，排除 Anthropic；source-available，非 OSI 开源）或 CC BY-NC-SA 4.0。

**许可说明（2026-12-22 更改）**：MITNC-1.0 是 source-available 许可——条款沿用 MIT，但排除 Anthropic, PBC 及其关联方；它不是 OSI 认可的开源许可（GitHub 显示为 Other）。2026-12-22 之前发布的 commit/tag/Release 仍按原许可生效。
