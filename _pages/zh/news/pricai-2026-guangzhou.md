---
layout: news-article
title: 课题组赴广州参加 PRICAI 2026 并作口头报告
permalink: /zh/news/pricai-2026-guangzhou/
lang: zh
translation: /news/pricai-2026-guangzhou/
section: news
date: 2026-11-19
description: 围绕 SemFaith 研究，介绍大语言模型古文今译的语义忠实性诊断方法与评估发现。
image: /images/news/pricai-2026-oral.jpg
---

2026 年 11 月 16 日至 20 日，第 23 届环太平洋国际人工智能会议（[PRICAI 2026](https://2026.pricai.org/)）在广州举行。课题组赴会，并于 11 月 19 日在大语言模型相关分会场作 SemFaith 口头报告（Oral），介绍大语言模型古文今译中的语义忠实性诊断研究。

<figure class="article-illustration">
  <picture>
    <source type="image/webp" srcset="{{ '/images/news/pricai-2026-oral-768.webp' | relative_url }} 768w, {{ '/images/news/pricai-2026-oral-1280.webp' | relative_url }} 1280w, {{ '/images/news/pricai-2026-oral-1680.webp' | relative_url }} 1680w" sizes="(max-width: 680px) calc(100vw - 40px), (max-width: 904px) calc(100vw - 64px), 840px">
    <img src="{{ '/images/news/pricai-2026-oral.jpg' | relative_url }}" alt="PRICAI 2026 的 SemFaith 口头报告现场，报告人在讲台前介绍研究，投影屏幕展示论文题目。" width="1680" height="1260" loading="eager" decoding="async">
  </picture>
  <figcaption>2026 年 11 月 19 日，SemFaith 在广州 PRICAI 2026 会议上的口头报告现场。</figcaption>
</figure>

本次报告围绕论文 **《SemFaith: Diagnosing Semantic Faithfulness of LLM-Generated Classical-to-Modern Chinese Restatements》** 展开，关注一个容易被流畅表达掩盖的问题：当大语言模型把古文改写为现代汉语时，是否真正保留了原文支持的含义？一段通顺的解释，仍可能遗漏条件、改变人物关系，或加入原文并未包含的推论。仅看它与某份参考译文有多相似，很难说明这些变化具体发生在哪里。

SemFaith 将评估细化到可以逐项核查的语义要点。框架从古文原文出发，结合多份人工译文或权威阐释，构建由原文支持的共识主张；随后由大语言模型检查器对齐生成文本中的主张并赋予局部标签，再通过固定规则计算语义保留、遗漏、偏移和无依据扩展的比例。读者由此可以查看具体的诊断依据，而不必只面对一个总分，也不必把某一份译文视为唯一标准。

研究同时构建了 ACRE 诊断资源，涵盖《论语》和《孟子》中的 **961 个原文片段、2,744 条保留的共识主张，以及 2,883 条模型生成重述**。每个原文片段对应三份人工译文或阐释作为语义证据，生成文本来自 Qwen、Yi 和 GLM 三类模型。这些材料为逐项分析原意是否得到保留、解释在何处发生偏离提供了基础。

报告也检验了自动评估本身的可靠性。Qwen 和 Gemma 两种检查器给出了相同的生成模型总体排序，但在共同的共识主张标签上，一致率为 **67.0%**，Cohen’s κ 约为 **0.21**。针对 100 项主张级判断开展的分层人工校准显示，人工标注者之间的一致性高于检查器与人工之间的一致性。因此，SemFaith 的价值在于提供可审查的细粒度诊断；解读分数时仍需考虑所用检查器，不能将自动评分直接作为人工判断的替代。

面向古籍阅读辅助、数字人文和可信文本生成，这项工作尝试让“是否忠实”成为能够追问和核查的具体问题：哪些含义保留了，哪些发生了变化，判断又依据什么。报告提出，后续研究还需扩大人工复核范围，采用更独立的语义要点构建方式，并纳入更多检查器进行交叉验证。此次参会与口头报告，为课题组在国际人工智能学术交流中展示相关研究、讨论评估方法及其局限提供了机会。

进一步阅读：[论文介绍与摘要]({{ '/zh/publication/semfaith-pricai-2026' | relative_url }})；[会议官方分会场议程](https://2026.pricai.org/program/paper-sessions)（F20.6 分会场，论文编号 1835）。
