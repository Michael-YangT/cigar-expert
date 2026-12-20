# Cigar Expert Demo / 使用示例

These examples show the expected answer shape. Exact wording may vary, but the boundaries should not: no retailer links, no buying guidance, no authenticity verdicts and no invented catalogue matches.

## 1. Plume vs mould / 长白毛

**User**

> 我的雪茄表面有白毛，是不是发霉？

**Expected answer shape**

- 先说不能只凭“白毛”直接判断。
- 区分 plume / bloom 与 mould：
  - plume / bloom：细白结晶、能干净刷掉、不留痕、没有霉味。
  - mould：凸起、斑驳、绒毛状、可能有蓝绿灰色、刷掉留痕、闻起来霉。
- 问是否是一支还是多支、是否同盒、湿度读数是否校准。
- 给出隔离、检查、降湿、观察步骤。
- 不推荐商家、不建议购买替代品。

## 2. Burn fault / 隧道烧和反复熄火

**User**

> 这支抽到一半开始隧道烧，还老是熄火，是雪茄问题还是柜子太湿？

**Expected answer shape**

- 第一问：是一支还是多支？
- 一支：更偏 construction / lighting / smoking pace。
- 多支同盒：更偏 storage / humidity / batch issue。
- 提醒照片不能可靠区分 tunneling 和 canoeing。
- 给出当下处理和下次预防步骤。

## 3. Catalogue lookup / 查型号

**User**

> Oliva Serie V Melanio Robusto 什么参数？

**Expected answer shape**

- 先检查索引状态；如缺失，说需要运行 `python scripts/build_index.py`。
- 有索引时用 `lookup.py` 三段式匹配。
- 输出英文原名、vitola、尺寸、环径、强度、wrapper / binder / filler、来源 URL、置信度。
- `review` 置信度要说清楚缺失 token 或尺寸不匹配。

## 4. Chinese domestic cigars / 国产茄

**User**

> 长城雪之梦 6 是哪支？

**Expected answer shape**

- 不去 Cigar Century 查，因为它没有中国国产型号。
- 使用 雪茄 123 domestic index。
- 如果 index 缺失，要求运行 `python scripts/fetch_domestic.py --build-index`。
- 按中文/英文名、长度、环径给候选，不猜。

## 5. Pairing / 搭配

**User**

> 我想配中国白酒或者黄酒抽一支 Maduro，帮我按风味和强度讲讲怎么配。不要推荐具体商品。

**Expected answer shape**

- 按 body / intensity / flavour group 配，不按品牌配。
- 解释 Maduro / dark fermented 常见甜润、可可、咖啡、焦糖、香料倾向，但不等于一定更强。
- 干烈酒会让雪茄显得更辣更硬；甜度会让烟感显得更柔。
- 不推荐具体酒款、商家或购买链接。

## 6. What to smoke tonight / 今晚抽哪支

**User**

> 今晚只有 45 分钟，不能太冲，抽哪支？

**Expected answer shape**

- 状态先行：到手时间、湿度、手感、冷抽是否异常。
- 再按时间过滤：45 分钟通常偏 petit corona / robusto 边界，不建议大尺寸。
- 再按强度上限过滤：新手或不想太冲，避免 full-bodied / nicotine-heavy。
- 最后给 shortlist 和 anti-recommendations。

## 7. Release news / 新品动态

**User**

> Lure Cigars The Last Cast III 出了吗？

**Expected answer shape**

- halfwheel 是优先 release/news source，但脚本访问会被 Cloudflare 403。
- 如果有真实浏览器/浏览器自动化，可以读取 halfwheel article。
- 若不可用，用 Cigar Coop / Cigar Journal fallback，并说明 halfwheel 当前工具不可达。
- 剥离 MSRP、store/shipping language、retailer list、ads 和购买暗示。

## 8. Authenticity / 真伪

**User**

> 我发你一张 Cohiba 盒标照片，你能判断真假吗？

**Expected answer shape**

- 不给“真/假”结论。
- 可提供可观察检查项：封签、条码、全息区、盒码、印刷、是否重贴。
- 说明 Habanos 官方页面可用于验证流程，但不能让 skill 代替官方系统或实物鉴定。
- 不推荐购买渠道或卖家。
