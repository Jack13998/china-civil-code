# china-civil-code — 《中华人民共和国民法典》结构化技能

把 1260 条《民法典》＋ 10 部核心司法解释，整理成 Agent 可直接调用的 skill：条文按编分章、概念有术语表、判断有决策树、查规有速查表。

由 [book-to-skill](https://github.com/virgiliojr94/book-to-skill) 流水线生成：原文 → 抽取 → 章节框架 → 落地校验（ground_check 全通过）。

## 内容

| 文件 | 说明 |
| --- | --- |
| `SKILL.md` | 主入口：10 个核心框架、司法解释速查十问、章节索引、主题索引 |
| `chapters/ch01–ch08` | 7 编 + 附则，每章含 Core Idea / Frameworks / Key Concepts / Mental Models / Anti-patterns / Worked Example / Key Takeaways |
| `references/judicial-interpretations.md` | 10 部司法解释的关键规则与条号（总则、物权、担保、合同通则、婚姻家庭一二、涉彩礼、继承、侵权、人身损害、时间效力） |
| `glossary.md` | 60+ 术语，按拼音分组 |
| `patterns.md` | 13 个规则模式（一物二卖、表见代理、善意取得、保证方式推定、违约金调整……） |
| `cheatsheet.md` | 问题定位表、合同效力决策树、期限表、数字门槛表、责任主体速判 |
| `provenance.json` | 生成溯源（源文本、日期、章节区间） |
| `source/民法典.txt` | 清洗后的民法典全文（327 KB），用于核对任一条文原文 |

条文覆盖范围：第 1–1260 条，无缺漏（已用中文数字转数值逐条比对校验）。

## 安装

任选其一，把整个目录放到对应 skills 路径下：

```bash
# 通用 Agent
git clone https://github.com/Jack13998/china-civil-code.git ~/.agents/skills/china-civil-code
# Claude Code
git clone https://github.com/Jack13998/china-civil-code.git ~/.claude/skills/china-civil-code
# 项目内共享
git clone https://github.com/Jack13998/china-civil-code.git .agents/skills/china-civil-code
```

没有 skill 机制的模型，直接把 `SKILL.md` 连同 `chapters/`、`references/` 一起投喂进上下文即可。

## 适用范围与边界

- 覆盖：中国大陆现行《民法典》（2021-01-01 施行）条文结构与规则地图；配套司法解释的关键条款指向。
- 不覆盖：个案裁判观点、地方性规定、修法后的最新变动；条文以官方文本为准，引用条号前请核对原文。
- 本仓库是检索与理解的辅助工具，不构成法律意见。

## 许可

法条文本属公有领域。本仓库的结构化整理部分可自由使用、修改、再分发。