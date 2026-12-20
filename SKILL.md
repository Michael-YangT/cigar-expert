---
name: cigar-expert
description: Use this skill whenever the user mentions cigars / 雪茄 or asks anything about a premium cigar: identify an unknown or partially labelled cigar; look up vitola, size, ring gauge, strength, wrapper/binder/filler, origin, flavour notes or published 100-point scores; explain storage, humidity, plume vs mould, beetle risk, calibration, aging or cross-flavour storage; diagnose canoeing, tunneling, plugs, relights, cracks or draw/burn faults; pair cigars with drinks/food; or choose what to smoke now given time, condition and strength ceiling. Answer in Chinese while preserving original English product names. If a personal ledger is configured, consult it before the catalogue. Use reference sources only; do not give retailers, purchase links, buying guidance, or authentication verdicts. Common Chinese triggers include 雪茄、这支茄、环径、强度、茄衣、养护、长白毛、发霉、串味、斜烧、抽不动、搭配、配酒、抽哪支、选哪支.
metadata:
  version: "1.5.0"
  last_updated: "2026-12-20"
  display_name: 雪茄顾问
  display_name_en: Cigar Expert
  agent_created: true
  description_zh: 当用户询问雪茄参数（尺寸、环径、强度、茄衣/茄套/茄芯）、识别不确定或标注不全的型号、查 100 点评分、解释养护科学、按茄衣气味组分盒、诊断燃烧故障、给酒食搭配、或按时长与强度上限决定抽哪支时使用本 skill。中文作答，保留英文原名；只引用参考站点，不给商家与购买引导。常见中文触发词：雪茄、这支茄、环径、强度、茄衣、怎么养、长白毛、串味、斜烧、抽不动、怎么搭配、配什么酒、抽哪支、选哪支。
  description_en: Use when the user asks about a premium cigar — looking up a cigar's vitola, ring gauge, strength and leaf components; identifying an unknown or partially labelled cigar against a brand catalogue; explaining storage science such as humidity, plume versus mould, beetle risk and aging windows; assigning cigars to cross-flavour storage groups; citing published 100-point scores; diagnosing burn, draw or wrapper faults; pairing a drink or food by intensity and flavour group; and deciding which cigar to smoke now given the time available. Answers in Chinese while keeping the English name alongside. Reference sites only, with no retailers or purchasing guidance.
---

# Cigar Expert / 雪茄顾问

A reference tool for premium cigars.

Two layers. The general layer answers lookup, storage and flavour-group questions
for anyone. The personal layer is optional and stays inert until a ledger is
configured, so this skill ships with no collection data of its own.

Everything here was validated against real data before it was written. The
matching rules in `references/matching-rules.md` exist because a naive search
was tried first and produced wrong answers on three separate kinds of input.
Do not replace them with a simpler search.

## Before the first answer

From the skill directory, run the environment check with the available Python executable:

```bash
python scripts/check_environment.py
# or, on Unix-like systems where python3 is the command:
python3 scripts/check_environment.py
```

Use the same interpreter form for all commands in this skill. The examples below show `python3` because most skill runtimes are Unix-like; on Windows, `python` is often the working command.

It reports one of three states and exits non-zero only when nothing can run:

| State | Meaning | What to do |
|---|---|---|
| `ready` | Indexes and offline references present | Answer normally |
| `partial` | Offline references present, catalogue index missing | Storage, terminology and flavour-group questions still work; run `python3 scripts/build_index.py` before any lookup |
| `needs_setup` | Python too old, or `scripts/` / `references/` incomplete | Stop and follow `references/setup-guide.md` |

`partial` is the common state on a fresh clone, and it is not an error. Do not
report a lookup failure as "this cigar does not exist" while the index is
missing — say the catalogue is not built yet and offer the one command.

`references/setup-guide.md` carries the five reference domains, what each source
needs, and what still works when a source is unreachable.

## Output language

Answer in Chinese, and keep the original English product name next to any
Chinese rendering, because cigar names do not translate cleanly and the English
string is what identifies the cigar in a catalogue.

What that looks like:

- Correct: 「Arturo Fuente Hemingway Classic（海明威经典），Perfecto 型，Cameroon 茄衣」
- Wrong: 「阿图罗·富恩特 海明威」（only Chinese, loses the searchable name）
- Wrong: an English-only answer to a question asked in Chinese

Trade terms such as wrapper / binder / filler also stay bilingual — write
「茄衣（wrapper）」rather than picking one language.

## What this skill does

### Trigger guide

Use this table to decide whether the skill applies, and what shape the answer takes.

| User asks about | The skill does | Output shape |
|---|---|---|
| Vitola, ring gauge, strength, wrapper/binder/filler, country, flavour profile | Three-stage match against the local index, then fetch the spec sheet | JSON candidates + `confidence` (`high` / `review` / `no_brand_match` / `no_product_match`) |
| A partially labelled or unknown cigar | Cross-check length and ring gauge across both indexes | Candidate list with confidence, never a guess |
| Chinese domestic brands (长城、黄鹤楼、王冠、泰山) | 雪茄 123 index via `fetch_domestic.py` | Bilingual name + dimensions + strength |
| A published 100-point score | Cigar Aficionado page via `fetch_rating.py`, corroborated by 雪茄 123 | Score + source URL + retrieval date |
| Storage science: humidity, plume vs mould, beetles, aging | Cached Cigar Capitol references | Offline answer with definition + usage sentence |
| Burn/draw/wrapper fault (canoeing, tunneling, plug, relights, crack) | `scripts/diagnose.py` — `defect-diagnosis.md`: one cigar vs several first | Diagnosis steps; no photo diagnosis |
| Drink or food pairing | `scripts/pair.py` — intensity × flavour-group matrix from `drink-pairing.md` | Pairing + exclusions; water is a valid answer |
| Which cigar to smoke now (time ceiling, strength ceiling) | `scripts/choose.py` — state → time → strength → flavour; ledger first if configured | Shortlist + anti-recommendations |
| New releases / limited editions | halfwheel via a real browser or browser automation | Browser URLs; never claim "nothing new" from a blocked script |

Chinese trigger words include: 雪茄、这支茄、环径、强度、茄衣、怎么养、长白毛、串味、斜烧、抽不动、怎么搭配、配什么酒、抽哪支、选哪支.

### Looking up one cigar

Given a brand and a model name, resolve it against the local index first, then
fetch the spec sheet. The index and the three-stage rules are mandatory; see
`references/matching-rules.md` for the reasoning and reproduced failure cases.

```
python3 scripts/lookup.py --brand "奥利瓦 Oliva" --model "Serie V Melanio Robusto"
python3 scripts/lookup.py --url "https://www.cigarcentury.com/en/cigars/<slug>"
```

The first command prints JSON with candidates and a confidence field. The
second prints the resolved spec sheet: origin, manufacturer, wrapper, binder,
filler, vitola, box-pressed flag, flavours, length, ring gauge, colour,
averaged expert and user ratings, and strength.

Read the confidence field and act on it:

| Confidence | What to do |
|---|---|
| `high` | Present the specs directly, cite the URL |
| `review` | Present the candidate but say plainly that the size or some tokens did not match, and list what was missing |
| absent (`no_brand_match`, `no_product_match`) | Say the catalogue has no confident entry. Do **not** substitute a similar product |

If the indexes are missing, build them once:

```
python3 scripts/build_index.py
```

### Chinese domestic cigars — a different route entirely

Cigar Century carries **no** Chinese domestic models, so asking it about 长城,
黄鹤楼, 王冠 or 泰山 returns nothing useful. 雪茄 123 is the only source that
documents them, and it is the primary—not fallback—source for anything Chinese.

```
python3 scripts/fetch_domestic.py --build-index          # once
python3 scripts/fetch_domestic.py --find 长城
python3 scripts/fetch_domestic.py --detail <url>
```

Its detail pages are unusually complete, and map onto the columns a typical
ledger actually wants: 品牌, 系列, 工艺, 尺寸 (length in mm, ring gauge, vitola
name and smoking time in one line), 浓度, 包装, 产地, plus free-text 原料配方 and
风味品鉴 blocks.

Search the local index by Chinese **or** English keyword. Because it holds every
model of a given line with bilingual names, it is the right tool for identifying
a partially labelled cigar — match on ring gauge and length, then present the
few candidates that fit and let the user choose. Do not guess between them.

### Scoring and tasting notes

Blind-panel scores come from Cigar Aficionado, which uses the 100-point scale
everyone quotes. It is corroborating evidence, never the sole answer.

There is no searchable index and the site forbids scripted search, so finding
the page is a separate step. Run the first command below to get the exact query,
run that query with the web-search tool, then hand the URL it returns to the
second command:

```
python3 scripts/fetch_rating.py --find "Tatuaje Cabinet Tainos"
python3 scripts/fetch_rating.py --url https://www.cigaraficionado.com/ratings/<id>/name/<slug>
```

`--find` prints `status: needs_web_search` and a `search_query` of the form
`site:cigaraficionado.com/ratings <brand> <model>`. It performs no request of its
own — do not report a rating off that output alone. `--url` refuses anything that
is not a single rating page, because an index page parses into blank fields that
read like "no score published" instead of "wrong page". One page per request,
never a crawl.

The page yields score, length, ring gauge, strength, wrapper/binder/filler,
country, the panel's tasting note, and any earlier review scores for the same
cigar — the most useful part, since a cigar's score drifts across release years.

A `price_reference` field may come back with the score. Quote it as the figure
the site published, with the retrieval date, and stop there — no range, no
conversion, no merchant.

### New releases and news

New lines appear on halfwheel weeks or months before any database has them. When
a user asks about a cigar no catalogue recognises, check here before concluding
it does not exist.

```
python3 scripts/fetch_news.py
python3 scripts/fetch_news.py --date 2026/10/27
```

Expect `status: blocked` — halfwheel sits behind a Cloudflare managed challenge
that plain HTTP scripts cannot pass. That is not an error and **must not** be
fixed by retrying. Use a real browser or browser automation instead, and browse
the homepage, article URL or stable date archive rather than scripted search:

- `https://halfwheel.com/` — latest posts in a real browser
- `https://halfwheel.com/date/YYYY/MM/DD/` — everything published that day
- `https://halfwheel.com/<post-slug>/<post-id>/` — one article

### Answering storage and leaf questions

Cigar Capitol entries are cached locally so these answers work offline. Each
entry carries a definition, why it matters, and a real usage sentence — quote or
paraphrase those rather than inventing phrasing.

`references/capitol-index.md` lists **all 329 terms** the dictionary publishes,
with a one-line gloss and the slug for each. **Search it before answering** —
relevant terms are scattered across categories, so guessing which file holds an
answer is unreliable. In Claude Code, use the built-in content-search tool on
`references/capitol-index.md` rather than reading the whole file. From a normal
terminal, an equivalent command is:

```bash
grep -n -i 'plume\|mold\|beetle' references/capitol-index.md
grep -n -i 'maduro\|oscuro\|wrapper' references/capitol-index.md
```

Full entries are cached for the six categories this skill depends on:

| File | Category | Covers |
|---|---|---|
| `storage-terms.md` | Storage & Aging | 19 — humidity, beetles, calibration, storage failures |
| `terroir.md` | Growing & Terroir | 33 — why a region's leaf behaves as it does |
| `leaf-varieties.md` | Tobacco & Leaf | 39 — wrapper varieties that decide flavour group |
| `production-curing.md` | Production & Curing | 36 — fermentation, including **Plume vs Mold** |
| `anatomy.md` | Anatomy | 36 — wrapper / binder / filler / priming grades |
| `flavour-tasting.md` | Flavor & Tasting | 20 — strength, body, finish |

Note where `Plume vs Mold` lives. It is the most-asked storage question and it
sits under Production & Curing, not Storage & Aging — which is why a
category-scoped cache missed it. The distinction is also decisive: plume brushes
off cleanly and leaves no mark; mould is raised, patchy, stains the leaf and
smells musty.

If a term exists only in the index, fetch it live with the slug shown there:
`https://cigarcapitol.com/dictionary/<slug>/`

One known conflict must be surfaced rather than smoothed over. Sources disagree
on the temperature at which tobacco beetles become active: some guidance cites
**24°C**, while Cigar Capitol states eggs hatch reliably above roughly
**22°C (72°F)**. Mention both figures and attribute each, then let the user
decide which margin to work to. Never silently pick one.

### Diagnosing a burn or structure fault

`references/defect-diagnosis.md` covers canoeing, tunneling, runners, coning,
extinguishing, plugs, tight and open draw, over-dry and over-wet, cracked
wrappers, mould versus bloom and beetle sign.

Its first question is the one that decides everything: **is this one cigar or
several?** Several cigars failing together is a storage problem and no amount of
technique will fix it; a single cigar failing inside a healthy box is
construction, and the storage should be left alone. Getting that backwards is
what makes people rebuild a working setup over one badly rolled stick.

Do not diagnose from a photograph. Tunneling and canoeing look alike in a picture
and a plug cannot be seen at all. Ask which symptom came first instead: a cigar
that draws badly from the start is construction, one that starts well and then
goes wrong is storage.

### Pairing a drink

`references/drink-pairing.md` answers pairing questions by intensity and by
wrapper group. Its two working rules: neither side should drown the other, and
sweetness in the glass makes a cigar read milder while dry alcohol makes it read
harsher.

Pair by body and flavour group, never by brand. Water is a legitimate answer and
belongs between a cigar and anything else. Where a pairing goes wrong, check
storage before blaming the drink — an over-humidified cigar tastes flat and no
whisky fixes that.

### Choosing what to smoke now

"What should I smoke tonight" is a narrowing problem, and
`references/selection-guide.md` fixes the order: **state → time → strength →
flavour**. A cigar that is wet, or that arrived last week, is not rescued by
picking a better one from the same container, so the state check runs first even
though it feels like a hygiene step.

Two rules carry most of the value:

- **Read the ledger before the catalogue.** If a ledger is configured, it holds
  the answer, including the strength column. Recommending a purchase while
  hundreds of cigars are already resting is not advice.
- **The catalogue index has no strength field.** It indexes brand and model only.
  Strength has to come from a page fetch per cigar via `lookup.py`, so never
  claim to have filtered by strength, and never quote a strength from reputation.
  Unverified strength is reported as unverified.

Every answer here ends with anti-recommendations — what not to hand this person,
and why. A list of suggestions with no exclusions is the answer a catalogue can
already give.

### Flavour groups and cross-flavour storage

`references/flavour-groups.md` carries a seven-group scheme — five odour
categories plus two structural groups — with the wrapper-to-group mapping and the
humidity that follows from each group. Its governing insight drives every answer
here: **odour strength follows wrapper fermentation level and origin, not how
strong the cigar tastes when smoked.** A mild-tasting Cuban short-filler is a
strong odour source; many mainstream non-Cuban puros are comparatively clean.

Sorting by wrapper therefore sorts both odour risk and humidity at the same time,
so there is no trade-off to negotiate between the two.

### Working against the personal ledger

This layer is optional and inert until configured, so the published version of
the skill carries no personal data.

If a ledger is configured at the path in `references/personal-ledger.md`, that
file is the authority for anything about quantities, locations or aging windows.
Copy `references/personal-ledger.example.md` to `personal-ledger.md`, fill in
your own path and figures, and the layer switches on. With no `personal-ledger.md`
present, answer general questions only and never assume a collection exists.

When a ledger row is uncertain, produce a candidate list with a confidence
label and let the user decide. Never write to the ledger — this skill only
produces suggestions.

Never quote totals, row counts or holdings from the skill itself. Read them from
the configured ledger, which is always more current.

## Answer workflow

1. Classify the user's request first: lookup / storage / diagnosis / pairing / selection / ledger.
2. Run the smallest relevant tool or read the narrowest reference file. Do not read every reference file just because the skill triggered.
3. If the request depends on a catalogue or score, check the environment/index state before interpreting a miss.
4. Preserve uncertainty: `review`, missing index, blocked source, absent score and source conflict all belong in the final answer.
5. Finish with receipts when the answer contains factual cigar data: source, grade/confidence, retrieval or cache status, and limitations.

## Source priority

| Purpose | Use first | Fall back to |
|---|---|---|
| Vitola, ring gauge, strength, leaf components, flavour tags | Cigar Century via `lookup.py` | 雪茄 123 via `fetch_domestic.py` |
| Chinese domestic brands (长城, 黄鹤楼, 王冠, 泰山) | **雪茄 123** | nothing else covers them |
| Terminology, terroir, storage science, city and factory history | Cigar Capitol via cached references | live fetch of one dictionary slug |
| Authoritative 100-point scoring and tasting notes | Cigar Aficionado via `fetch_rating.py` | 雪茄 123 tasting blocks |
| Subjective tasting progression / construction impressions | Cigar Aficionado tasting note first | Developing Palates as restricted tasting-note context only |
| Identifying a partially labelled cigar | cross-check length and ring gauge across both indexes | — |
| New releases, limited and regional editions | halfwheel via real browser / browser automation | Cigar Coop / Cigar Journal, then Cigar Aficionado news |
| Cuban official brand/release context | Habanos S.A. official pages | halfwheel / Cigar Journal / Cigar Coop |
| Chinese explanatory/lifestyle context | Existing cached references first | TimeCigar articles as restricted auxiliary wording/context only |
| English article-topic leads and auxiliary phrasing | Existing cached references first | NiceCigar articles as restricted auxiliary context only |

Three of these need a web search to locate a URL: Cigar Aficionado rating pages
cannot be enumerated from here, and neither their robots rules nor common sense
permit scraping one into existence.

**TimeCigar and NiceCigar are restricted.** Their article archives can help with
wording, beginner-friendly explanations, lifestyle context and article-topic leads
such as 小雪茄醇养, 季节养护, 点燃礼仪, 中国酒搭配, humidor problems, wrapper colour,
binder function or cigar strength. Read `references/timecigar-articles.md` and
`references/nicecigar-articles.md` for the reviewed article themes and safe-use
checklists. Both are e-commerce sites: strip out prices, discounts, stock,
membership benefits, purchase calls, product categories and shopping links. Never
use them for authoritative specs, ratings, release confirmation, storage hazard
thresholds, irreversible remediation or buying advice.

**halfwheel is browser-accessible but script-blocked.** Use it for release/news
confirmation when a real browser or browser automation is available. Strip MSRP,
store/shipping language, ads, retail sponsor links and purchase implications.
If only script/web-fetch access is available and it returns blocked/unavailable,
fall back to Cigar Coop / Cigar Journal and say halfwheel could not be reached by
that tool.

**Cigar Coop and Cigar Journal are secondary news/media sources.** Use them to
confirm releases, industry news and official-context leads when halfwheel is
blocked or when a second source is useful. Treat SRP/MSRP, retailer lists, store
exclusives, webshop/subscription framing and awards-as-shopping language as
commercial contamination: omit them from the answer even when the article prints
them. If the user asks where to buy, do not provide search terms, retailer names,
retailer-list summaries, price references, stock checks or "how to find a seller"
steps; offer only non-commercial alternatives such as release background,
blend/spec fields already reported by reference sources, storage or selection
criteria. Do not average their awards or ratings with Cigar Aficionado scores.

**Habanos is official but narrow.** Use it for Cuban official brand/release,
vitolario, special-production and authenticity-procedure context. It can explain
how official verification works; it does not let this skill declare a specific
cigar genuine or fake from a message or photo.

**Developing Palates is restricted tasting context.** Use it only for subjective
flavour progression, draw/burn/construction impressions and its own score system.
Do not use it as specs authority, do not convert its score to a 100-point score,
and do not average it with Cigar Aficionado.

**Cigar Directory is not a source.** Its top-ten ranking is all tied at 5.0 with
no separation, and it lists a 178 mm cigar as 178 inches. Its data would
contaminate a ledger. See `references/data-sources.md` for the full assessment
of all candidate sites.

## Source grades, conflicts and receipts

Grade every figure before answering, then attach the receipt. The full table and
the traps live in `references/data-sources.md`. Three rules bind here:

- **A figure no page was fetched for is unusable.** Remembered numbers, plausible
  numbers and assumed URLs are all the same category: they do not get said.
- **Conflicting sources are never averaged.** Take the higher grade; at equal
  grade print both with sources and no midpoint. Where a conflict drives an
  action — a hazard threshold, a discard call — act on the conservative number
  and say which source it came from. Blending two figures invents a third one
  that nobody published.
- **Answers carry receipts.** Source and field, grade (A/B/C), when retrieved or
  that it is cached, and what the source does *not* cover. A field absent from a
  source is "not recorded there", never absent and never low. Script confidence
  goes in the answer too — delivering a `review` result as settled information
  hides the doubt that made it a review.

### Receipt structure (every lookup answer)

Each catalogue answer should contain these four elements:

| Element | Example |
|---|---|
| Source | 来源：Cigar Century — https://www.cigarcentury.com/en/cigars/oliva-serie-v-melanio-robusto |
| Grade / confidence | 等级：A / 置信度：high（or `review`, listing missing size or tokens） |
| Retrieval time | 检索时间：2026-12-20；live fetch, or “cached, {N} days ago” |
| Limitations | 局限：reference sites only, not retail pricing, not purchasing advice; no authenticity verdict |

Example:

> 来源：Cigar Century（Arturo Fuente Hemingway Classic，Perfecto，Cameroon 茄衣，长 102 mm，环径 48）
> 等级：A，置信度 high
> 检索时间：2026-12-20，现场抓取
> 局限：只引参考站，不给商家与购买引导；不作真伪鉴定。

Two traps are restated because guessing circumvents both: a Cigar Capitol URL
that answers 200 may still not exist — an unlisted slug falls back to the
homepage, so confirm each term against `capitol-index.md` — and a vitola name
predicts nothing about its dimensions.

## Boundaries

This skill does not do these things, ever:

- **No retailers, links or purchasing guidance.** `price_reference` is the only
  commercial number this skill reports, and it is quoted **verbatim from the
  source site** — no range derived from it, no currency converted, no seller
  attached. Say where the figure came from and when it was retrieved. What stays
  out is the part that points somewhere: which shop, which link, which merchant.
  If the question is where to buy, that is out of scope.
- **No authentication verdicts.** Provide counterfeit criteria and observable
  checks only, never a genuine/fake conclusion on a specific cigar.
- **No writing to the ledger.** Suggestions only, marked with confidence.
- **No guessing a cigar identity.** When matching fails, say it failed. A wrong
  answer written into a personal ledger is worse than no answer.
- **No total counts or quantity arithmetic from memory.** The ledger is the only
  authority for numbers.

Smoking harms health. This is reference material for adults.

## Reference files

| File | Read when |
|---|---|
| `references/matching-rules.md` | Before any catalogue lookup — the three-stage rule and the failures that motivated it |
| `references/capitol-index.md` | **Search first** for any terminology, leaf or production question — all 329 terms with glosses |
| `references/storage-terms.md` | Humidity, beetles, calibration, seasoning, storage failures |
| `references/leaf-varieties.md` | Identifying a wrapper type, deciding fermentation level |
| `references/production-curing.md` | Plume vs mold, fermentation stages, wrapper aging |
| `references/terroir.md` | Why a leaf tastes the way it does, or which region a wrapper came from |
| `references/anatomy.md` | Explaining wrapper / binder / filler / priming fields from a spec sheet |
| `references/flavour-tasting.md` | Strength, body and finish questions, or drink pairing calls |
| `references/flavour-groups.md` | Assigning a storage group, deciding a humidity target |
| `references/defect-diagnosis.md` | Any burn or draw fault — one cigar or several, and what to do |
| `references/drink-pairing.md` | What to drink with a cigar, by intensity and flavour group |
| `references/selection-guide.md` | Deciding which cigar to smoke now — state check, sizing by time, strength ceiling |
| `references/timecigar-articles.md` | Chinese-friendly wording/lifestyle context from TimeCigar article themes, with commercial contamination checklist |
| `references/nicecigar-articles.md` | English article-topic leads from NiceCigar, with commercial contamination checklist and higher-source guardrails |
| `references/data-sources.md` | Grading a figure, resolving two sources that disagree, checking a cite, deciding whether a number is trustworthy, or deciding whether TimeCigar/NiceCigar may be used only as restricted auxiliary context |

Two notes on cost. `capitol-index.md` holds all 329 terms with glosses and is
too large to read whole — grep it, then open only the category file a term
belongs to; each of the six is small enough to read directly. And the 雪茄 123
and Cigar Aficionado routes are live lookups, so prefer the cached Cigar Capitol
files when the question is general enough for them to answer.
