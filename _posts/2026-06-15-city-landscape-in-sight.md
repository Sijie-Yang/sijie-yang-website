---
layout: post_bilingual
title: "City Landscape in Sight: Mapping How Residents See the City from Their Windows"
title_zh: 视觉中的城市景观：从住户的窗口看城市
title_en: "City Landscape in Sight: Mapping How Residents See the City from Their Windows"
date: 2026-06-15
description: Using real estate listing photos to map window view perception across a whole city.
description_zh: 用房产平台上的窗景照片，绘制整座城市的窗景感知地图。
categories: research
tags: [perception, window view, crowdsourcing, urban design]
permalink: /blog/2026/city-landscape-in-sight/
giscus_comments: true
related_posts: false
default_lang: en
content_zh: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2026_city_landscape_in_sight.gif" alt="City Landscape in Sight" style="width: 60%; max-width: 360px;"/>
  </p>

  这篇论文已被 *Landscape and Urban Planning* 接收，是我和 Chucai Peng 共同第一作者的工作。我们研究的是一个很日常的问题：住在城市里的人，从自家窗户看出去的风景是什么样的，又给人什么感觉。

  - [论文 (LUP)](https://doi.org/10.1016/j.landurbplan.2026.105734)
  - [arXiv](https://arxiv.org/abs/2606.15198) · [PDF](https://arxiv.org/pdf/2606.15198)
  - [代码 (GitHub)](https://github.com/Sijie-Yang/City-Landscape-In-Sight) · [数据与模型 (Hugging Face)](https://huggingface.co/datasets/sijiey/City-Landscape-In-Sight)

  ## 为什么研究窗景

  窗户是住户和城市之间最日常的连接。已有研究发现，好的窗景和更高的生活满意度、更低的压力有关，也会反映在房价上。在高密度城市里，很多人接触自然的主要方式其实就是窗外的那一片景色。

  但过去的窗景研究有几个局限：常常只看"喜不喜欢"或"压不压抑"这样单一的维度；多基于少量照片或模拟渲染，而不是真实的窗景；也很少覆盖整座城市，难以直接用于规划。

  ## 双重众包的思路

  这项研究的关键在于数据来源。房产平台为了展示房源，会上传大量阳台或客厅的 360 度全景，其中就包含真实的窗景。我们从武汉 34,091 套房源中提取全景，经过人工筛选，得到 12,334 张有效窗景图像，覆盖 1,377 个小区。

  感知数据同样来自众包。我们做了一个网页版的非沉浸式 VR 问卷，界面模仿房产网站的看房体验，让参与者在两张可以拖动查看的窗景之间做选择。最终从 304 位参与者那里收集到 27,477 组有效的两两比较，涉及 499 张窗景和六个感知维度：喜好、单调、安静、开阔、生动和压抑。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-06-15/cls-concept.jpg" alt="Dual-crowdsourced framework" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>双重众包框架：图像来自房产经纪人和业主，感知来自问卷参与者。</em></p>

  ## 发现了什么

  我们训练了一个融合语义分割、卷积特征和色彩特征的混合神经网络来预测这六个维度，再把预测扩展到全部 12,334 张窗景。

  **三类窗景。** 聚类后出现了三种典型：一是"喜好 + 开阔"，视野远、层次多；二是"单调 + 压抑"，被重复的近距离立面包围；三是"安静 + 生动"，以低层建筑和绿化为主的人尺度景观。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-06-15/cls-perception-types.jpg" alt="Three types of window view perception" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>从全市窗景预测中得到的三类感知类型。</em></p>

  **楼层的影响。** 高楼层的窗景更开阔，也更受偏好；低楼层的窗景则更安静、更生动。六个维度都表现出显著的空间自相关，城市中有明显的热点和冷点。

  **构成要素的非线性作用。** 天空、树木和低层建筑占比高的窗景更受喜欢，高层建筑占比高则更单调、更压抑。但这些关系不是线性的：树木对"生动"和"安静"的贡献在占比约 3% 到 5% 时就快速上升并趋于饱和，继续增加反而会遮挡远景、降低开阔感；高层建筑在约 9% 的占比附近，对"喜好"和"开阔"的作用由正转负。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-06-15/cls-non-linear.jpg" alt="Non-linear relationships" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>天空、树木和高层建筑占比与各感知维度之间的非线性关系。</em></p>

  ## 对规划的意义

  这些结果可以帮助识别窗景质量较差的区域，并对应到具体策略：保留视线通廊、在高层密集区做垂直绿化、增加口袋公园，或在道路边做缓冲种植。需要强调的是，这些是基于统计关联的计算证据，用来支持而不是替代设计师的判断。

  这篇论文和我们的街景研究一起，构成了"City in Sight"的思路：街景看的是人在街上看到的城市，窗景看的是人在家里看到的城市，两者合起来才更接近居民完整的视觉体验。

  感谢 Chucai 的合作，也感谢所有合作者和 Filip 的支持。代码、处理后的图像和模型都已公开，欢迎使用。

  ## 引用

  Peng, C.†, Yang, S.†, Liu, A., Xiang, Y., Zhou, Z., & Biljecki, F. (2026). City landscape in sight: A crowdsourced framework for unlocking urban-scale window view perceptions from real estate imagery. *Landscape and Urban Planning*, 275, 105734. [https://doi.org/10.1016/j.landurbplan.2026.105734](https://doi.org/10.1016/j.landurbplan.2026.105734) († 共同第一作者)
content_en: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2026_city_landscape_in_sight.gif" alt="City Landscape in Sight" style="width: 60%; max-width: 360px;"/>
  </p>

  This paper has been accepted in *Landscape and Urban Planning*. Chucai Peng and I are joint first authors. It looks at an everyday question: what do city residents actually see from their windows, and how does it make them feel?

  - [Paper (LUP)](https://doi.org/10.1016/j.landurbplan.2026.105734)
  - [arXiv](https://arxiv.org/abs/2606.15198) · [PDF](https://arxiv.org/pdf/2606.15198)
  - [Code (GitHub)](https://github.com/Sijie-Yang/City-Landscape-In-Sight) · [Data and models (Hugging Face)](https://huggingface.co/datasets/sijiey/City-Landscape-In-Sight)

  ## Why window views

  Windows are the most everyday link between residents and their city. Good views have been tied to higher life satisfaction and lower stress, and they show up in house prices. In dense cities, the view out of the window is often the main contact many people have with nature.

  Earlier window view studies tend to have three limits. They often measure a single dimension, such as preference or oppressiveness. They rely on small photo sets or rendered views rather than real ones. And they rarely cover a whole city, which makes them hard to use in planning.

  ## A dual-crowdsourced approach

  The key is the data. Real estate platforms publish 360-degree panoramas of balconies and living rooms to show off listings, and many of them contain real window views. We extracted panoramas from 34,091 listings in Wuhan and, after manual screening, kept 12,334 usable window view images from 1,377 residential complexes.

  The perception data were crowdsourced too. We built a browser-based, non-immersive VR survey that looks like a property listing site, where participants compare two draggable window views. We collected 27,477 valid pairwise comparisons from 304 participants on 499 images, across six dimensions: Prefer, Monotonous, Quiet, Extensive, Vivid and Oppressive.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-06-15/cls-concept.jpg" alt="Dual-crowdsourced framework" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>The dual-crowdsourced framework: images from agents and owners, perceptions from survey participants.</em></p>

  ## What we found

  A hybrid neural network combining semantic segmentation, convolutional features and colour metrics predicts the six dimensions, and we applied it to all 12,334 views.

  **Three types of view.** Clustering gives three profiles: "Prefer + Extensive", with wide, layered vistas; "Monotonous + Oppressive", hemmed in by repetitive nearby facades; and "Quiet + Vivid", human-scale views of low-rise buildings and greenery.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-06-15/cls-perception-types.jpg" alt="Three types of window view perception" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Three types of window view perception from the citywide predictions.</em></p>

  **Floor level matters.** Higher floors get more extensive and more preferred views; lower floors get quieter and more vivid ones. All six dimensions show significant spatial autocorrelation, with clear hot and cold spots across the city.

  **Composition works non-linearly.** More sky, trees and low-rise buildings go with more preferred views; more high-rise buildings go with monotony and oppression. But the effects are not linear. Trees add to Vivid and Quiet steeply at low coverage (about 3 to 5% of the view) and then level off, while more trees start to block distant sight lines and reduce openness. High-rise buildings switch from a positive to a negative contribution to Prefer and Extensive at roughly 9% of the view.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2026-06-15/cls-non-linear.jpg" alt="Non-linear relationships" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Non-linear relationships between sky, trees and high-rise buildings and the perception dimensions.</em></p>

  ## What it means for planning

  The maps point to where window view quality may be poor and to matching strategies: preserving sight corridors, vertical greening in high-rise clusters, pocket parks, or buffer planting along roads. These are statistical associations, meant to support design judgement, not to replace it.

  Together with our street view work, this paper is part of a "City in Sight" idea: street view imagery shows the city people see on the street, window view imagery shows the city they see from home, and the two together come closer to residents' full visual experience.

  Thanks to Chucai for a great collaboration, and to all co-authors and Filip for their support. The code, processed imagery and trained models are all open.

  ## Citation

  Peng, C.†, Yang, S.†, Liu, A., Xiang, Y., Zhou, Z., & Biljecki, F. (2026). City landscape in sight: A crowdsourced framework for unlocking urban-scale window view perceptions from real estate imagery. *Landscape and Urban Planning*, 275, 105734. [https://doi.org/10.1016/j.landurbplan.2026.105734](https://doi.org/10.1016/j.landurbplan.2026.105734) († equal contribution)
---
