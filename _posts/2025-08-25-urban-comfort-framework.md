---
layout: post_bilingual
title: "Urban Comfort Assessment in the Era of Digital Planning"
title_zh: 数字规划时代的城市舒适度评估
title_en: "Urban Comfort Assessment in the Era of Digital Planning"
date: 2025-08-25
description: What urban comfort means, and a four-step, AI-assisted way to assess it.
description_zh: 城市舒适度是什么，以及一个四步、AI 辅助的评估框架。
categories: research
tags: [urban comfort, SVI, AI, digital planning]
permalink: /blog/2025/urban-comfort-framework/
giscus_comments: true
related_posts: false
default_lang: en
content_zh: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2025_comfort_framework.gif" alt="Urban comfort framework" style="width: 60%; max-width: 360px;"/>
  </p>

  这篇短文是我 6 月在伦敦 UCL East 举办的 CUPUM 2025 上做的口头报告，现在接收稿已放到 arXiv。它讨论的是我很多研究背后的一个基本问题：城市舒适度到底指什么，又该怎么评估。

  - [arXiv](https://arxiv.org/abs/2508.16057) · [PDF](https://arxiv.org/pdf/2508.16057)
  - 相关案例：[Thermal Comfort in Sight](/blog/2025/thermal-comfort/)

  ## 舒适度是一个向量，不是一个分数

  宜居和舒适是城市规划的基本目标。已有很多研究在量化绿视率、热舒适、步行性等因素，但"城市舒适度"本身一直缺少清晰的定义和完整的评估框架。

  我们把城市舒适度分为两大类：**环境舒适**，指人对物理环境的感受，比如热舒适、视觉舒适、声舒适；**社会舒适**，指环境能否支持人的活动需求，比如步行、骑行、可达性和安全感。

  更重要的是，我们认为不应该把这些维度压缩成一个总分，而是把城市舒适度看作一个向量：每个维度单独保留，因为它们会相互影响，而且不同的人、不同的场景对各个维度的重视程度也不同。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-08-25/comfort-dimensions.png" alt="Dimensions of urban comfort" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>城市舒适度的多维框架。</em></p>

  ## 四个步骤

  评估框架分为四步，每一步都有数据支撑：

  1. **舒适度调查**：在选定地点记录环境特征和人的各维度舒适感受；
  2. **舒适度建模**：学习环境与舒适之间的非线性关系；
  3. **规模化预测**：用更大范围的地理数据，把模型推广到整个城市；
  4. **区域验证**：在另一处独立地点再做调查，检验模型是否可靠。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-08-25/comfort-four-steps.png" alt="Four-step assessment framework" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>数据驱动的城市舒适度评估框架。</em></p>

  ## AI 能帮上什么

  AI 在这里的作用主要有几点：用卷积神经网络从卫星和街景图像中提取高维特征；用深度神经网络拟合环境与舒适之间复杂的非线性关系；以及良好的可扩展性，让模型可以覆盖整座城市。落到规划上，就是找到舒适度低、需要优先更新的区域，识别最需要改善的环境要素，并结合时空分析持续跟踪。

  ## 新加坡热舒适案例

  我们以新加坡的热舒适为例走了一遍这四步。第一步没有做传统的现场调查，而是用街景图像做线上视觉评估，大大降低了成本；模型训练后，预测了全岛 92,233 张街景的热舒适水平，并用另外的现场调查做了验证。最终得到的地图可以直接标出街道热舒适较高和较低的区域。这个案例的完整研究就是 [Thermal Comfort in Sight](/blog/2025/thermal-comfort/)。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-08-25/comfort-singapore-map.jpg" alt="Thermal comfort mapping in Singapore" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>新加坡街道热舒适地图。</em></p>

  ## 局限

  这个案例只做了热舒适一个维度，还没有验证完整的多维舒适模型；框架里讨论的 AI 方法也只是一部分，强化学习、生成模型和多智能体系统在舒适度评估中的作用还值得进一步探索。这些也是我后续工作的方向。

  感谢 Binyu 和 Filip 的合作。

  ## 引用

  Yang, S., Lei, B., & Biljecki, F. (2025). Urban comfort assessment in the era of digital planning: A multidimensional, data-driven, and AI-assisted framework. *19th International Conference on Computational Urban Planning and Urban Management (CUPUM 2025)*, London, UK. [arXiv:2508.16057](https://arxiv.org/abs/2508.16057)
content_en: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2025_comfort_framework.gif" alt="Urban comfort framework" style="width: 60%; max-width: 360px;"/>
  </p>

  This short paper is the talk I gave at CUPUM 2025 at UCL East in London in June, and the accepted manuscript is now on arXiv. It addresses a basic question behind much of my work: what urban comfort means, and how to assess it.

  - [arXiv](https://arxiv.org/abs/2508.16057) · [PDF](https://arxiv.org/pdf/2508.16057)
  - The case study in full: [Thermal Comfort in Sight](/blog/2025/thermal-comfort/)

  ## Comfort is a vector, not a score

  Liveability and comfort are basic goals of urban planning. Many studies quantify greenery, thermal comfort or walkability, but urban comfort itself has lacked a clear definition and a complete assessment framework.

  We split urban comfort into two groups. **Environmental comfort** is how people experience the physical environment: thermal, visual and acoustic comfort. **Social comfort** is how well the environment supports what people want to do: walking, cycling, access and a sense of safety.

  More importantly, we argue against collapsing these into one index. Urban comfort is better treated as a vector, with each dimension kept separate, because the dimensions interact and different people and settings weigh them differently.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-08-25/comfort-dimensions.png" alt="Dimensions of urban comfort" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>A multidimensional framework of urban comfort.</em></p>

  ## Four steps

  The assessment framework has four data-supported steps:

  1. **Comfort survey**: record environmental characteristics and people's comfort on each dimension at chosen sites;
  2. **Comfort modelling**: learn the non-linear relationship between environment and comfort;
  3. **Scaling up**: apply the model across the city with wider geospatial data;
  4. **Regional validation**: survey an independent site to check the model.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-08-25/comfort-four-steps.png" alt="Four-step assessment framework" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>The data-driven urban comfort assessment framework.</em></p>

  ## Where AI helps

  AI contributes in a few ways: convolutional networks extract rich features from satellite and street view images; deep networks capture the non-linear link between environment and comfort; and models scale to a whole city. For planning, that means finding low-comfort areas to prioritise for renewal, identifying which elements most need improving, and tracking change over time.

  ## A Singapore case on thermal comfort

  We walked through the four steps for thermal comfort in Singapore. Instead of a traditional field survey, the first step used an online visual assessment of street view images, which is much cheaper. The trained model predicted thermal comfort for 92,233 street view images across the island and was validated with a separate field survey. The resulting map shows where street-level thermal comfort is higher and lower. The full study is [Thermal Comfort in Sight](/blog/2025/thermal-comfort/).

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-08-25/comfort-singapore-map.jpg" alt="Thermal comfort mapping in Singapore" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Street-level thermal comfort mapping in Singapore.</em></p>

  ## Limitations

  The case study covers only thermal comfort, not the full multidimensional model, and the AI methods discussed are only part of what is possible. Reinforcement learning, generative models and multi-agent systems could all play a role in comfort assessment. These are directions for my next work.

  Thanks to Binyu and Filip for the collaboration.

  ## Citation

  Yang, S., Lei, B., & Biljecki, F. (2025). Urban comfort assessment in the era of digital planning: A multidimensional, data-driven, and AI-assisted framework. *19th International Conference on Computational Urban Planning and Urban Management (CUPUM 2025)*, London, UK. [arXiv:2508.16057](https://arxiv.org/abs/2508.16057)
---
