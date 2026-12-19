---
layout: post_bilingual
title: "Do People's Perceptions of Streets Show Up in London House Prices?"
title_zh: 人们对街道的感受，会体现在伦敦的房价里吗？
title_en: "Do People's Perceptions of Streets Show Up in London House Prices?"
date: 2023-06-21
description: Adding subjective perception of streetscapes to a hedonic house price model, across urban scales.
description_zh: 把街道的主观感知加入特征价格模型，并在不同城市尺度上比较。
categories: research
tags: [perception, SVI, space syntax, house price]
permalink: /blog/2023/london-house-prices-perception/
giscus_comments: true
related_posts: false
default_lang: en
content_zh: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/Yang et al-2023_Multiple scale perception.gif" alt="Multi-scale perception and house prices" style="width: 60%; max-width: 360px;"/>
  </p>

  这篇论文发表在 *ISPRS International Journal of Geo-Information*，是我在 UCL 巴特莱特建筑学院期间与 Kimon Krenz 合作完成的研究。问题很直接：人们对一条街的主观感受，会不会影响周边的房价？如果会，这种影响在不同城市尺度上是否一样？

  - [论文 (IJGI，开放获取)](https://www.mdpi.com/2220-9964/12/6/249)
  - [PDF](https://www.mdpi.com/2220-9964/12/6/249/pdf)

  ## 背景

  房价评估常用特征价格模型（hedonic price model），把房价拆成房屋结构、区位、环境和邻里几类属性。这些属性大多是"客观"的：面积、离车站多远、周边有多少设施。但我们选择住在哪里，很大程度上也取决于对街道环境的感受：它是否让人觉得安全、舒适、有趣。这部分主观感知很少被系统地放进房价模型里。

  ## 怎么做

  **感知调查。** 我们参考 Ewing 和 Handy 的城市设计品质框架，选了八个感知指标：可意象性、围合感、人性尺度、通透性、复杂性、安全感、舒适感和趣味性。265 位有伦敦生活经历的参与者，对 300 张随机街景做了两两比较。

  **感知预测。** 用 PSPNet 对街景做语义分割，提取 30 多类街道要素的像素占比，再训练神经网络预测八个感知分数，推广到全伦敦 70,059 张街景。每套房产周边 1 公里内的街景分数取平均，作为该房产的感知属性。

  **多尺度城市形态。** 用空间句法（space syntax）计算街道网络的整合度和选择度，半径分别取 400 米、800 米、2000 米和 6000 米，用来代表从局部到全局的区位属性。

  **房价模型。** 结合土地登记交易数据和能源证书数据，建立一系列回归模型，比较主观感知与房屋结构、区位、邻里功能等属性对房价的解释力。

  ## 发现

  - 主观感知对房价有显著影响，作用大于邻里功能和房屋结构属性，但小于区位（城市形态）属性。
  - 尺度很关键：城市形态的尺度越局部，主观感知的相对重要性越高；尺度越大，城市形态本身越重要。在 6 公里尺度上，整合度比感知变量更能解释房价差异，到更局部的尺度，感知变量的重要性则会超过部分形态变量。
  - 在八个感知指标中，"围合感"和"舒适感"对房价的影响最为明显。

  ## 局限

  感知模型只用了街景分割得到的要素占比，预测精度还有提升空间；参与者中约八成是学生，样本代表性有限；普通线性回归也没有处理空间自相关，后续可以用空间计量模型或地理加权回归进一步检验。

  这篇论文把街景感知、机器学习和空间句法结合在一起，我后来的不少研究都延续了这个思路。感谢 Kimon、Waishan 和 Wenjing 的合作。

  ## 引用

  Yang, S., Krenz, K., Qiu, W., & Li, W. (2023). The role of subjective perceptions and objective measurements of the urban environment in explaining house prices in Greater London: A multi-scale urban morphology analysis. *ISPRS International Journal of Geo-Information*, 12(6), 249. [https://doi.org/10.3390/ijgi12060249](https://doi.org/10.3390/ijgi12060249)
content_en: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/Yang et al-2023_Multiple scale perception.gif" alt="Multi-scale perception and house prices" style="width: 60%; max-width: 360px;"/>
  </p>

  This paper is out in *ISPRS International Journal of Geo-Information*. I did this work at the Bartlett School of Architecture, UCL, with Kimon Krenz. The question is simple: does how people feel about a street affect nearby house prices, and is the effect the same at every urban scale?

  - [Paper (IJGI, open access)](https://www.mdpi.com/2220-9964/12/6/249)
  - [PDF](https://www.mdpi.com/2220-9964/12/6/249/pdf)

  ## Background

  House prices are usually modelled with hedonic price models, which split a price into structural, locational, environmental and neighbourhood attributes. Most of these are "objective": floor area, distance to a station, the number of nearby services. But where we choose to live also depends on how a street feels: safe, comfortable, interesting. That subjective layer has rarely been put into price models in a systematic way.

  ## What we did

  **Perception survey.** Following Ewing and Handy's urban design qualities, we used eight indicators: imageability, enclosure, human scale, transparency, complexity, sense of safety, sense of comfort and level of interest. 265 participants who had lived in London made pairwise comparisons of 300 random street view images.

  **Perception prediction.** PSPNet segmented each image into the pixel shares of more than 30 street elements, and a neural network predicted the eight perception scores for 70,059 street view images across London. Scores within 1 km of each property were averaged as its perception attributes.

  **Multi-scale urban form.** Space syntax integration and choice were computed at radii of 400 m, 800 m, 2,000 m and 6,000 m to represent location from local to city-wide.

  **Price models.** Using Land Registry transactions linked with energy certificates, we fitted a series of regression models comparing perception with structural, locational and neighbourhood attributes.

  ## Findings

  - Subjective perception has a significant effect on house prices, larger than neighbourhood functions or house structure, though smaller than location (urban form).
  - Scale matters. The more local the urban form measure, the more important perception becomes; the more global, the more urban form dominates. At a 6 km radius, integration explains price variation better than the perception variables; at more local radii, perception overtakes some of the form variables.
  - Of the eight indicators, enclosure and sense of comfort have the clearest effects on prices.

  ## Limitations

  The perception model used only element shares from segmentation, so accuracy could be improved. About 80% of participants were students, which limits representativeness. And ordinary least squares does not handle spatial autocorrelation; spatial econometric models or geographically weighted regression would be a useful next check.

  The paper brought together street view perception, machine learning and space syntax, and much of my later work builds on that combination. Thanks to Kimon, Waishan and Wenjing for the collaboration.

  ## Citation

  Yang, S., Krenz, K., Qiu, W., & Li, W. (2023). The role of subjective perceptions and objective measurements of the urban environment in explaining house prices in Greater London: A multi-scale urban morphology analysis. *ISPRS International Journal of Geo-Information*, 12(6), 249. [https://doi.org/10.3390/ijgi12060249](https://doi.org/10.3390/ijgi12060249)
---
