---
layout: post_bilingual
title: "Heat Resilience in Sight: Is Street Shade Enough for the Local Climate?"
title_zh: 视觉中的热韧性：街道的遮阴够不够应对当地气候？
title_en: "Heat Resilience in Sight: Is Street Shade Enough for the Local Climate?"
date: 2026-12-12
description: Comparing what streets supply against what the climate demands, across eight cities and twelve months.
description_zh: 把街道能提供的热防护和当地气候的需求放在一起比较：八个城市，十二个月。
categories: research
tags: [urban comfort, SVI, climate, perception]
permalink: /blog/2026/heat-resilience/
giscus_comments: true
related_posts: false
default_lang: en
content_zh: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2026_heat_resilience.gif" alt="Heat Resilience in Sight" style="width: 60%; max-width: 360px;"/>
  </p>

  这篇论文是我们在 NeurIPS 2026 *Tackling Climate Change with Machine Learning* workshop 上展示的海报工作。它接着 [Thermal Comfort in Sight](/blog/2025/thermal-comfort/) 往下走了一步：之前我们能从街景图片里估计一条街"能提供多少热防护"，这次想回答的是，这些防护对当地的气候来说够不够。

  - [arXiv](https://arxiv.org/abs/2612.25211) · [PDF](https://arxiv.org/pdf/2612.25211)
  - [OpenReview](https://openreview.net/forum?id=zmg2Ra1TEf) · [NeurIPS 页面](https://neurips.cc/virtual/2026/174453)
  - [代码 (GitHub)](https://github.com/Sijie-Yang/Heat-Resilience-In-Sight)
  - [讲解视频 (SlidesLive)](https://slideslive.com/39087538)

  ## 一个容易被忽略的问题

  用街景做热环境研究，一般是看树、遮阴、天空开敞度这些视觉要素，然后给街道打分。但同样一个高分，在墨尔本和在新加坡意义完全不同。温带城市一条中等遮阴的街道可能已经足够，热带城市同样的街道可能还远远不够。如果只按街道"长什么样"给城市排名，其实混淆了两个问题：街道本身提供了多少防护，以及当地气候需要多少防护。

  ## HRIS 怎么做

  我们把这两件事分开算，再放到同一把尺子上比较。

  **供给。** 用已发表的 Thermal Comfort in Sight 模型，从每张街景图片估计一个 0 到 5 的热可供性（thermal affordance）分数。这个分数只看街道本身，不输入天气。

  **需求。** 对每个城市，用 2015 到 2024 年 ERA5-Land 的逐小时气象数据计算 UTCI（通用热气候指数），取每天白天的最高值，再统计每个月平均超出 26°C 的程度，作为这个城市这个月的热需求。

  **比较。** 我们以香港夏季（6 到 8 月）作为参照，把热需求换算到同一个 0 到 5 的分数上，得到"需要多少热可供性"。街道热韧性（streetscape heat resilience, SHR）就是供给减去需求：正数表示高于参照水平，负数表示不足。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-12-12/hris-concept.png" alt="HRIS framework" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>HRIS：街道供给与气候需求，SHR 是两者之差。</em></p>

  ## 发现了什么

  我们在八个城市计算了 892,466 张街景图片：墨尔本、纽约、东京、香港、开普敦、约翰内斯堡、新加坡和里约热内卢。

  只看供给，新加坡最高（1.96），墨尔本其次（1.86），香港第三，开普敦最低。看起来墨尔本和新加坡差不多。但加入气候需求之后，排序完全变了：新加坡全年的 SHR 只有 +0.08，基本处在参照线上；里约全年为负（-0.19），1 月份 88% 的街景都低于需求。墨尔本即使在 1 月也保持在 +0.79。开普敦和约翰内斯堡街道供给偏低，但气候温和，所以整体仍有余量。东京和纽约在 7 月也会跌到零以下。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-12-12/hris-monthly-shr.png" alt="Monthly SHR by city" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>各城市逐月 SHR。红色表示街道供给低于气候需求。</em></p>

  我们也比较了更简单的指标，比如绿视率和"1 减天空比例"。在城市平均层面，它们和我们的分数排序相近；但到了街道层面，差别很大。比如在纽约，两种指标各自标出约 30% 的街区"不足"，但标出的是不同的街道。

  在升温 1.5°C 和 2.5°C 的压力测试中（保持街道供给不变），新加坡和里约的缺口明显扩大，而香港、墨尔本、约翰内斯堡和开普敦全年仍为正。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-12-12/hris-shortfall-clusters.png" alt="Hottest-quarter shortfall clusters" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>最热季度的不足聚集区（北半球 6 到 8 月，南半球 12 到 2 月）。</em></p>

  ## 需要说清楚的地方

  SHR 是相对于香港夏季参照的一个比较值，正数并不代表"热防护已经足够"。模型本身的误差约 0.4 分，所以像新加坡 +0.08 这样的值，应该理解为"接近参照线"，而不是明确的盈余或缺口。舒适度标签目前只来自新加坡，城市级的气候需求也没有考虑每条街的局部暴露。所以这些地图更适合当作一张"优先去实地测量"的清单，而不是结论。

  ## 接下来

  我们计划在气候差异大的城市（先从香港、东京和墨尔本开始）做同样的成对比较调查，并请当地规划师对照自己的经验评价这些地图。有了多城市标签，就可以训练一个以气候为条件的供给模型，并用留一城市的方式检验它能不能迁移。

  感谢所有合作者，也感谢 Filip 的指导。代码已开源，欢迎试用和交流。

  ## 引用

  Yang, S., Chong, A., Liu, P., Li, W., Wei, X., Li, J., Sun, H., García, D. R., & Biljecki, F. (2026). Heat Resilience in Sight: Climate-conditioned thermal affordance of streetscapes across cities and seasons. *NeurIPS 2026 Workshop on Tackling Climate Change with Machine Learning*. [arXiv:2612.25211](https://arxiv.org/abs/2612.25211)
content_en: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2026_heat_resilience.gif" alt="Heat Resilience in Sight" style="width: 60%; max-width: 360px;"/>
  </p>

  This paper is our poster at the NeurIPS 2026 workshop on *Tackling Climate Change with Machine Learning*. It takes one step on from [Thermal Comfort in Sight](/blog/2025/thermal-comfort/). There, we estimated from street view images how much heat protection a street offers. Here, we ask whether that protection is enough for the local climate.

  - [arXiv](https://arxiv.org/abs/2612.25211) · [PDF](https://arxiv.org/pdf/2612.25211)
  - [OpenReview](https://openreview.net/forum?id=zmg2Ra1TEf) · [NeurIPS page](https://neurips.cc/virtual/2026/174453)
  - [Code (GitHub)](https://github.com/Sijie-Yang/Heat-Resilience-In-Sight)
  - [Talk (SlidesLive)](https://slideslive.com/39087538)

  ## The question that gets skipped

  Street view studies of heat usually score streets by what is visible: trees, shade, open sky. But the same high score means different things in Melbourne and in Singapore. A moderately shaded street may be plenty in a temperate city and far from enough in a humid tropical one. Ranking cities by how their streets look mixes two questions: how much protection the street provides, and how much protection the climate requires.

  ## How HRIS works

  We compute the two separately and then put them on the same scale.

  **Supply.** The published Thermal Comfort in Sight model gives each street view image a thermal affordance score from 0 to 5. It looks only at the street and takes no weather input.

  **Demand.** For each city we take hourly ERA5-Land weather for 2015 to 2024, compute UTCI (the Universal Thermal Climate Index), take each day's daytime maximum, and average how far it exceeds 26°C in each month. That is the city's heat demand for that month.

  **Comparison.** Using the Hong Kong summer (June to August) as a reference, we map demand onto the same 0 to 5 score, giving the thermal affordance a street would need. Streetscape heat resilience (SHR) is supply minus that requirement. Positive values are above the reference; negative values are a shortfall.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-12-12/hris-concept.png" alt="HRIS framework" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>HRIS: street supply against climate demand. SHR is the margin between them.</em></p>

  ## What we found

  We scored 892,466 street view images across eight cities: Melbourne, New York, Tokyo, Hong Kong, Cape Town, Johannesburg, Singapore and Rio de Janeiro.

  On supply alone, Singapore is highest (1.96), Melbourne close behind (1.86), Hong Kong third and Cape Town last, so Melbourne looks almost as well protected as Singapore. Adding climate demand changes the picture. Singapore's annual SHR is only +0.08, right at the reference line. Rio is negative over the year (-0.19), and in January 88% of its views fall short. Melbourne stays at +0.79 even in January. Cape Town and Johannesburg supply less, but their milder climates keep them in surplus. Tokyo and New York also dip below zero in July.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-12-12/hris-monthly-shr.png" alt="Monthly SHR by city" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Monthly citywide SHR. Red means street supply is below climate-adjusted demand.</em></p>

  We also tried simpler indicators, green view fraction and one minus sky fraction, calibrated the same way. They rank cities much like our score, but they disagree at street level. In New York, for example, our score and green view each flag about 30% of hexagons as short, but on different streets.

  In warming tests (+1.5°C and +2.5°C, with street supply held fixed), the gaps in Singapore and Rio widen, while Hong Kong, Melbourne, Johannesburg and Cape Town stay positive over the year.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-12-12/hris-shortfall-clusters.png" alt="Hottest-quarter shortfall clusters" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Shortfall clusters in the hottest quarter (June to August in the north, December to February in the south).</em></p>

  ## What it does not say

  SHR is relative to a Hong Kong summer benchmark, so a positive value does not mean heat protection is adequate. The supply model's error is about 0.4 score units, so a value like Singapore's +0.08 means "near the benchmark", not a clear surplus or deficit. Comfort labels so far come only from Singapore, and citywide demand ignores how exposed each street is. The maps are best read as a first list of places to measure in the field, not a verdict.

  ## Next steps

  We plan to run the same pairwise survey in climatically different cities, starting with Hong Kong, Tokyo and Melbourne, and to ask local planners to check the maps against what they know. With labels from several cities we can train a climate-conditioned supply model and test whether it transfers by leaving one city out.

  Thanks to all co-authors, and to Filip for his guidance. The code is open, and I am happy to hear from anyone who tries it.

  ## Citation

  Yang, S., Chong, A., Liu, P., Li, W., Wei, X., Li, J., Sun, H., García, D. R., & Biljecki, F. (2026). Heat Resilience in Sight: Climate-conditioned thermal affordance of streetscapes across cities and seasons. *NeurIPS 2026 Workshop on Tackling Climate Change with Machine Learning*. [arXiv:2612.25211](https://arxiv.org/abs/2612.25211)
---
