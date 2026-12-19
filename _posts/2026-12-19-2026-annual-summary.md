---
layout: post_bilingual
title: 2026 Annual Summary
title_zh: 2026 年度总结
title_en: 2026 Annual Summary
date: 2026-12-19
description: A look back at 2026, from papers and conferences to lab life, and what comes next.
description_zh: 回顾 2026：论文、会议、实验室生活，以及接下来的计划。
tags: [PhD]
categories: reflection
permalink: /blog/2026/2026-annual-summary/
og_image: /assets/img/gallery/261211_2.jpg
giscus_comments: true
related_posts: false
default_lang: zh
content_zh: |
  <div style="display: flex; gap: 8px; justify-content: center; flex-wrap: nowrap;">
    <img src="/assets/img/gallery/260126_3.jpg" alt="AAAI 2026" style="width: 32%; aspect-ratio: 3 / 4; object-fit: cover;"/>
    <img src="/assets/img/gallery/260611_6.jpg" alt="SSS15" style="width: 32%; aspect-ratio: 3 / 4; object-fit: cover;"/>
    <img src="/assets/img/gallery/261211_2.jpg" alt="NeurIPS 2026" style="width: 32%; aspect-ratio: 3 / 4; object-fit: cover;"/>
  </div>

  <p align="center"><em>2026 年的三张海报：AAAI（新加坡，1月）· SSS15（马来西亚，6月）· NeurIPS（悉尼，12月）。</em></p>

  ---

  如果说 2025 年是博士阶段的开局之年，那么 2026 年就是成果集中落地的一年。年初在新加坡的 AAAI，年中在马来西亚的空间句法研讨会，年底在悉尼的 NeurIPS，三次会议正好串起了这一年的三条线：城市规划中的 AI 推理、街道网络上的检索与索引，以及热承载力（Thermal Affordance）在不同城市与季节之间的比较。

  **一年的发表**

  今年发表或展示的论文有七篇，其中五篇为第一或共同第一作者：

  * [SP-Survey](https://doi.org/10.1177/23998083261516170)，*Environment and Planning B: Urban Analytics and City Science*。2025 年开发的街景调查平台终于以期刊论文的形式发表，模板库也已超过 400 份问卷。平台介绍见[这篇博客](/blog/2026/sp-survey/)。
  * [City Landscape In Sight](https://arxiv.org/abs/2606.15198)，*Landscape and Urban Planning*（与彭楚才共同第一作者）。把视角从街景移到窗景，用众包的房产影像在城市尺度上量化住宅窗景感知，并得到了[中国日报](https://cnews.chinadaily.com.cn/a/202607/09/WS6a4f6069a310d709c2fbcae0.html)的报道。
  * [Heat Resilience in Sight](https://arxiv.org/abs/2612.25211)，NeurIPS 2026 *Tackling Climate Change with Machine Learning* 研讨会海报。
  * [StreetRAG-Index](https://github.com/Sijie-Yang/StreetRAG)，第 15 届国际空间句法研讨会（SSS15）。
  * [Reasoning is All You Need for Urban Planning AI](https://arxiv.org/abs/2511.05375)，AAAI 2026 AI4UP 研讨会海报。
  * 合作论文：[Inferring Urban Functions from Google Maps Reviews](https://doi.org/10.1016/j.compenvurbsys.2026.102475)（*CEUS*）与 [Urbanpedia](https://doi.org/10.1016/j.scs.2026.107550)（*SCS*）。

  **回应去年的问题**

  去年的年度总结里，我为 Thermal Affordance 留了一个问题：如何让它像 LCZ 一样，成为可以推广到更多城市与情境的评估方法？今年的 **Heat Resilience in Sight** 是对这个问题的第一次正面回应。我们不再只看街道“提供”了多少热承载力，而是把每个城市、每个月份的气候“需求”（基于 UTCI）映射到同一尺度上，用供给减去需求得到街景热韧性指标。在八个城市、近 90 万张街景图像上，结论和只看供给时很不一样：例如新加坡全年都在“刚好够用”的边界附近，而升温情景下热带城市的缺口会进一步扩大。12 月在悉尼的海报环节，和做城市气候、遥感的同行聊下来，也让我更确定这个方向值得继续做下去。

  **从感知到城市世界模型**

  SP-Survey、窗景感知、StreetRAG 和规划推理，看起来是分散的几项工作，但今年我越来越清楚地看到它们之间的联系：感知数据告诉我们人们如何“感受”城市，空间索引告诉我们城市里“有什么”，推理模型负责在约束与权衡中给出可以解释的判断。基于这些，我在网站上新开了 [City World Model](/projects/research_city_world_model/) 研究方向，希望进一步回答：给定一项干预，城市的状态与人的体验会如何变化？

  **学术交流**

  1月，我向博士论文考核人、清华大学赖源老师汇报了研究进展；同月在 AAAI 2026 展示海报，并作为陈成雄研究奖学金获得者拜访了陈成雄先生。6月赴马来西亚新山参加 SSS15，与硕士论文导师 Kimon 重逢；7月在重庆大学黄海静老师课题组做了研究分享（[幻灯片](/assets/pdf/slides/2026-07-14-cqu-huang-haijing-group.pdf)）。12月第一次参加 NeurIPS。

  这一年实验室也迎来了许多访客：龙瀛老师与钟晨老师、UT Dallas 的 May Yuan 老师、剑桥大学的 Flora Haiwei Li、TU Delft 的 Nan Bai 等。每一次交流都让我看到同一个问题在不同团队里的不同切法。

  **实验室的一年**

  2026 年 Urban Analytics Lab 有很多值得庆祝的事：Filip 获得英国皇家地理学会 Gill Memorial Award 并晋升为副教授；Matias 获得助理教授职位；Wenpei、Koichi 先后完成博士学业。也有不少告别，Chang、Haoxi、Juan、Kun 等同伴陆续开启新的阶段。感谢 Filip 一直以来的指导与支持，也感谢实验室每一位同伴。更多照片见[相册](/gallery/)。

  **写作**

  今年也比以往更多地在博客里写东西，包括关于学者闭环、AI 时代的非对称优势、需求验证，以及[如何面对拒稿](/blog/2026/handle-rejection/)等主题。11 月起博客新增了 [Notes](/blog/notes/) 栏目，用来记录读过、听过的内容。

  **2027 展望**

  1. 把 Heat Resilience in Sight 从研讨会工作扩展为完整的期刊论文，并纳入更多城市与气候情景；
  2. 推进 City World Model 方向，把感知、空间索引与推理连接成可评测的框架；
  3. 继续维护 SP-Survey 平台与模板库，让更多研究者可以直接使用；
  4. 推进博士论文 **Unifying and Quantifying Urban Comfort** 的整合与写作。

  **小结**

  2026 年是成果落地的一年，也是研究线索逐渐收拢的一年。希望 2027 年能把这些线索真正编织成一个完整的博士论文，也继续在会议与合作中认识更多同行。
content_en: |
  <div style="display: flex; gap: 8px; justify-content: center; flex-wrap: nowrap;">
    <img src="/assets/img/gallery/260126_3.jpg" alt="AAAI 2026" style="width: 32%; aspect-ratio: 3 / 4; object-fit: cover;"/>
    <img src="/assets/img/gallery/260611_6.jpg" alt="SSS15" style="width: 32%; aspect-ratio: 3 / 4; object-fit: cover;"/>
    <img src="/assets/img/gallery/261211_2.jpg" alt="NeurIPS 2026" style="width: 32%; aspect-ratio: 3 / 4; object-fit: cover;"/>
  </div>

  <p align="center"><em>Three posters of 2026: AAAI (Singapore, Jan) · SSS15 (Malaysia, Jun) · NeurIPS (Sydney, Dec).</em></p>

  ---

  If 2025 was the opening year of my PhD, 2026 was the year the work landed. AAAI in Singapore at the start of the year, the Space Syntax Symposium in Malaysia in the middle, and NeurIPS in Sydney at the end: three conferences that happen to trace the three threads of my year, namely AI reasoning for urban planning, retrieval and indexing over street networks, and comparing thermal affordance across cities and seasons.

  **A year of papers**

  Seven papers were published or presented this year, five of them as first or co-first author:

  * [SP-Survey](https://doi.org/10.1177/23998083261516170), *Environment and Planning B: Urban Analytics and City Science*. The streetscape survey platform I built in 2025 is now a journal paper, and the template library has passed 400 surveys. There is an [intro post](/blog/2026/sp-survey/) on the platform.
  * [City Landscape In Sight](https://arxiv.org/abs/2606.15198), *Landscape and Urban Planning* (co-first author with Chucai Peng). We moved from street views to window views, using crowdsourced real-estate imagery to quantify window view perception at city scale. It was covered by [China Daily](https://cnews.chinadaily.com.cn/a/202607/09/WS6a4f6069a310d709c2fbcae0.html).
  * [Heat Resilience in Sight](https://arxiv.org/abs/2612.25211), poster at the NeurIPS 2026 workshop *Tackling Climate Change with Machine Learning*.
  * [StreetRAG-Index](https://github.com/Sijie-Yang/StreetRAG), 15th International Space Syntax Symposium (SSS15).
  * [Reasoning is All You Need for Urban Planning AI](https://arxiv.org/abs/2511.05375), poster at the AAAI 2026 AI4UP workshop.
  * Collaborations: [Inferring Urban Functions from Google Maps Reviews](https://doi.org/10.1016/j.compenvurbsys.2026.102475) (*CEUS*) and [Urbanpedia](https://doi.org/10.1016/j.scs.2026.107550) (*SCS*).

  **Answering last year's question**

  In last year's summary I left a question for Thermal Affordance: how can it become an assessment method that, like LCZ, travels to more cities and contexts? **Heat Resilience in Sight** is my first direct answer. Instead of only asking how much thermal affordance a street *supplies*, we map each city's monthly climate *demand* (from UTCI) onto the same scale and take supply minus demand as a streetscape heat resilience indicator. Across eight cities and nearly 900,000 street view images, the picture changes a lot: Singapore, for example, sits near the adequacy boundary all year, and under warming scenarios the shortfall in tropical cities widens. Talking with urban climate and remote sensing researchers at the poster session in Sydney made me more confident that this direction is worth pursuing.

  **From perception to a city world model**

  SP-Survey, window view perception, StreetRAG and planning reasoning can look like separate projects, but this year their connection became clearer to me. Perception data tells us how people *feel* the city, spatial indexing tells us *what the city contains*, and reasoning models make explainable judgements under constraints and trade-offs. Building on these, I opened a new research direction on this site, [City World Model](/projects/research_city_world_model/), which asks: given an intervention, how will the city and people's experience of it change?

  **Academic exchange**

  In January I reported my progress to my thesis examiner, Assoc. Prof. Yuan Lai of Tsinghua University, presented a poster at AAAI 2026, and, as a recipient of the Tan Cheng Siong Research Scholarship, visited Mr. Tan Cheng Siong. In June I went to Johor Bahru for SSS15 and met my master's thesis supervisor Kimon again; in July I gave a research talk in Prof. Haijing Huang's group at Chongqing University ([slides](/assets/pdf/slides/2026-07-14-cqu-huang-haijing-group.pdf)). In December I attended NeurIPS for the first time.

  Our lab also welcomed many visitors this year, including Prof. Ying Long and Prof. Chen Zhong, Prof. May Yuan from UT Dallas, Flora Haiwei Li from the University of Cambridge, and Nan Bai from TU Delft. Each conversation showed me a different way into the same questions.

  **A year in the lab**

  2026 brought a lot to celebrate at the Urban Analytics Lab: Filip received the Royal Geographical Society's Gill Memorial Award and was promoted to Associate Professor; Matias started as an Assistant Professor; Wenpei and Koichi completed their PhDs. There were many farewells too, as Chang, Haoxi, Juan, Kun and others moved on to new chapters. Thank you to Filip for his guidance and support throughout, and to everyone in the lab. More photos are in the [gallery](/gallery/).

  **Writing**

  I also wrote more on this blog than before, on topics such as the scholar's close loop, asymmetric advantage in the AI era, validating demand before building, and [how I handle a rejection](/blog/2026/handle-rejection/). In November I added a [Notes](/blog/notes/) section for things I have read and listened to.

  **Looking ahead to 2027**

  1. Extend Heat Resilience in Sight from a workshop paper into a full journal paper, with more cities and climate scenarios.
  2. Develop the City World Model direction, connecting perception, spatial indexing and reasoning into a framework that can be evaluated.
  3. Keep maintaining the SP-Survey platform and template library so more researchers can use it directly.
  4. Bring my thesis, **Unifying and Quantifying Urban Comfort**, together and write it up.

  **In short**

  2026 was a year of results, and a year in which my research threads started to converge. In 2027 I hope to weave them into a complete thesis, and to keep meeting new colleagues through conferences and collaboration.
---
