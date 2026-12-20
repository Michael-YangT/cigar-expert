# Cigar Expert · 雪茄顾问

![Claude Skill](https://img.shields.io/badge/Claude-Skill-blue)
![Language](https://img.shields.io/badge/Language-ZH%2FEN-green)
![No Retail Links](https://img.shields.io/badge/No%20Retail%20Links-Yes-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

一个给中文雪茄爱好者使用的 Claude / Claude Code / Marvis / WorkBuddy Skill：查型号参数、解释养护问题、判断斜烧/抽不动、给酒食搭配建议，并且**不会乱猜型号、不会给购买链接、不会替你判断真假**。

Bilingual output is the default: 「Arturo Fuente Hemingway Classic（海明威经典）」，not just「阿图罗·富恩特 海明威」。Cigar names do not translate cleanly and losing the English string makes the cigar unsearchable.

## 你可以这样问

- “这支 Partagás Serie D No.4 强不强？适合新手吗？”
- “雪茄长白毛是发霉还是开花？”
- “抽到一半隧道烧，是柜子太湿还是雪茄问题？”
- “今晚只有 45 分钟，想抽不太冲的，选哪支？”
- “Maduro 是不是颜色越深越强？”
- “长城 / 黄鹤楼 / 王冠 / 泰山这支国产茄是什么型号？”
- “这支配中国白酒、黄酒还是咖啡？”

## 它能做什么

| 问它 | 它做 |
|---|---|
| 这支茄什么参数？ | 输出尺寸、环径、强度、茄衣（wrapper）/茄套（binder）/茄芯（filler）、风味标签、评分，附来源 |
| 这支我不认识、没法确定型号 | 三段式比对资料库，给候选 + 置信度；不确定就明说不确定 |
| 国产茄（长城/黄鹤楼/王冠/泰山）什么型号？ | 查雪茄 123 中文库，按长度 + 环径给候选，中英双语名 |
| 这支在权威评分里多少分？ | 引 Cigar Aficionado 百分制评分与历次复评；不估分、不混算 |
| 最近出了什么新款？ | 用 halfwheel（浏览器可读、脚本 blocked）/ Cigar Coop / Cigar Journal 做新闻线索 |
| 长白毛是发霉还是开花？ | 引 Cigar Capitol 判据，区分 plume / bloom 与 mould |
| 斜烧、隧道烧、抽不动、反复熄火怎么办？ | 先分清是“一支”还是“几支”出问题，再给处理步骤 |
| 这支配什么酒？ | 按强度与风味组搭配，水也是合法答案 |
| 今晚只有一个小时，抽哪支？ | 按「状态 → 时长 → 强度 → 风味」收窄；有台账先看台账 |
| 这盒能不能和其他茄放一起？ | 按茄衣判断气味组和湿度目标 |

## Why this skill is different

- **不乱猜型号**：匹配失败就说失败，`review` 置信度不会伪装成 `high`。
- **不导购**：不提供 retailer list、购买链接、比价、库存、搜索卖家步骤。
- **不污染来源**：电商文章只能作为受限辅助语境，价格、折扣、购买按钮全部剥离。
- **不出具真伪结论**：只给 Habanos 官方验证流程和可观察检查项。
- **不混算评分**：Cigar Aficionado、Cigar Journal、Developing Palates 各自归属各自体系。
- **中文友好**：中文回答，保留英文原名和关键 trade terms，方便继续检索。

## Quick install

详见 [INSTALL.md](INSTALL.md)。最短路径：

```bash
git clone https://github.com/Michael-YangT/cigar-expert cigar-expert
cp -r cigar-expert ~/.claude/skills/
cd ~/.claude/skills/cigar-expert
python scripts/check_environment.py
```

Fresh clone 通常会显示 `partial`，这是正常状态：养护、术语、气味组、故障诊断、搭配等离线功能已经可用；查具体型号需要先构建索引：

```bash
python scripts/build_index.py
python scripts/fetch_domestic.py --build-index
```

Use `python3` instead of `python` if that is the command on your system.

## Demo

See [docs/demo.md](docs/demo.md) for example prompts and expected answer shapes.

## 数据源

Candidate sites are graded by what real fetches showed, not reputation. A source can be useful for one purpose and forbidden for another.

| Site | Verdict | What it is for |
|---|---|---|
| [Cigar Century](https://www.cigarcentury.com) | Primary | 19,191 型号参数库（无国产） |
| [雪茄 123](https://www.xuejia123.com) | Primary，国产唯一 | 1,767 中文条目；国产茄唯一去处（须过滤 SEO 稿） |
| [Cigar Capitol](https://cigarcapitol.com) | Primary | 329 术语 · 33 产区 · 每条标注置信度 |
| [Cigar Aficionado](https://www.cigaraficionado.com) | Secondary | 权威 100 分制评分与品鉴笔记；单页取用，禁止爬取与脚本搜索 |
| [halfwheel](https://halfwheel.com) | Secondary | 行业新品动态；脚本被 Cloudflare 拦截，但真实浏览器可读；剥离 MSRP/广告/购买语境 |
| [Habanos S.A.](https://www.habanos.com) | Official, narrow | 古巴官方品牌 / vitolario / 发布 / 防伪流程说明；不出具真伪结论 |
| [Cigar Coop](https://cigar-coop.com) | Secondary news | 新品、限量版、行业动态；剥离 SRP、retailer list 和购买路径 |
| [Cigar Journal](https://www.cigarjournal.com) | Secondary media | 国际行业新闻、奖项、榜单线索；评分体系不与 CA 混算 |
| [Developing Palates](https://developingpalates.com) | Restricted tasting context | 主观品吸阶段、draw/burn/construction；不作规格权威，不换算 100 分 |
| [TimeCigar](https://www.timecigar.com/sc/articles) | Restricted auxiliary | 中文文章语境、入门解释、生活化搭配；电商内容全部剥离 |
| [NiceCigar](https://www.nicecigar.com/case/list) | Restricted auxiliary | 英文文章主题线索；电商/价格/购买信息全部剥离 |
| [Cigar Sense](https://www.cigarsense.com) | Restricted | 方法论可参考；核心功能需账号 |
| ~~Cigar Directory~~ | **Rejected** | 榜单前十并列 5.0 无区分度；178mm 写成 178 英寸 |

Full assessment: [references/data-sources.md](references/data-sources.md).

## 不建索引也能用

不建 `data/` 索引也能回答：

- 养护、湿度、seasoning
- plume / bloom vs mould
- 烟虫风险和温度争议
- 茄衣、茄套、茄芯、产区、术语
- 气味组分盒和串味风险
- 斜烧、隧道烧、堵塞、反复熄火
- 酒食搭配
- 按时长和强度选择雪茄的一般流程

需要建索引的功能：

- 查具体非国产型号参数
- 查国产雪茄条目
- 用本地 catalogue 做候选匹配

## 隐私设计

公开仓库里**不含任何个人收藏数据**：

- `references/personal-ledger.md` 记录你的台账路径与个人收藏细节 —— 已 gitignored
- 仓库只 ship `references/personal-ledger.example.md`，一份空模板
- 未配置该文件时，Skill 只回答通用问题，不会假设你有收藏
- 型号举例为市面常见款，不含总数、行数或台账路径

## 边界

这个 Skill 不做以下事情：

- **不提供商家、链接或购买引导** — 不给 retailer list、购买链接、比价、库存、搜索卖家步骤。
- **不把评分体系混算** — Cigar Aficionado 的 100 分制、Cigar Journal 奖项、Developing Palates 评分各自归属各自体系。
- **不爬取禁止路径** — Cigar Aficionado 禁止脚本搜索；halfwheel 脚本 blocked，用浏览器或 fallback 来源。
- **不出具真伪结论** — Habanos 可用于官方防伪流程说明，但不根据照片或描述判断一盒雪茄真/假。
- **不写你的台账** — 只出建议草稿，由你决定。
- **不猜型号** — 匹配失败就说失败。

Smoking harms health. Reference material for adults only.

## 目录结构

```text
cigar-expert/
├── SKILL.md                              主入口
├── skill-dependencies.json               依赖与功能降级清单
├── scripts/                              stdlib-only helper scripts
├── references/                           离线参考资料与来源分级
├── evals/evals.json                      Skill-level 行为测试提示与断言
├── docs/                                 安装、演示、发布说明
└── .gitignore
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). New sources must include purpose, source grade, limitations and commercial-contamination rules.

## License

MIT — see [LICENSE](LICENSE). Data belongs to the original publishers and is reproduced only for lookup offline.
