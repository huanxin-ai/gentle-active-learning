# gentle-active-learning

**幻炘AI · OPC 对外开放的 AI 系统** 出品。幻炘AI 是 OPC（一人公司）模式的开放 AI 系统：人只提需求、定边界，AI 主理人拆任务、调度多 Agent 与账号、审查把关、汇总汇报。本仓库是幻炘AI 对外开放的第一个开源组件。

温和版主动学习：一个跨 Agent 可移植的 Agent Skill（遵循 [agentskills.io](https://agentskills.io/specification) 开放标准）。

当 AI Agent 任务卡住、已知方法不适用、或准备降低标准/说做不到时，先查已有记忆和方法库，没有再上网找成熟开源方案，新方案经用户确认后试用，满意才沉淀。日常顺利任务不强制触发，不增加无谓开销。

## 安装

把技能目录复制到你的 Agent 技能目录：

```bash
# Codex / Copilot / Gemini CLI 等共用目录
cp -r skills/gentle-active-learning .agents/skills/

# Claude Code
cp -r skills/gentle-active-learning .claude/skills/
```

## 内容

- `skills/gentle-active-learning/SKILL.md` — 技能正文（触发条件、流程、硬边界）
- `skills/gentle-active-learning/references/method-template.md` — 方法沉淀模板

## 设计原则

- 先查本地记忆，再查外部；优先官方文档和成熟开源方案，不重复造轮子
- 新方案先说明理由、限制、权限和费用，用户确认后试用
- 不扣钱、不批量注册、不绕过平台限制；方法库不存密码令牌
- 区分事实、推测和观点，结论核实来源

## License

MIT
