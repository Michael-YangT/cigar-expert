# Cigar Expert v1.5.0 — 中文雪茄顾问 Skill

Cigar Expert is a bilingual Claude Skill for premium cigar reference. It helps identify cigars, look up vitola/ring gauge/strength/blend information, explain storage science, diagnose burn/draw issues, suggest drink pairings, and choose a cigar based on time and strength constraints.

It is intentionally non-commercial: no retailers, no purchase links, no buying guidance, and no authenticity verdicts.

## Highlights

- 中文回答，保留英文原名。
- 查型号参数、环径、强度、茄衣（wrapper）/茄套（binder）/茄芯（filler）。
- 解释养护、湿度、plume / bloom vs mould、烟虫风险。
- 诊断斜烧、隧道烧、堵塞、反复熄火和 cracked wrapper。
- 按强度和风味组做酒食搭配。
- 支持国产雪茄资料源：长城、黄鹤楼、王冠、泰山。
- 新增 TimeCigar / NiceCigar / Cigar Coop / Cigar Journal / Habanos / Developing Palates source boundaries。
- 明确拒绝购买链接、商家推荐、搜索卖家步骤和真伪结论。
- halfwheel 更新为“脚本 blocked，但真实浏览器可读；无浏览器时 fallback 到 Cigar Coop / Cigar Journal”。
- `SKILL.md` frontmatter 已简化为 Marvis-compatible 格式。

## Install

Download `cigar-expert.skill` from the release assets, or clone the repository:

```bash
git clone https://github.com/Michael-YangT/cigar-expert cigar-expert
cp -r cigar-expert ~/.claude/skills/
```

For detailed instructions, see `INSTALL.md`.

## Full lookup setup

Fresh installs work in `partial` mode. For full catalogue lookup:

```bash
python scripts/build_index.py
python scripts/fetch_domestic.py --build-index
```

## Validation

Release validation:

```bash
python scripts/check_environment.py
python -m json.tool skill-dependencies.json
python -m json.tool evals/evals.json
python -m unittest discover -s tests
```

Expected unit-test result: 89 tests passing.

## Notes

Smoking harms health. This skill is reference material for adults only.
