# WorkBuddy Skills

个人 WorkBuddy 技能（Skill）集合仓库，集中存放可复用的 AI 助手技能包。

## 目录结构

```
skills/
  <skill-name>/
    SKILL.md          # 技能主文件（必需）：YAML frontmatter 的 name / description + 正文指令
    references/       # 参考资料（可选）
    assets/           # 素材、模板（可选）
    scripts/          # 可执行脚本（可选）
```

## 技能清单

| 技能 | 说明 |
|---|---|
| [ai-hardware-intelligence-report](skills/ai-hardware-intelligence-report/SKILL.md) | AI 硬件行业中文情报简报（48 小时滚动窗口）：桌面机器人、陪伴机器人、智能眼镜、电子吧唧；四要素快报卡 + 深度五板块，跨源去重合并 |
| [hardware-solution](skills/hardware-solution/SKILL.md) | 嵌入式硬件方案架构：MCU/SoC 选型、电源树、接口规划、传感器/执行器、射频与连接、BOM 风险、PCB/布局约束，输出可评审的方案与验证计划 |
| [weekly-report](skills/weekly-report/SKILL.md) | 结构化周报（Markdown）：本周重点工作、输出成果、技术/项目风险、下周计划、需协调事项；嵌套缩进列表，适配钉钉/企业微信/飞书粘贴 |
| [apple-design](skills/apple-design/SKILL.md) | Apple Human Interface Guidelines 设计与评审：可访问性、排版、配色、布局、导航、组件、深色模式、Liquid Glass；含 HIG 分页参考资料（MIT，作者 Peilin Wu，原样收录） |
| [nextboard](skills/nextboard/README.md) | 硬件产品 PCB 方案设计 AI Agent 插件包（NextBoard v0.2.0，MIT，来源 [LeoKemp223/NextBoard](https://github.com/LeoKemp223/NextBoard)）：含 `hardware-solution` 技能、`hardware-reviewer` 评审 agent、SessionStart hooks 与安装脚本；原样收录整个插件目录，其内嵌的 `skills/hardware-solution` 与上方独立条目内容一致 |
| [nuwa-skill](skills/nuwa-skill/SKILL.md) | 女娲造人（`huashu-nuwa`）：输入人名或模糊需求，自动深度调研 → 思维框架提炼 → 生成可运行的人物视角 Skill（心智模型/决策启发式/表达 DNA）；MIT，作者花叔，来源 [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill)，含 examples 与 scripts，原样收录整个仓库 |
| [cangjie-skill](skills/cangjie-skill/SKILL.md) | 仓颉：把书、长视频、播客、课程、访谈蒸馏成一组可执行的 Agent Skills（拆书/蒸馏/造 skill）；MIT，来源 [kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill)，原样收录整个仓库（含 extractors、methodology、books、website 等） |

## 使用方式

- 在 WorkBuddy 中直接引用对应 `SKILL.md` 路径，或把 `skills/<skill-name>/` 复制到 `~/.workbuddy/skills/<skill-name>/`（用户级）或 `<工作区>/.workbuddy/skills/<skill-name>/`（项目级）。
- 新增技能：在 `skills/` 下新建以技能名命名的目录，放入 `SKILL.md`（frontmatter 必填 `name`、`description`），并在上表补充一行清单。

## 约定

- 一个技能一个目录，目录名与 `SKILL.md` 里的 `name` 保持一致。
- 技能正文用中文，输出默认 Markdown。
- 不提交密钥、令牌、运行期生成的报告与临时文件。
