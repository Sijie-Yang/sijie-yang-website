---
layout: post_bilingual
title: "GIS or Satellite Images? Two Ways to Map Local Climate Zones in Guangzhou"
title_zh: 用 GIS 还是卫星影像？广州局地气候区的两种划分方法
title_en: "GIS or Satellite Images? Two Ways to Map Local Climate Zones in Guangzhou"
date: 2022-11-21
description: Comparing GIS-based and remote-sensing-based local climate zones for explaining urban heat.
description_zh: 比较基于 GIS 和基于遥感的局地气候区划分在解释城市热岛上的异同。
categories: research
tags: [urban heat, local climate zones, remote sensing, GIS]
permalink: /blog/2022/local-climate-zones-guangzhou/
giscus_comments: true
related_posts: false
default_lang: en
content_zh: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2022_lcz.gif" alt="Local climate zones in Guangzhou" style="width: 60%; max-width: 360px;"/>
  </p>

  这篇论文发表在 *Frontiers in Environmental Science*，由 Xiang Xu 主导，我参与了软件实现、可视化和论文修改。它关注的是城市气候研究中一个很实际的方法问题。

  - [论文 (Frontiers，开放获取)](https://www.frontiersin.org/articles/10.3389/fenvs.2022.1029445/full)
  - [PDF](https://www.frontiersin.org/articles/10.3389/fenvs.2022.1029445/pdf)

  ## 问题

  局地气候区（Local Climate Zone, LCZ）是描述城市地表结构的常用框架：把城市划分为紧凑高层、开敞中层、大型低层、密林、裸岩或铺装等类型，用来比较不同地区的热环境。划分 LCZ 主要有两种方法：一种用 GIS 数据，比如建筑轮廓和高度；另一种用遥感卫星影像做像素分类。

  两种方法都被广泛使用，但很少有研究直接比较：在解释城市热岛（以地表温度 LST 衡量）时，它们是互相补充，还是互相矛盾？

  ## 做法

  我们以广州为例，分别用 GIS 和遥感方法生成全市 LCZ 地图，再把 LCZ 类型和其他城市几何、社会经济因素一起放进回归模型，比较两者对地表温度的解释能力，并逐类比较两种方法划分出的 LCZ 在空间上的异同。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2022-11-21/lcz-maps.jpg" alt="RS-based and GIS-based LCZ maps of Guangzhou" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>基于遥感（左）和基于 GIS（右）的广州 LCZ 地图。</em></p>

  ## 发现

  - 两种方法都能较好地解释地表温度（GIS 模型 R² 为 0.724，遥感模型为 0.729），遥感方法略好一点；两者都比只用城市几何因素的模型更好。
  - 在中心城区，两种方法划分出的 LCZ 面积趋于一致；在城市外围，尤其是低层建筑区，差异明显。
  - 两种方法都发现，在紧凑型形态中，建筑越高的 LCZ 越凉爽。LCZ E（裸岩或铺装）始终对应最高的平均地表温度，LCZ 7、8、10（轻质低层、大型低层和重工业）对热岛的贡献也很显著。

  ## 意义与局限

  这个比较框架可以帮助规划师和政策制定者判断，在自己的城市和数据条件下，哪种 LCZ 方法更适合用来研究城市形态和热岛的关系。局限在于地表温度来自特定日期的遥感影像，回归分析也只描述了热岛形成过程的一部分。

  感谢 Xiang Xu 主导这项研究，也感谢所有合作者。

  ## 引用

  Xu, X., Qiu, W., Li, W., Huang, D., Li, X., & Yang, S. (2022). Comparing satellite image and GIS data classified local climate zones to assess urban heat island: A case study of Guangzhou. *Frontiers in Environmental Science*, 10, 1029445. [https://doi.org/10.3389/fenvs.2022.1029445](https://doi.org/10.3389/fenvs.2022.1029445)
content_en: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2022_lcz.gif" alt="Local climate zones in Guangzhou" style="width: 60%; max-width: 360px;"/>
  </p>

  This paper is out in *Frontiers in Environmental Science*. It was led by Xiang Xu; I worked on the software, visualisation and revisions. It deals with a practical method question in urban climate research.

  - [Paper (Frontiers, open access)](https://www.frontiersin.org/articles/10.3389/fenvs.2022.1029445/full)
  - [PDF](https://www.frontiersin.org/articles/10.3389/fenvs.2022.1029445/pdf)

  ## The question

  Local climate zones (LCZs) are a common way to describe urban surface structure: a city is divided into types such as compact high-rise, open mid-rise, large low-rise, dense trees, or bare rock and paved, so that the thermal environment of different areas can be compared. There are two main ways to classify LCZs: from GIS data such as building footprints and heights, or from pixel classification of satellite images.

  Both are widely used, but few studies have compared them directly. When explaining the urban heat island, measured as land surface temperature (LST), do they complement each other or conflict?

  ## What we did

  Taking Guangzhou as the case, we produced citywide LCZ maps with both methods, put the LCZ classes into regression models together with other urban geometry and socio-economic factors, compared how well each explains LST, and compared the two maps class by class.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2022-11-21/lcz-maps.jpg" alt="RS-based and GIS-based LCZ maps of Guangzhou" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Remote-sensing-based (left) and GIS-based (right) LCZ maps of Guangzhou.</em></p>

  ## Findings

  - Both methods explain LST well (R² of 0.724 for GIS and 0.729 for remote sensing), with remote sensing slightly ahead, and both beat a model using urban geometry alone.
  - In the urban core the two methods produce similar LCZ areas; on the outskirts, especially in low-rise areas, they diverge.
  - Both find that among compact forms, taller LCZs are cooler. LCZ E (bare rock or paved) is always linked to the highest mean LST, and LCZs 7, 8 and 10 (lightweight low-rise, large low-rise and heavy industry) contribute strongly to heat islands.

  ## Why it matters, and limits

  The comparison helps planners and policy makers decide which LCZ approach better fits their city and data when studying urban form and heat. The limits: LST comes from satellite images on specific dates, and regression captures only part of how heat islands form.

  Thanks to Xiang Xu for leading this work, and to all co-authors.

  ## Citation

  Xu, X., Qiu, W., Li, W., Huang, D., Li, X., & Yang, S. (2022). Comparing satellite image and GIS data classified local climate zones to assess urban heat island: A case study of Guangzhou. *Frontiers in Environmental Science*, 10, 1029445. [https://doi.org/10.3389/fenvs.2022.1029445](https://doi.org/10.3389/fenvs.2022.1029445)
---
