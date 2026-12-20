# Data Sources / 数据源手册

Seven candidate sites were assessed by fetching them and inspecting real pages.
The verdicts below are what the fetches showed, not reputation.

## Recommended

### Cigar Century — cigarcentury.com

Primary source for cigar specifications. Around 19,191 English product records.

Each record provides origin, manufacturer, wrapper, binder, filler, vitola,
box-pressed flag, flavours, length, ring gauge, colour, strength, and separate
specialised and user ratings. That set of fields repairs several gaps in a typical
ledger at once.

- Faceted by country, rating band, price band, strength, flavour, vitola and wrapper
- Stable URLs: `/en/cigars/<brand>-<line>-<vitola>`, `/en/brand/<slug>`, `/en/country/<slug>`
- `robots.txt` permits the site and its sitemap
- **No usable search endpoint** — `?s=` returns the homepage, `?page=` is ignored.
  Use the index built by `scripts/build_index.py`
- Brand pages list only ~12 products before paginating, so they are not a
  complete substitute for the sitemap index

Known weakness: many records carry no rating at all, so absence of a score means
nothing rather than meaning low quality.

### Cigar Capitol — cigarcapitol.com

Highest content quality of the seven. A reference work rather than a review site,
and explicit that this is deliberate. Every record carries a confidence level —
verified, reported or estimated — and undisclosed blend components are marked as
undisclosed rather than guessed. That discipline matches this skill's refusal to
guess.

- Dictionary: 329 terms in 11 categories, each with pronunciation, definition,
  why it matters, a real usage sentence and related terms
- Tobacco Atlas: 33 growing regions covering soil, elevation, seed and how the
  leaf behaves
- Also city histories, a brand/factory encyclopedia, and a 90-cigar catalog
- URLs need a trailing slash: `/dictionary/<slug>/`
- The index page lists every term with a short gloss, so full discoveries take
  one request — `scripts/fetch_capitol.py` works that way rather than walking a
  hardcoded slug list

Terms are spread across categories in a way that defeats guessing. Six of the
eleven carry exactly what this skill answers, and all 183 are cached locally:

| Category | Terms | Answers |
|---|---|---|
| Storage & Aging | 19 | humidity, beetles, calibration, storage failures |
| Growing & Terroir | 33 | why a region's leaf behaves as it does |
| Tobacco & Leaf | 39 | wrapper varieties, decided by fermentation level |
| Production & Curing | 36 | fermentation stages, including Plume vs Mold |
| Anatomy | 36 | wrapper / binder / filler / priming grades |
| Flavor & Tasting | 20 | strength, body, finish, pairing |

`Plume vs Mold` sits under Production & Curing, **not** Storage & Aging. Fetching
only the latter silently loses the most-asked storage question, which is exactly
the failure the discovery-driven fetch now avoids.

All 329 terms, including the five uncovered categories, are indexed offline in
`capitol-index.md`. This is the offline backbone.

### Cigar Aficionado — cigaraficionado.com

The most authoritative scoring in the industry, on a 100-point scale from blind
panel tastings. Also the annual Top 25 and Cigar of the Week.

A rating page yields score, length, ring gauge, strength, wrapper / binder /
filler, country, the panel's tasting note, and earlier review scores for the same
cigar — the last being the most useful part, since scores drift across release
years.

- Rating URLs follow `/ratings/<id>/name/<slug>` and fetch cleanly
- Content skews to new releases and lifestyle features, so coverage of older or
  obscure lines is thin

**Constraints are real, and `fetch_rating.py` is built around them.**

- `robots.txt` disallows `/search` and `/ratings/search*`, and lists several AI
  user-agents as disallowed outright. So this is a **single-page tool**: one URL
  per invocation, never a crawl, never a sitemap walk.
- There is no local index of their IDs. Find a URL with an ordinary web search —
  `site:cigaraficionado.com/ratings <brand> <model>` — which costs one request
  instead of thousands.
- Every rating page prints an MSRP. It is stripped before output, along the same
  line as `lookup.py`, because this skill gives no commercial guidance.

Use it for scores and tasting notes, not for basic specifications.

### 雪茄 123 — xuejia123.com

The only Chinese-language source here, and the only one covering domestic Chinese
brands. Declared coverage: 27 Cuban brands / 264 vitolas, 28 non-Cuban brands /
212 vitolas, 4 domestic brands / 105 vitolas, a 1,224-entry scoring archive across
three publications, and a 577-entry limited-edition chronicle from 1960 onwards.

Also carries the most practical authentication material available — box seals,
barcode checks, and cut-open comparisons.

**Verified structure.** `fetch_domestic.py --build-index` walks 雪茄数据库 and
returns 1,767 detail pages in three sections — 国产 143, 古巴 1,084, 非古 540 —
discovered from 156 listing pages. The three section landing pages link only a
fraction of that; reaching the rest requires walking parent directories upward
from the pages already in hand, which is what the script does.

Detail pages are markedly better structured than most reference sites. Each gives
品牌, 系列, 工艺, 尺寸, 浓度, 包装, 产地, then free-text 原料配方, 风味品鉴 and
综合评价 blocks. The 尺寸 line packs length in mm, ring gauge, vitola name and
smoking time into one string, so `fetch_domestic.py --detail` splits those out
separately — which is precisely what makes it usable for identifying a cigar
whose label has been lost.

**Filtering is mandatory.** The same pages mix in large volumes of SEO filler
("XX 雪茄 2026 价格走势分析", "抖音热销爆款榜单"). Treat only the encyclopaedia,
chronicle and authentication sections as reference material.

Treat it as the authority for domestic brands specifically. Cigar Century holds no
Chinese domestic models at all, so for 长城、黄鹤楼、王冠、泰山 this is not a
fallback — it is the only source.

### halfwheel — halfwheel.com

Daily industry news: releases, set pricing, regional editions, festivals, plus a
weekly roundup. New lines surface here weeks or months ahead of any database, so
it answers "does this cigar exist?" when every catalogue lookup comes back empty.

Use it for what is new. It is not a specification database and should not be used
for one, and its retail prices are not relayed by this skill.

**Every plain HTTP/script request is blocked.** The site sits behind a Cloudflare
managed challenge: `/`, `/feed/`, `/wp-json/`, `/sitemap_index.xml` and
`/robots.txt` return 403 to plain HTTP clients, with or without browser-grade
headers. No amount of header tuning fixes this, and retrying only gets the
address noticed.

**A real browser can read it.** The 2026-12-20 browser survey opened the homepage
and article pages through Edge/CDP and extracted current titles and article text.
Useful stable URLs are:

- `https://halfwheel.com/` — latest posts in a real browser
- `https://halfwheel.com/date/YYYY/MM/DD/` — everything published that day
- `https://halfwheel.com/<post-slug>/<post-id>/` — one article
- `https://halfwheel.com/?s=<term>` — site search, browser only

Prefer article pages or the date archive over scripted search. Strip MSRP, store
or shipping language, ads, retail sponsor links and purchase implications from
answers. If only script/web-fetch access is available and it cannot reach the
site, fall back to Cigar Coop / Cigar Journal and state that halfwheel was not
reachable from the available tool.

`fetch_news.py` encodes the script side of this. It tries once, detects the
challenge, and returns `status: blocked` with browser URL patterns attached. Treat
that output as the answer, not as something to retry past. Cached pages are not
shipped, since news ceases to be news.

### Habanos S.A. — habanos.com

Official source for Cuban Habanos brand context, vitolario, special productions,
world launches, events and authenticity-check instructions. The homepage and
Spanish vitolario/authenticity pages were fetchable during the 2026-12-20 survey;
the English brand page connection closed unexpectedly, so Spanish URLs may be the
more reliable route.

Use it for official Cuban context when available:

- brand/release background for Cuban Habanos lines
- vitolario and official terminology
- special productions, festivals and world-launch context
- official authentication-check procedure descriptions

Do **not** use Habanos to give a genuine/fake verdict on a specific cigar. It can
tell the user where and how official verification works; it does not let this
skill authenticate a cigar from a message or photo. Do not use its "where to buy"
or retail concept pages for purchase guidance.

### Cigar Coop — cigar-coop.com

Industry news and release source with stable category pages and article bodies.
The 2026-12-20 survey verified the news archive and sampled current release/news
articles. It is useful as a secondary release-confirmation source, especially for
boutique and U.S.-market brands, and as a lead when halfwheel is blocked or when
a second industry source is needed.

Use it for release/news context only: brand departures, limited editions,
production counts, blend announcements, PCA/news boards and industry reports.
SRP/MSRP, retailer lists, store exclusives, sponsor/advertising material and
shopping implications are commercial contamination. Cigar Coop may publish them
in otherwise useful articles; those fields stay out of this skill's answers. If
the user asks where to buy, do not provide search terms, retailer names,
retailer-list summaries, price references, stock checks or "how to find a seller"
steps. Offer only non-commercial alternatives such as release background,
reference-confirmed blend/spec fields, storage or selection criteria.

### Cigar Journal — cigarjournal.com

International cigar media covering news, releases, industry events, Cigar Trophy,
Top 25 and ratings/awards. The homepage, news archive and sampled article pages
were fetchable during the 2026-12-20 survey. It is useful for European/international
industry context, interviews, releases and non-Cigar-Aficionado award/rating
systems.

Use it as a secondary industry-media source. Do not average Cigar Journal awards
or ratings with Cigar Aficionado scores; cite the system by name. Strip webshop,
subscription, advertising and Best Buy/purchase framing.

## Restricted

### Developing Palates — developingpalates.com

Structured review site for cigars, beer and spirits. The homepage, cigar-review
archive, a sampled cigar review and the scoring-system page were fetchable during
the 2026-12-20 survey. The useful part is tasting structure: first/second/final
third, burn, draw, construction, strength, body and overall impressions.

Use it only as a restricted tasting-note source:

- Good for flavour progression and construction impressions when the user asks
  for subjective tasting context and no higher-grade tasting note is available.
- Its scoring system is its own system; do not convert it into a 100-point score
  or average it with Cigar Aficionado.
- Do not use review notes as authoritative specifications. Wrapper, binder,
  filler, dimensions and country still require catalogue/reference sources.
- Strip price, purchase and affiliate-style context if present.

### Cigar Sense — cigarsense.com

Deliberately does not rate cigars. Builds a sensory profile instead, using an
ISO-based method and a trained panel, then recommends against that profile.

The approach is sound and the reasoning is published openly, but the useful part
is gated. Only articles are public; taste mapping needs an account.

Fine to draw on for tasting methodology. Not usable as a queryable data source.

### TimeCigar articles — timecigar.com/sc/articles

Chinese-language article archive on an e-commerce site. The three article-list
pages available at review time (`/sc/articles`, `?page=2`, `?page=3`) were
inspected, and several article pages were sampled directly. The archive contains
useful Chinese explanatory material: wrapper / binder / filler introductions,
wrapper colour and fermentation, small-cigar aging, seasonal storage, lighting
etiquette, ash and burn-fault interpretation, Chinese-drink pairing, brand
backgrounds and lifestyle pieces. See `timecigar-articles.md` for the reviewed
article themes and contamination checklist.

Use it only as a **restricted auxiliary source**:

- Good for Chinese wording, beginner-friendly explanations, lifestyle pairing
  context and prompts that ask for a readable narrative rather than a data sheet.
- Useful article themes include 茄衣, 茄套, 茄芯, 发酵工艺, 小雪茄醇养, 夏季/冬季养护,
  隧道烧/斜烧/熄火, 灰烬判断, Maduro, 厄瓜多尔遮荫茄衣, 点燃礼仪 and 中国酒搭配.
- Do **not** use product pages, price, stock,会员 benefits, purchase buttons,
  shopping links, rankings, merchant recommendations or retail claims.
- Do **not** use it for authoritative specifications, ring gauge, vitola identity,
  100-point scores, release confirmation or storage hazard thresholds when a
  reference source above can answer.
- If it conflicts with Cigar Capitol, Cigar Century, Cigar Aficionado, 雪茄 123 or
  halfwheel, use the higher-grade source and mention the conflict only if it
  affects the user's decision.

Reason for restriction: the site identifies itself as a cigar shopping platform
and every article page ships with navigation and commercial calls to action such
as 新品登场, 补货, 商品, 价格, 会员 and 立即购买. The article text can help the skill
sound natural in Chinese; the surrounding commerce must not enter answers.

### NiceCigar articles — nicecigar.com/case/list

English article archive on an online shop. The seven article-list pages available
at review time (`?page=1` through `?page=7`) were inspected, and several article
bodies were sampled directly: aroma mingling in humidors, packaging and storage,
common humidor problems, mouldy humidor recovery, binder tobacco, strength and
Mexican tobacco provenance. See `nicecigar-articles.md` for the reviewed article
themes and contamination checklist.

Use it only as a **restricted auxiliary source**:

- Good for English article-topic leads and explanatory phrasing around humidor
  problems, packaging/storage, wrappers, binder, strength, cutting etiquette,
  aging and terroir.
- Many ranking articles summarize Cigar Aficionado, halfwheel or Cigar Snob lists;
  treat them only as hints to find the original source.
- Do **not** use product pages, prices, discounts, sale banners, lowest-price
  claims, shopping links, stock, merchant recommendations or product navigation.
- Do **not** use it for authoritative specifications, 100-point scores, release
  confirmation, storage hazard thresholds, discard decisions or restoration
  procedures unless corroborated by a higher-grade source.

Reason for restriction: the site identifies itself as `NiceCigar - Cigar Online
Shop`, and its pages include product-category navigation and promotional banners.
The article text can help identify a topic; the commercial frame must not enter
answers.

## Rejected

### Cigar Directory — cigar.directory

Do not use. Two defects found directly:

- Its top-ranked list is tied at 5.0 across all ten entries, giving no separation
  and therefore no information
- It records a 178 mm cigar as `178"` — the length is printed in inches

Fewer fields than Cigar Century and lower reliability. Adding it to the source
set risks writing wrong values into a ledger, so it is excluded.

## Source grades / 源等级

Every figure this skill reports carries a grade. The grade decides how the answer
is worded, so grade first, then answer.

| 等级 | Covers | Usage |
|---|---|---|
| **A** | A measured field read from a retrieved page — Cigar Century spec fields, Cigar Aficionado panel score and its per-year review table, 雪茄 123 detail pages restricted to the encyclopaedia, chronicle and authentication sections | State as fact. Name the site and the field. |
| **B** | Editorial reference with a declared method or its own confidence label — every Cigar Capitol entry (verified / reported / estimated), Cigar Aficionado tasting notes | State with attribution, and carry the source's own confidence label when it has one. |
| **C** | Opinion, trade commentary or promotional copy — halfwheel commentary and pricing talk, brand press material, the SEO sections of 雪茄 123 | Attribute explicitly ("reportedly", "the retailer claims"). Never state as fact. |
| **D** | Anything not tied to a retrieved page — remembered figures, plausible figures, assumed URLs | Never used, never paraphrased, never "rounded" into an answer. |

Two ways grade collapses, both common:

- **A number nobody fetched is grade D.** If no page was retrieved for it this
  session, it does not exist. Saying it in confident prose does not retrieve it.
- **A URL answering 200 upgrades nothing.** Fetch the page, then grade. See the
  traps below for the case where 200 and absence are identical.

## Conflicting sources / 冲突取舍

Sources disagree often, and the disagreement is usually the interesting part.
Never resolve it by blending. **Averaging two incompatible figures invents a third
figure that no source supports.**

1. **Different grades — take the higher.** The lower one is discarded, not carried
   alongside as balance.
2. **Same grade — give both**, each with its source and its number, and say they
   disagree. Still no midpoint.
3. **When the conflict drives a decision** (a hazard threshold, a discard call),
   act on the more conservative number and say plainly which source it came from
   and why it governs. Presenting both and letting the reader guess is not a
   decision.
4. **If only one of the two affects the answer**, say so and drop the noise.

Worked example already encoded in this skill: beetle risk is given as about 22°C
(72°F) by Cigar Capitol and 24°C by private notes. Both are printed, sources
attached, no midpoint offered. Where the question is what to do, the lower
threshold governs, because acting early costs little and acting late costs a
collection.

## Answering with receipts / 回答必须留痕

Any substantive number, term or criterion traced to a source states four things:

1. **The source** — site name and the field or entry it came from
2. **The grade** — A, B or C
3. **When it was retrieved**, or that it came from the offline cache
4. **Its limits** — a field absent from that source is reported as "not recorded
   there", never as absent, never as low

Forbidden substitutes for attribution: "generally accepted", "widely considered",
"industry standard". If it cannot be sourced, it belongs in grade D and does not
get said.

Lookup confidence returned by the scripts is not decoration — it goes in the
answer. A `review` result that reaches the user described as settled has had its
uncertainty laundered away.

## Known traps / 已知坑

Each of these was found by fetching and comparing real pages, not by reading
documentation. They are listed because guessing avoids none of them.

**A Cigar Capitol URL returning 200 does not mean the term exists.** A slug that
is not in the dictionary falls back to the homepage and answers 200. Two tells,
and use the first one:

1. **The page title is `Cigar Capitol — The archive of cigar civilisation`** —
   the site's own homepage title. Real entries answer with a title of the form
   `Dry-Boxing · Cigar Capitol`. This is the reliable test.
2. **The response is byte-identical to what any invented slug returns.** Compare
   against something known-absent, e.g. `zzz-not-a-term`.

Do not gate on an exact byte count. The homepage is around 111 KB but its size
drifts as its content is edited, so a hardcoded length fails later for no visible
reason. Compare against a fresh control request instead. Confirm every term
against `capitol-index.md` before citing it.

**Missing ratings on Cigar Century are not low ratings.** Many records carry no
score. Absence of a score carries no information.

**A missing Cigar Aficionado URL means it was not found.** There is no local
index of their IDs. When no URL is located, say it was not found rather than
supplying one that looks right.

**`status: blocked` from halfwheel is terminal for scripts.** The Cloudflare
challenge blocks plain HTTP/script traffic. Do not retry, do not route through
`/?s=` from a script. Use a real browser or browser automation for halfwheel; if
that is unavailable, fall back to Cigar Coop / Cigar Journal and disclose that
halfwheel was not reachable from the available tool.

**雪茄 123 mixes SEO filler into the same directory** as its reference material.
Titles of the form "XX 雪茄 2026 价格走势分析" or "抖音热销爆款榜单" are not
reference content.

**A vitola name does not predict dimensions.** Corona and Petit Corona both fail
outright against the bands you would infer from their names. Size is looked up or
measured, never derived from the name — which is why `selection-guide.md` keys off
length × ring gauge rather than vitola labels.
