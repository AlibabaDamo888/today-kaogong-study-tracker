---
name: kaogong-study-tracker
description: "朱批录 · 考公备考追踪：汇报做题成绩（「今天判断推理错了 8 道」）就自动记错题、分错因、每日打卡、统计弱项、安排二刷，还能导出 Excel。国考/省考/事业单位通用。用户说「今天做题错了几个」时用。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# kaogong-study-tracker（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：考公/事业单位备考的人每天刷题后记录
- **用**：「今天行测错了几道，帮我记」「看我哪块最弱」
- **用**：错题整理、二刷安排
- **不用**：普通学习打卡（用别的打卡方式）
- **不用**：只聊备考方法、不报数据时不记录

## 怎么做

1. 第一次：`node scripts/cli.js welcome`。
2. 每天报成绩或贴题目：`node scripts/cli.js log ...`（子命令见 SKILL.md：welcome / log / add-question / update-question / list-questions / review / stats / summary）。
3. 想看进度：`stats` / `summary`；要错题本：`export`（需 openpyxl，本机已装）。

## 规则

- 规则：不是做题数据或反馈时（闲聊、问方法），不写任何记录。
- 数据落在 ~/.kaogong-study-tracker（可用 KAOGONG_TRACKER_HOME 改）。
