---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am **Haoyuan Xu (徐浩原)**, currently a **PhD Candidate at Harbin Institute of Technology**, advised by [Prof. Bing Qin](https://scholar.google.com/citations?user=LKnCub0AAAAJ&hl=zh-CN) and [Prof. Ming Liu](https://scholar.google.com/citations?user=VJtmTREAAAAJ&hl=en).

My research interests include **large language models, agent tool learning, reinforcement learning, vision-language models, world models, and recursive self-improvement (RSI)**.

Previously, I received my **Master of Computing** from the **National University of Singapore**, where I worked on **Video Coding for Machine (VCM)**. I earned my bachelor’s degree in **Optoelectronic Information Science and Engineering** from **Tianjin University**.

You can reach me via email at <a href='mailto:xhy12309@outlook.com'>xhy12309@outlook.com</a>.


# 🔥 News
- *2026.12*: &nbsp;[PeerCredit](https://openreview.net/forum?id=jZiREwABsq) was accepted to **ICLR 2027**.
- *2026.11*: &nbsp;[ST-DAG](https://arxiv.org/abs/2612.21412) and [DIGE](https://arxiv.org/abs/2612.20878) were accepted to **AAAI 2027**.
- *2026.10*: &nbsp;Our survey on [multi-tool LLM agents](https://doi.org/10.1007/s10462-026-11700-9) was published in **Artificial Intelligence Review**. [Resources](https://github.com/HaoyuanXu/awesome-multi-tool-agents)
- *2026.03*: &nbsp;Started my PhD at **Harbin Institute of Technology**.


# 📝 Publications 

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">ICLR 2027</div>
      <a href="https://openreview.net/forum?id=jZiREwABsq">
        <img src='images/peercredit-framework.jpg' alt="PeerCredit: Cross-Prompt Token Credit Assignment for Reinforcement Learning with Verifiable Rewards method overview (Figure 2)" width="100%" loading="lazy">
      </a>
    </div>
  </div>
  <div class='paper-box-text' markdown="1">

[PeerCredit: Cross-Prompt Token Credit Assignment for Reinforcement Learning with Verifiable Rewards](https://openreview.net/forum?id=jZiREwABsq)

**Haoyuan Xu**, Xinyan Ma, Xiaohan Wang, Runxuan Liu, Jiajun Chai, Peilun Zhou, Zhenlin Wei, Guojun Yin, Wei Lin, Ming Liu, and Bing Qin

*ICLR 2027* (accepted).

Uses reward information across prompts to assign token-level credit in unsuccessful responses.

[OpenReview](https://openreview.net/forum?id=jZiREwABsq)

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">AAAI 2027</div>
      <a href="https://arxiv.org/abs/2612.21412">
        <img src='images/stdag-framework.jpg' alt="ST-DAG: Verified State-Transition DAG for Efficient Agentic Reinforcement Learning Rollouts method overview (Figure 2)" width="100%" loading="lazy">
      </a>
    </div>
  </div>
  <div class='paper-box-text' markdown="1">

[ST-DAG: Verified State-Transition DAG for Efficient Agentic Reinforcement Learning Rollouts](https://arxiv.org/abs/2612.21412)

**Haoyuan Xu**, Xinyan Ma, Xiaohan Wang, Chang Li, Rongchuan Mu, Jiajun Chai, Wei Lin, Ming Liu, and Bing Qin

*AAAI 2027* (accepted).

Reuses verified state transitions to accelerate stateful tool calls across agentic reinforcement learning rollouts.

[Paper](https://arxiv.org/abs/2612.21412)

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">AAAI 2027</div>
      <a href="https://arxiv.org/abs/2612.20878">
        <img src='images/dige-framework.jpg' alt="DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks method overview (Figure 2)" width="100%" loading="lazy">
      </a>
    </div>
  </div>
  <div class='paper-box-text' markdown="1">

[DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks](https://arxiv.org/abs/2612.20878)

Rongchuan Mu, Zexin Wang, Qianyu Wang, Jiafeng Liang, **Haoyuan Xu**, Zhenyu Hu, Zhihao Zhu, Yaqi Li, Chenxing Li, Liqun Liu, and Ming Liu

*AAAI 2027* (accepted).

Combines token-level imitation with step-level credit assignment for reasoning tasks.

[Paper](https://arxiv.org/abs/2612.20878)

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">AIR 2026</div>
      <a href="https://doi.org/10.1007/s10462-026-11700-9">
        <img src='images/tool-use-survey-air2026.png' alt="First-page preview of the survey on tool use in LLM agents" width="100%" loading="lazy">
      </a>
    </div>
  </div>
  <div class='paper-box-text' markdown="1">

[The evolution of tool use in LLM agents: from single-tool call to multi-tool orchestration](https://doi.org/10.1007/s10462-026-11700-9)

**Haoyuan Xu**<sup>*</sup>, Chang Li<sup>*</sup>, Xinyan Ma<sup>*</sup>, Xianhao Ou<sup>*</sup>, Zihan Zhang, Tao He, Xiangyu Liu, Zixiang Wang, Jiafeng Liang, Zheng Chu, Runxuan Liu, Rongchuan Mu, Dandan Tu, Ming Liu<sup>†</sup>, and Bing Qin

*Artificial Intelligence Review*, 2026.

<sup>*</sup> Equal contribution. <sup>†</sup> Corresponding author.

A survey of multi-tool LLM agents covering planning and execution, training, safety, efficiency, capability completeness, and evaluation.

[Paper](https://doi.org/10.1007/s10462-026-11700-9) · [GitHub](https://github.com/HaoyuanXu/awesome-multi-tool-agents) · [Citation](https://github.com/HaoyuanXu/awesome-multi-tool-agents/blob/main/citation.ris)

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">IAO 2022</div>
      <a href="https://doi.org/10.1364/ISA.2022.ITu5E.2">
        <img src='images/wedge-angle-iao2022.png' alt="Wedge Angle and Direction Detection of Multi-opening Object Using Deep Learning, IAO 2022" width="100%" loading="lazy">
      </a>
    </div>
  </div>
  <div class='paper-box-text' markdown="1">

[Wedge Angle and Direction Detection of Multi-opening Object Using Deep Learning](https://doi.org/10.1364/ISA.2022.ITu5E.2)

Yiwen Zhang, Si-Ao Li, Xiaoyan Wang, **Haoyuan Xu**, Jinyao Wang, Yan-Ge Liu, Weigang Zhang, Zihan Geng, Yongxiong Ren, Changjing Bao, Zhongqi Pan, and Yang Yue*

- Presented at the *Imaging and Applied Optics Congress*, Vancouver, British Columbia, Canada, July 2022.

[Paper](https://doi.org/10.1364/ISA.2022.ITu5E.2)
</div>
</div>




# 🎖 Honors and Awards
- *2020*: Top 2.6% Team (25/953), Jiangsu Artificial Intelligence Association “Zhengtu Cup” Machine Vision AI Competition
- *2020*: Gongneng Scholarship, Nankai University
- *2019*: Champion, RoboMaster Tianjin Intercollegiate Robotics Competition
- *2019*: Excellent Award, Nankai University NFS Intelligent Vehicle Competition
- *2019*: Academic Excellence Scholarship, Nankai University
- *2019*: Innovation and Entrepreneurship Scholarship, Nankai University

# 📖 Educations
- *2026.03 - now*, **Harbin Institute of Technology**, PhD Candidate in Computer Science. Research topics: Agent Tool Learning, Large Language Models, and Reinforcement Learning.
- *2022.07 - 2024.01*, **National University of Singapore**, Master of Computing. Research topic: Video Coding for Machine. CAP: 3.92/5.0.
- *2018.09 - 2022.06*, **Tianjin University**, B.Eng. in Optoelectronic Information Science and Engineering. GPA: 3.75/4.0 (Top 10%).

# 💬 Invited Talks
- *None at present.*

# 💻 Work Experiences
- *2026.07 - now*, **Meituan**, LLM Algorithm Engineer, China.
- *2024.04 - 2025.11*, **BYD Automotive New Technology Research Institute**, Senior Algorithm Engineer, China.
- *2023.05 - 2023.09*, **Panasonic R&D Center Singapore**, Video Algorithm Engineer Intern, Singapore.
- *2021.11 - 2022.06*, **Tianjin University**, Research Assistant, China.
- *2020.02 - 2020.08*, **Media Laboratory, Nankai University**, Research Assistant, China.
