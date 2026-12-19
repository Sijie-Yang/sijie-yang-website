---
layout: post_bilingual
title: "Reasoning Is All You Need for Urban Planning AI"
title_zh: 城市规划 AI 需要的是推理
title_en: "Reasoning Is All You Need for Urban Planning AI"
date: 2025-11-10
description: A position paper on why planning decisions need AI that reasons, not only AI that predicts.
description_zh: 一篇立场论文：为什么规划决策需要会推理的 AI，而不只是会预测的 AI。
categories: research
tags: [AI agents, urban planning, LLM]
permalink: /blog/2025/reasoning-urban-planning-ai/
giscus_comments: true
related_posts: false
default_lang: en
content_zh: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2026_r4up.gif" alt="Reasoning for Urban Planning AI" style="width: 60%; max-width: 360px;"/>
  </p>

  这是一篇立场论文（position paper），发表在 AAAI 2026 的 AI for Urban Planning (AI4UP) workshop。和我平时做的实证研究不同，它想讨论的是一个更方向性的问题：AI 在城市规划里的下一步应该是什么。

  - [arXiv](https://arxiv.org/abs/2511.05375) · [PDF](https://arxiv.org/pdf/2511.05375)

  ## 从"分析"到"决策"

  过去十年，AI 在城市规划的分析任务上已经很成功：预测交通、识别用地、估算碳排放、评估热岛和热舒适。这些方法擅长从历史数据中学习规律，回答"会发生什么"。

  但规划不只是预测。选址、分配资源、在不同目标之间权衡，这些决策需要的是另一种能力。我们的观点是，规划决策需要的 AI 应当是：

  - **基于价值的**：能应用公平等规范性原则，必要时质疑历史上不公平的分配模式，而不是简单复制它；
  - **基于规则的**：能保证满足分区法规等硬约束，而不只是"大概率不违规"；
  - **可解释的**：能给出公众和审查者看得懂的理由，能解释"如果换一种做法会怎样"。

  这些恰恰是单靠统计学习难以做到的。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-11-10/r4up-paradigms.png" alt="Analysis vs decision support" style="width: 80%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>AI 在规划中的两种角色：分析（预测）与决策支持（带有显式推理的推荐）。</em></p>

  ## 一个三层六环节的框架

  我们提出了"Agentic Urban Planning AI"框架，分为三层：

  - **感知层**：用视觉模型、多模态模型和三维重建，把卫星影像、街景等原始数据变成结构化信息；
  - **基础层**：用统计学习、大语言模型和 RAG，把历史数据、法规和案例整理成可查询的知识；
  - **推理层**：由智能体（agent）进行显式推理，调用约束求解器和模拟工具，并在多个智能体之间协作。

  推理层再细分为六个环节：分析、生成、验证、评估、协作和决策。其中"验证"用形式化方法检查方案是否符合法规，"协作"把不同利益相关方的意见转化为机器可理解的约束。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-11-10/r4up-framework.png" alt="Agentic urban planning AI framework" style="width: 60%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>三个认知层与六个逻辑环节。</em></p>

  ## 人和 AI 怎么一起工作

  我们特别强调，AI 的角色是增强规划师，而不是替代规划师。论文给出了两种协作方式：一种是规划师逐个审阅 AI 生成的方案，打分、评论、要求修改；另一种是多方小组讨论，AI 负责记录分歧、归纳共识，再生成平衡各方利益的修订方案。最后的"接受或修改"始终留给人来决定。

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-11-10/r4up-collaboration.png" alt="Multi-agent collaboration" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>多智能体协作框架：个人逐一审阅与小组讨论两种方式。</em></p>

  ## 还有哪些难题

  论文最后列了五个开放问题：如何把规划知识（法规、导则）形式化；如何保证推理链正确完整，尤其是在大模型可能给出"看起来合理但其实错误"的推理时；如何在成千上万条约束下保持效率；学习和推理该如何分工；以及如何确保系统能质疑历史偏见、与多元价值对齐。

  写这篇文章，也是我自己研究方向的一个整理：从"用 AI 测量城市"，走向"用 AI 帮助做城市决策"。感谢 Jiatong 和 Filip 的讨论。

  ## 引用

  Yang, S., Li, J., & Biljecki, F. (2025). Reasoning is all you need for urban planning AI. *AAAI 2026 Workshop on AI for Urban Planning (AI4UP)*. [arXiv:2511.05375](https://arxiv.org/abs/2511.05375)
content_en: |
  <p style="text-align: center;">
    <img src="/assets/img/publication_preview/2026_r4up.gif" alt="Reasoning for Urban Planning AI" style="width: 60%; max-width: 360px;"/>
  </p>

  This is a position paper for the AAAI 2026 workshop on AI for Urban Planning (AI4UP). Unlike my usual empirical work, it argues about direction: what should come next for AI in urban planning?

  - [arXiv](https://arxiv.org/abs/2511.05375) · [PDF](https://arxiv.org/pdf/2511.05375)

  ## From analysis to decisions

  Over the past decade AI has done well at planning analytics: forecasting traffic, classifying land use, estimating carbon emissions, assessing urban heat and thermal comfort. These methods learn patterns from historical data and answer "what will happen".

  Planning is more than prediction, though. Choosing sites, allocating resources and weighing goals against each other call for a different capability. Our argument is that planning decisions need AI that is:

  - **Value-based**: able to apply normative principles such as equity, and to question unjust historical allocations instead of copying them;
  - **Rule-grounded**: able to guarantee hard constraints such as zoning codes, not just make violations unlikely;
  - **Explainable**: able to give reasons that the public and reviewers can follow, and to explain what would happen under an alternative.

  These are exactly what statistical learning alone struggles to provide.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-11-10/r4up-paradigms.png" alt="Analysis vs decision support" style="width: 80%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Two roles of AI in planning: analysis (prediction) and decision support (recommendation with explicit reasoning).</em></p>

  ## Three layers, six components

  We propose the Agentic Urban Planning AI Framework with three layers:

  - **Perception**: vision, multimodal and 3D models turn satellite and street-level imagery into structured data;
  - **Foundation**: statistical learning, LLMs and retrieval-augmented generation organise data, regulations and precedents into knowledge that can be queried;
  - **Reasoning**: agents reason explicitly, call constraint solvers and simulation tools, and coordinate with each other.

  The reasoning layer has six components: analysis, generation, verification, evaluation, collaboration and decision. Verification checks proposals against regulations with formal methods; collaboration turns stakeholder input into constraints a machine can use.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-11-10/r4up-framework.png" alt="Agentic urban planning AI framework" style="width: 60%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>Three cognitive layers and six logic components.</em></p>

  ## How people and AI work together

  We are explicit that AI should augment planners, not replace them. The paper describes two ways of working. In one, planners review AI-generated proposals one by one, rating, commenting and asking for revisions. In the other, stakeholders discuss as a group, and the AI records disagreements, summarises agreement and drafts revisions that balance the interests involved. The final accept-or-revise call always stays with people.

  <p style="text-align: center;">
    <img src="/assets/img/blog/site-2025-11-10/r4up-collaboration.png" alt="Multi-agent collaboration" style="width: 100%;" loading="lazy"/>
  </p>
  <p style="text-align: center;"><em>The multi-agent collaboration framework: individual review and group discussion.</em></p>

  ## Open problems

  The paper ends with five open problems: formalising planning knowledge such as regulations and guidelines; making sure reasoning chains are correct and complete, especially when LLMs produce plausible but wrong reasoning; staying efficient with thousands of constraints; deciding what learning and reasoning should each do; and making sure these systems question historical bias and reflect diverse values.

  Writing this was also a way of sorting out my own direction: from using AI to measure cities toward using AI to help make decisions about them. Thanks to Jiatong and Filip for the discussions.

  ## Citation

  Yang, S., Li, J., & Biljecki, F. (2025). Reasoning is all you need for urban planning AI. *AAAI 2026 Workshop on AI for Urban Planning (AI4UP)*. [arXiv:2511.05375](https://arxiv.org/abs/2511.05375)
---
