# today-kaogong-study-tracker

```yaml
skill: kaogong-study-tracker
repo: https://github.com/AlibabaDamo888/today-kaogong-study-tracker
for: Today (todayai.cn) local skill
category: learning
what: "朱批录 · 考公备考追踪：汇报做题成绩（「今天判断推理错了 8 道」）就自动记错题、分错因、每日打卡、统计弱项、安排二刷，还能导出 Excel。国考/省考/事业单位通用。"
use_when:
  - "考公/事业单位备考的人每天刷题后记录"
  - "「今天行测错了几道，帮我记」「看我哪块最弱」"
  - "错题整理、二刷安排"
not_for:
  - "普通学习打卡（用别的打卡方式）"
  - "只聊备考方法、不报数据时不记录"
triggers:
  - "今天做题错了几个"
  - "帮我记一下今天的行测"
  - "看看我的弱项"
  - "导出错题本"
skill_path: ~/.today/skills/user/kaogong-study-tracker/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-kaogong-study-tracker.git ~/.today/skills/user/kaogong-study-tracker
commands:
  - "读 references/upstream-skill.md 的完整流程（KaguraNanaga/kaogong-study-tracker）"
input: "做题成绩、题目文字/截图、复习反馈"
output: "错题档案、每日记录、统计、Excel 导出"
runtime: "Node.js ≥18（实测 v24.22）+ Python3（openpyxl/Pillow，已装）"
upstream: https://github.com/KaguraNanaga/kaogong-study-tracker
upstream_stars: "392"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [KaguraNanaga/kaogong-study-tracker](https://github.com/KaguraNanaga/kaogong-study-tracker)（2026-12-28：392 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-kaogong-study-tracker.git ~/.today/skills/user/kaogong-study-tracker
```

说「今天判断推理错了 8 道，言语对了 25 题」，或「看看我的弱项统计」。

## 实测（2026-12-28，Today Linux 沙箱）

`node scripts/cli.js welcome` 实测通过（返回首次安装欢迎语）；`node scripts/cli.js --help` 返回可用命令列表；导出 Excel 需 openpyxl（本机有）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
assets/config.example.json
assets/crane_zhupi.png
assets/module_map.json
assets/workspace-example.yaml
references/reply_templates.md
references/tone_guide.md
references/upstream-skill.md
references/vision_prompt.md
scripts/cli.js
scripts/daily_summary.js
scripts/export_xlsx.js
scripts/feishu_doc.js
scripts/onboarding.js
scripts/parse_input.js
scripts/paths.js
scripts/review_reminder.js
scripts/update_daily.js
scripts/util.js
scripts/xlsx_writer.py
```

## 致谢

- 上游：[KaguraNanaga/kaogong-study-tracker](https://github.com/KaguraNanaga/kaogong-study-tracker)

## 许可证

MIT，见 `LICENSE`。
