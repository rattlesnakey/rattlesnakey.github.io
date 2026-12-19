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

<div class="hero-intro" markdown="1">
🤓 Hey folks! I am Hengyuan Zhang (张恒源 in Chinese), a second-year PhD student in the [Ngai Lab](https://hku-ngai.github.io/) at the University of Hong Kong. Before going to college, I grew up in Xiamen, a beautiful coastal city in China.

📚 My research interests revolve around the application of **Natural Language Processing (NLP)** and **Data Mining** in specialized domains.

🧐 I am particularly intrigued by the decision-making mechanisms integrated within models, eager to unravel their inner workings and enhance transparency. All in all, I aim to improve the **speciality** and **interpretability** of models, so as to make them more **powerful** and **trustworthy** in real-world applications.

📮 I am keen on exploring opportunities for collaboration in research or projects 😊. Please do not hesitate to contact me at your convenience!
</div>

<div class="research-chip-row">
  <a class="research-chip" href="#cat-reasoning" target="_self"><i class="fas fa-brain"></i> Reasoning &amp; Post-Training</a>
  <a class="research-chip" href="#cat-agents" target="_self"><i class="fas fa-robot"></i> Agents &amp; Benchmarks</a>
  <a class="research-chip" href="#cat-mi" target="_self"><i class="fas fa-microscope"></i> Mechanistic Interpretability</a>
  <a class="research-chip" href="#cat-efficient" target="_self"><i class="fas fa-gauge-high"></i> Model Efficiency &amp; Robustness</a>
</div>

<!-- [HKU NGai Lab](https://hku-ngai.github.io/) -->
<!-- Currently, I am a master's student (3rd year) at Tsinghua University under the supervision of Prof. [Yong Jiang](https://www.semanticscholar.org/author/Yong-Jiang/101321464) and Prof. [Yujiu Yang](https://scholar.google.com/citations?user=4gH3sxsAAAAJ&hl=zh-CN).  -->
<!-- Currently, I am a master's student (3rd year) at Tsinghua University. -->
 <!-- such as *Multilingualism*, *Education*, and *Cognitive Science*. -->
 <!-- I aim to approach these studies in an **interpretable** manner, seeking deeper insights into complex phenomena. -->
<!-- Looking ahead, I am exploring the possibility of **enrolling in a Ph.D. program for the Fall of 2025**.  -->


<span class='anchor' id='-pub'></span>

# 📝 Publications

<div class="toc" id="pageToc">
  <button class="toc-handle" type="button" id="tocHandle" aria-label="Toggle table of contents"><i class="fas fa-list-ul" aria-hidden="true"></i></button>
  <nav class="toc-panel" aria-label="Table of contents">
    <div class="toc-title"><i class="fas fa-compass"></i> Contents</div>
    <a class="toc-link toc-link--section" href="#about-me" target="_self">About Me</a>
    <a class="toc-link toc-link--section" href="#-pub" target="_self">Publications</a>
    <div class="toc-sub">
      <a class="toc-link" href="#cat-reasoning" target="_self"><span>Reasoning &amp; Post-Training</span><span class="toc-num">7</span></a>
      <a class="toc-link" href="#cat-mi" target="_self"><span>Mechanistic Interpretability</span><span class="toc-num">6</span></a>
      <a class="toc-link" href="#cat-agents" target="_self"><span>Agents &amp; Benchmarks</span><span class="toc-num">3</span></a>
      <a class="toc-link" href="#cat-efficient" target="_self"><span>Efficiency &amp; Robustness</span><span class="toc-num">6</span></a>
      <a class="toc-link" href="#cat-app" target="_self"><span>NLP Applications</span><span class="toc-num">5</span></a>
    </div>
    <a class="toc-link toc-link--section" href="#-intern" target="_self">Internships</a>
    <a class="toc-link toc-link--section" href="#-honor" target="_self">Honors &amp; Awards</a>
    <a class="toc-link toc-link--section" href="#-miscellaneous" target="_self">Miscellaneous</a>
  </nav>
</div>


<!-- =====================================================================
     Category 1 — Reasoning & Post-Training
     ===================================================================== -->
<span class='anchor' id='cat-reasoning'></span>
<div class="pub-cat-head">
  <i class="fas fa-brain pub-cat-icon"></i>
  <span class="pub-cat-title">Reasoning &amp; Post-Training</span>
  <span class="pub-cat-desc">Efficient reasoning, RL with verifiable rewards, data synthesis, and alignment.</span>
</div>

<!-- Preprint 2026 SPS -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">Preprint 2026</div><img src='images/SPS.png' alt="SPS" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Efficient Reasoning Exploration via State-Conditioned Latent Steering with Progress Guidance</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Chenming Shang, Zunhai Su, Xiao Liang, Jing Xiong, Dawei Li, Shiping Yang, Kailai Yang, Ruobing Xie, Hayden Kwok-Hay So, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2609.24066"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/SPS"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Efficient Reasoning</span><span class="pub-tag">Latent Steering</span><span class="pub-tag pub-tag--rank">Conference Preprint</span></div>
<div class="pub-note">This paper proposes SPS, a training-free latent steering framework for guiding model reasoning toward meaningful progress, increasing the chance of finding a correct solution with fewer rollouts.</div>
</div>
</div>

<!-- ACL 2026 PerSyn -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">ACL 2026 (Oral⭐, Best Paper Candidate)</div><img src='images/PerSyn.png' alt="PerSyn" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Find Your Optimal Teacher: Personalized Data Synthesis via Router-Guided Multi-Teacher Distillation</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Shiping Yang, Xiao Liang, et al., Chaofan Tao, Jing Xiong, Hayden Kwok-Hay So, Ruobing Xie, Angel X. Chang, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2510.10925"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/PerSyn"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Data Synthesis</span><span class="pub-tag">Distillation</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
<div class="pub-note">This paper proposes PerSyn, a novel data synthesis strategy that operates under a new "Route then Generate" paradigm to create data tailored to each student model, enabling it to learn more effectively.</div>
</div>
</div>

<details class="pub-more">
  <summary><i class="fas fa-chevron-down pub-more-icon"></i> Show 5 more co-authored works</summary>
  <div class="pub-more-body">

<div class="pub-item">
  <span class="venue venue--a">ACL 2026</span>
  <span class="pub-title">Training LLMs for Divide-and-Conquer Reasoning Elevates Test-Time Scalability</span>
  <div class="pub-authors">Xiao Liang, Zhong-Zhi Li, Zhenghao Lin, <span class="me">Hengyuan Zhang</span>, Yelong Shen, Kai-Wei Chang, Ying Nian Wu, Yeyun Gong, Weizhu Chen</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2602.02477"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/MasterVito/DAC-RL"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Reasoning Enhancement</span><span class="pub-tag">Test-Time Scaling</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--a">NeurIPS 2025</span>
  <span class="pub-title">SwS: Self-aware Weakness-driven Problem Synthesis in Reinforcement Learning for LLM Reasoning</span>
  <div class="pub-authors">Xiao Liang, Zhong-Zhi Li, Yeyun Gong, Yang Wang, <span class="me">Hengyuan Zhang</span>, Yelong Shen, Ying Nian Wu, Weizhu Chen</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2506.08989"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/MasterVito/SwS"><i class="fas fa-code"></i> Code</a>
    <a class="pub-link" href="https://MasterVito.github.io/SwS/"><i class="fas fa-globe"></i> Project</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">RLVR</span><span class="pub-tag">Data Synthesis</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--a">ACL 2025</span>
  <span class="pub-title">Chain-of-Reasoning: Towards Unified Mathematical Reasoning in Large Language Models via a Multi-Paradigm Perspective</span>
  <div class="pub-authors">Yiyao Yu, Yuxiang Zhang, Dongdong Zhang, Xiao Liang, <span class="me">Hengyuan Zhang</span>, et al., Yujiu Yang, Furu Wei</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2501.11110"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/microsoft/CoR"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Mathematical Reasoning</span><span class="pub-tag">Multi-Paradigm</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--preprint">Preprint 2026</span>
  <span class="pub-title">MMFormalizer: Multimodal Autoformalization in the Wild</span>
  <div class="pub-authors">Jing Xiong, Qi Han, Yunta Hsieh, Hui Shen, et al., <span class="me">Hengyuan Zhang</span>, Taiqiang Wu, Haochen Wang, Zhongwei Wan, Lingpeng Kong, Ngai Wong</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2601.03017"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://MMFormalizer.github.io/"><i class="fas fa-globe"></i> Project</a>
    <a class="pub-link" href="https://huggingface.co/datasets/menik1126/PhyX-AF"><i class="fas fa-database"></i> Dataset</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Multimodal</span><span class="pub-tag">Autoformalization</span><span class="pub-tag">Formal Reasoning</span><span class="pub-tag pub-tag--rank">Conference Preprint</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--b">NAACL 2025</span>
  <span class="pub-title">BPO: Towards Balanced Preference Optimization between Knowledge Breadth and Depth in Alignment</span>
  <div class="pub-authors">Sizhe Wang, Yongqi Tong, <span class="me">Hengyuan Zhang</span>, Dawei Li, Xin Zhang, Tianlong Chen</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2411.10914"><i class="fas fa-file-pdf"></i> Paper</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Alignment</span><span class="pub-tag">Preference Optimization</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
</div>

  </div>
</details>


<!-- =====================================================================
     Category 2 — Mechanistic Interpretability
     ===================================================================== -->
<span class='anchor' id='cat-mi'></span>
<div class="pub-cat-head">
  <i class="fas fa-microscope pub-cat-icon"></i>
  <span class="pub-cat-title">Mechanistic Interpretability</span>
  <span class="pub-cat-desc">Locating, steering and improving internal mechanisms of large language models.</span>
</div>

<!-- MI 2026 Survey -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">Computer Science Review 2026</div><img src='images/survey.png' alt="survey" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Locate, Steer, and Improve: A Practical Survey of Actionable Mechanistic Interpretability in Large Language Models</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Zhihao Zhang, Mingyang Wang, et al., Sophia Ananiadou, Tao Gui, Ruobing Xie, Hayden Kwok-Hay So, Hinrich Schütze, Xuanjing Huang, Qi Zhang, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2601.14004"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/Awesome-Actionable-MI-Survey"><i class="fas fa-code"></i> Code</a>
  <a class="pub-link" href="https://mp.weixin.qq.com/s/Nrd-hpkkN9HT6cfickVY0Q"><i class="fas fa-newspaper"></i> 机器之心</a>
</div>
<div class="pub-tags"><span class="pub-tag">Actionable Mechanistic Interpretability</span><span class="pub-tag">Survey</span><span class="pub-tag pub-tag--rank">JCR Q1 Journal (IF: 12.7)</span></div>
<div class="pub-note">This paper presents a practical survey that reframes mechanistic interpretability under a unified "Locate, Steer, and Improve" pipeline, systematically transforming MI from an observational analysis into an actionable framework for model intervention and improvement.</div>
</div>
</div>

<!-- Preprint AS 2026 Survey -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">Preprint 2026</div><img src='images/AS-Survey.png' alt="AS-Survey" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Attention Sink in Transformers: A Survey on Utilization, Interpretation, and Mitigation</span>
<div class="pub-authors">Zunhai Su, <span class="me">Hengyuan Zhang</span>, et al., Jing Xiong, Hui Shen, Chaofan Tao, Taiqiang Wu, Zhongwei Wan, Yulei Qian, Yuchen Xie, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2604.10098"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/ZunhaiSu/Awesome-Attention-Sink"><i class="fas fa-code"></i> Code</a>
  <a class="pub-link" href="https://mp.weixin.qq.com/s/lu8qvvJujGShtM7eHLeyBA"><i class="fas fa-newspaper"></i> 机器之心</a>
</div>
<div class="pub-tags"><span class="pub-tag">Attention Sink</span><span class="pub-tag">Interpretability</span><span class="pub-tag">Survey</span><span class="pub-tag pub-tag--rank">Journal Preprint</span></div>
<div class="pub-note">This paper presents the first comprehensive survey on Attention Sink (AS) in Transformers, systematically organizing existing research along three core dimensions—Fundamental Utilization, Mechanistic Interpretation, and Strategic Mitigation.</div>
</div>
</div>

<details class="pub-more">
  <summary><i class="fas fa-chevron-down pub-more-icon"></i> Show 4 more co-authored works</summary>
  <div class="pub-more-body">

<div class="pub-item">
  <span class="venue venue--a">ICLR 2027</span>
  <span class="pub-title">Massive Activations in Hybrid Linear Attention Large Language Models: Pre-Attention Spikes and Inter-Spike Plateaus</span>
  <div class="pub-authors">Zunhai Su, Bohan Sun, Xialie Zhuang, et al., <span class="me">Hengyuan Zhang</span>, Zhongzhu Zhou, Tiantian Zhang, Ngai Wong, Chuan-Wei Kuo</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2608.12149"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/StartLuxLabs/Massive-Activations-HLA"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Massive Activations</span><span class="pub-tag">Hybrid Linear Attention</span><span class="pub-tag">Model Quantization</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--b">EMNLP 2026</span>
  <span class="pub-title">Mechanistic Interpretability for Understanding Language Abilities in Large Language Models: A Survey</span>
  <div class="pub-authors">Xufeng Duan, Zhaoqian Yao, Xinyu Zhou, Zihao Fu, et al., <span class="me">Hengyuan Zhang</span>, Xuemei Tang, Ercong Nie, Zhenguang G Cai</div>
  <div class="pub-links">
    <a class="pub-link" href="https://www.preprints.org/frontend/manuscript/a14786d5a6978cc1256ff5f01e26b832/download_pub"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/xufengduan/Awesome-Language-MI-Survey"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Interpretability in Multilingualism</span><span class="pub-tag">Survey</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--b">CogSci 2024</span>
  <span class="pub-title">Understanding Multimodal Deep Neural Networks: A Concept Selection View</span>
  <div class="pub-authors">Chenming Shang, <span class="me">Hengyuan Zhang</span>, Hao Wen, Yujiu Yang</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2404.08964.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/HelloSCM/Concept_Selection"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Concept Bottleneck</span><span class="pub-tag">Cognitive Science</span><span class="pub-tag">Interpretability in Prediction</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--a">CVPR 2024</span>
  <span class="pub-title">Incremental Residual Concept Bottleneck Model</span>
  <div class="pub-authors">Chenming Shang, Shiji Zhou, <span class="me">Hengyuan Zhang</span>, Yujiu Yang, Xinzhe Ni, Yuwang Wang</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2404.08978.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/HelloSCM/Res-CBM"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Concept Bottleneck</span><span class="pub-tag">Interpretability in Prediction</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

  </div>
</details>


<!-- =====================================================================
     Category 3 — Agents & Benchmarks
     ===================================================================== -->
<span class='anchor' id='cat-agents'></span>
<div class="pub-cat-head">
  <i class="fas fa-robot pub-cat-icon"></i>
  <span class="pub-cat-title">Agents &amp; Benchmarks</span>
  <span class="pub-cat-desc">Evaluating coding and computer-using agents in live, long-horizon, real-world environments.</span>
</div>

<!-- NeurIPS 2026 OS-Omni -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">NeurIPS 2026</div><img src='images/Os-omini.png' alt="OS-Omni" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms</span>
<div class="pub-authors">Hui Shen, Yunta Hsieh, Jianing Ma, et al., <span class="me">Hengyuan Zhang</span>, Zunhai Su, Kanzhi Cheng, Dehan Kong, et al., Mi Zhang, Ping Luo, Wenhu Chen, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2611.34232"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/OS-Copilot/OS-Omni"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Computer-Using Agents</span><span class="pub-tag">Cross-Platform Benchmark</span><span class="pub-tag">Long-Horizon Workflows</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
<div class="pub-note">OS-Omni is a live cross-platform benchmark covering Windows, Ubuntu, macOS, iOS, Android and Web. Human studies show tasks need 67.5 interaction steps on average; the strongest agent reaches 68.5% success, still 8.8 points behind the human reference, and trails humans by more than 25 points on iOS and macOS.</div>
</div>
</div>

<!-- Preprint 2026 GameSWE -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">Preprint 2026</div><img src='images/GameSWE.png' alt="GameSWE" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">GameSWE: Evaluating Coding Agents in Live Game Runtimes</span>
<div class="pub-authors">Hui Shen, Zhihan Liu, Xingzhi Li, et al., <span class="me">Hengyuan Zhang</span>, Zunhai Su, Jing Xiong, Chaofan Tao, et al., Ngai Wong, Mi Zhang, Zhaoran Wang</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2611.39516"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/Touchstone-AI-Lab/Game-SWE"><i class="fas fa-code"></i> Code</a>
  <a class="pub-link" href="https://touchstone-ai-lab.github.io/bench/game-swe/"><i class="fas fa-globe"></i> Project</a>
</div>
<div class="pub-tags"><span class="pub-tag">Coding Agents</span><span class="pub-tag">Software Engineering Benchmark</span><span class="pub-tag">Live Runtime Evaluation</span><span class="pub-tag pub-tag--rank">Conference Preprint</span></div>
<div class="pub-note">GameSWE builds 150 repair and construction tasks from open-source mods across 12 games and 5 languages, graded by fail-to-pass and pass-to-pass tests executed inside the live runtime. The best agent resolves 69.0% of tasks, and 70.0% of unresolved attempts end with the agent believing its work is complete.</div>
</div>
</div>

<!-- EMNLP 2025 TreeReview -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">EMNLP 2025</div><img src='images/TreeReview.png' alt="TreeReview" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">TreeReview: A Dynamic Tree of Questions Framework for Deep and Efficient LLM-based Scientific Peer Review</span>
<div class="pub-authors">Yuan Chang, Ziyue Li, <span class="me">Hengyuan Zhang</span>, Yuanbo Kong, Yanru Wu, Zhijiang Guo, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2506.07642"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/YuanChang98/tree-review"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">LLM Agent Application</span><span class="pub-tag">Scientific Peer Review</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
<div class="pub-note">This paper proposes TreeReview, which models paper review as a hierarchical and bidirectional question-answering process, recursively decomposing high-level questions and aggregating answers from leaf to root. It yields more comprehensive, expert-aligned reviews while cutting LLM token usage by up to 80%.</div>
</div>
</div>


<!-- =====================================================================
     Category 4 — Model Adaptation, Efficiency & Robustness
     ===================================================================== -->
<span class='anchor' id='cat-efficient'></span>
<div class="pub-cat-head">
  <i class="fas fa-gauge-high pub-cat-icon"></i>
  <span class="pub-cat-title">Model Adaptation, Efficiency &amp; Robustness</span>
  <span class="pub-cat-desc">Fine-tuning, parameter-efficient adaptation, quantization, and reliability under distribution shift.</span>
</div>

<!-- EMNLP 2026 NSDS -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">EMNLP 2026</div><img src='images/NSDS.png' alt="NSDS" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Beyond Outliers: A Data-Free Layer-wise Mixed-Precision Quantization Approach Driven by Numerical and Structural Dual-Sensitivity</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Xinrong Chen, Zunhai Su, Xiao Liang, et al., Wei Zhang, Ruobing Xie, Lei Jiang, Hayden Kwok-Hay So, Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2603.17354"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/NSDS"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Model Quantization</span><span class="pub-tag">Data-Free</span><span class="pub-tag">Interpretability in Quantization</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
<div class="pub-note">This paper proposes NSDS, a data-free layer-wise mixed-precision quantization approach that leverages the dual-sensitivity of numerical and structural features to guide the bit allocation process.</div>
</div>
</div>

<!-- ACL 2025 ShifCon -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">ACL 2025</div><img src='images/ShifCon.png' alt="ShifCon" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">ShifCon: Enhancing Non-Dominant Language Capabilities with a Shift-based Contrastive Framework</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Chenming Shang, Sizhe Wang, Dongdong Zhang, Feng Yao, Renliang Sun, Yiyao Yu, Yujiu Yang, Furu Wei</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2410.19453"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/ShifCon"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Multilingualism</span><span class="pub-tag">Contrastive Learning</span><span class="pub-tag">Interpretability in Multilingualism</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
<div class="pub-note">This paper aims to enhance the performance of non-dominant languages by projecting their representations into the dominant language space. We pinpoint the optimal layer area for shifting representations via a subspace distance metric. <span style="color:#c0392b">(OpenReview Score: [4, 4, 4.5])</span></div>
</div>
</div>

<!-- EMNLP 2025 GuiLoMo -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">EMNLP 2025</div><img src='images/GuiLoMo.jpg' alt="GuiLoMo" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">GuiLoMo: Allocating Expert Number and Rank for LoRA-MoE via Bilevel Optimization with GuidedSelection Vectors</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Xinrong Chen, Xiao Liang, Ziyue Li, et al., Ngai Wong</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2506.14646"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/Liar406/Gui-LoMo"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">LoRA-MoE</span><span class="pub-tag">Parameter-Efficient Training</span><span class="pub-tag">Interpretability in Efficient Training</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
<div class="pub-note">This paper introduces a fine-grained strategy, i.e., GuiLoMo, for jointly allocating optimal layer-wise expert numbers and ranks in LoRA-MoE based on bilevel optimization with GuidedSelection vectors.</div>
</div>
</div>

<!-- ACL 2024 CoFiTune -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">ACL 2024</div><img src='images/CoFiTune.png' alt="CoFiTune" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Balancing Speciality and Versatility: A Coarse to Fine Framework for Mitigating Catastrophic Forgetting in Large Language Models</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Yanru Wu, Dawei Li, Zacc Yang, Rui Zhao, Yong Jiang, Fei Tan</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2404.10306.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/CoFiTune"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Catastrophic Forgetting</span><span class="pub-tag">Fine-tuning</span><span class="pub-tag">Interpretability in Knowledge Management</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
<div class="pub-note">This paper introduces a Coarse-to-Fine Fine-tuning framework (<em>CoFiTune</em>) that strikes a delicate balance between speciality and versatility. It pinpoints and updates specific modules that are crucial for speciality, while keeping other parameters frozen.</div>
</div>
</div>

<details class="pub-more">
  <summary><i class="fas fa-chevron-down pub-more-icon"></i> Show 2 more co-authored works</summary>
  <div class="pub-more-body">

<div class="pub-item">
  <span class="venue venue--a">CVPR 2026</span>
  <span class="pub-title">Residual Decoding: Mitigating Hallucinations in Large Vision-Language Models via History-Aware Residual Guidance</span>
  <div class="pub-authors">Xinrong Chen, Xu Chu, Yingmin Qiu, <span class="me">Hengyuan Zhang</span>, Jing Xiong, et al., Hayden Kwok-Hay So, Ngai Wong</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2602.01047"><i class="fas fa-file-pdf"></i> Paper</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Multimodal</span><span class="pub-tag">Hallucination Mitigation</span><span class="pub-tag">Training-Free Decoding</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--a">ACL 2026</span>
  <span class="pub-title">Quantifying the Robustness of Retrieval-Augmented Language Models Against Spurious Features in Grounding Data</span>
  <div class="pub-authors">Shiping Yang, Jie Wu, Wenbiao Ding, et al., <span class="me">Hengyuan Zhang</span>, Dongmei Zhang</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2503.05587"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/maybenotime/RAG-SpuriousFeatures"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">RAG Robustness</span><span class="pub-tag">Spurious Features</span><span class="pub-tag">Phenomenon Analysis</span><span class="pub-tag pub-tag--rank">CCF-A Conference</span></div>
</div>

  </div>
</details>


<!-- =====================================================================
     Category 5 — NLP Applications & Knowledge Mining
     ===================================================================== -->
<span class='anchor' id='cat-app'></span>
<div class="pub-cat-head">
  <i class="fas fa-graduation-cap pub-cat-icon"></i>
  <span class="pub-cat-title">NLP Applications &amp; Knowledge Mining</span>
  <span class="pub-cat-desc">Education technology, knowledge tracing, and definition generation.</span>
</div>

<!-- TKDD Q-MCKT -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">TKDD 2024</div><img src='images/Q-MCKT.png' alt="Q-MCKT" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">A Question-centric Multi-experts Contrastive Learning Framework for Improving the Accuracy and Interpretability of Deep Sequential Knowledge Tracing Models</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Zitao Liu, Chenming Shang, Dawei Li, Yong Jiang</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2403.07322.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://github.com/rattlesnakey/Q-MCKT"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Data Mining</span><span class="pub-tag">Knowledge Tracing</span><span class="pub-tag">Interpretability in Education Recommendation</span><span class="pub-tag pub-tag--rank">JCR Q1 Journal</span></div>
<div class="pub-note">This paper proposes Q-MCKT framework, which utilizes an item response theory-based prediction layer to generate interpretable prediction results by simultaneously modeling knowledge acquisition and question difficulty.</div>
</div>
</div>

<!-- Preprint 2024 LoReKT -->
<div class='paper-box'><div class='paper-box-image'><div class="thumb"><div class="badge">Preprint 2024</div><img src='images/LoReKT.png' alt="LoReKT" width="100%"></div></div>
<div class='paper-box-text'>
<span class="pub-title">Improving Low-Resource Knowledge Tracing Tasks by Supervised Pre-training and Importance Mechanism Fine-tuning</span>
<div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Zitao Liu, Shuyan Huang, Chenming Shang, Bojun Zhan, Yong Jiang</div>
<div class="pub-links">
  <a class="pub-link" href="https://arxiv.org/pdf/2403.06725.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
  <a class="pub-link" href="https://anonymous.4open.science/r/LoReKT-C619/README.md"><i class="fas fa-code"></i> Code</a>
</div>
<div class="pub-tags"><span class="pub-tag">Knowledge Tracing</span><span class="pub-tag">Education Recommendation</span><span class="pub-tag pub-tag--rank">Journal Preprint</span></div>
<div class="pub-note">This paper proposes LoReKT, a pre-training and fine-tuning framework for low-resource knowledge tracing. It simplifies DLKT architectures to a pure stack of transformer decoders, and uses an importance mechanism to prioritize updating highly important parameters during fine-tuning.</div>
</div>
</div>

<details class="pub-more">
  <summary><i class="fas fa-chevron-down pub-more-icon"></i> Show 3 more co-authored works</summary>
  <div class="pub-more-body">

<div class="pub-item">
  <span class="venue venue--b">EMNLP 2023</span>
  <span class="pub-title">Multi-level Contrastive Learning for Script-based Character Understanding</span>
  <div class="pub-authors">Dawei Li, <span class="me">Hengyuan Zhang</span>, Yanran Li, Shiping Yang</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/pdf/2310.13231v1.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/David-Li0406/Script-based-Character-Understanding"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Contrastive Learning</span><span class="pub-tag">Cognitive Science</span><span class="pub-tag pub-tag--rank">CCF-B Conference</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--workshop">ACL 2023 BEA</span>
  <span class="pub-title">Assisting Language Learners: Automated Trans-Lingual Definition Generation via Contrastive Prompt Learning</span>
  <div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Dawei Li, Yanran Li, Chenming Shang, Chufan Shi, Yong Jiang</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/abs/2306.06058"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/rattlesnakey/Prompt-Contrastive-Def-Gen"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Education</span><span class="pub-tag">Definition Generation</span><span class="pub-tag">Interpretability in Representation</span><span class="pub-tag pub-tag--rank">CCF-A Conference Workshop</span></div>
</div>

<div class="pub-item">
  <span class="venue venue--b">AACL 2022</span><span class="venue--note">(Oral)</span>
  <span class="pub-title">Fine-grained Contrastive Learning for Definition Generation</span>
  <div class="pub-authors"><span class="me">Hengyuan Zhang</span>, Dawei Li, Shiping Yang, Yanran Li</div>
  <div class="pub-links">
    <a class="pub-link" href="https://arxiv.org/abs/2210.00543"><i class="fas fa-file-pdf"></i> Paper</a>
    <a class="pub-link" href="https://github.com/rattlesnakey/Definition-Gneration-Contrastive"><i class="fas fa-code"></i> Code</a>
  </div>
  <div class="pub-tags"><span class="pub-tag">Education</span><span class="pub-tag">Definition Generation</span><span class="pub-tag">Interpretability in Representation</span><span class="pub-tag pub-tag--rank">Conference</span></div>
</div>

  </div>
</details>


<span class='anchor' id='-intern'></span>
# 💻 Internships

<div class="intern-grid">

  <div class="intern-card">
    <div class="intern-logo"><img src="/images/xiaomi-logo.png" alt="Xiaomi"></div>
    <div class="intern-body">
      <div class="intern-role">Xiaomi, AI Lab</div>
      <div class="intern-meta"><i class="far fa-calendar"></i> Mar. 2022 – Sept. 2022 · Beijing</div>
      <div class="intern-meta"><i class="fas fa-user-graduate"></i> Research Intern</div>
      <div class="intern-mentors">Working with <a href="https://scholar.google.com/citations?user=URdBBQUAAAAJ&hl=en">Yanran Li</a></div>
    </div>
  </div>

  <div class="intern-card">
    <div class="intern-logo"><img src="/images/tencent.png" alt="Tencent AI Lab"></div>
    <div class="intern-body">
      <div class="intern-role">Tencent, AI Lab</div>
      <div class="intern-meta"><i class="far fa-calendar"></i> Mar. 2023 – Jul. 2023 · Shenzhen</div>
      <div class="intern-meta"><i class="fas fa-user-graduate"></i> Research Intern</div>
      <div class="intern-mentors">Working with <a href="https://scholar.google.com/citations?user=aSJcgQMAAAAJ&hl=en">Wei Bi</a></div>
    </div>
  </div>

  <div class="intern-card">
    <div class="intern-logo"><img src="/images/sensetime.png" alt="Sensetime"></div>
    <div class="intern-body">
      <div class="intern-role">Sensetime, Research</div>
      <div class="intern-meta"><i class="far fa-calendar"></i> Aug. 2023 – Mar. 2024 · Shenzhen</div>
      <div class="intern-meta"><i class="fas fa-user-graduate"></i> Research Intern</div>
      <div class="intern-mentors">Working with <a href="https://scholar.google.com/citations?user=IhYATC0AAAAJ&hl=en">Fei Tan</a> and <a href="https://scholar.google.com/citations?user=cbYCaq4AAAAJ&hl=en">Ziqing Yang</a></div>
    </div>
  </div>

  <div class="intern-card">
    <div class="intern-logo"><img class="logo--amd" src="/images/AMD_logo.svg" alt="AMD"></div>
    <div class="intern-body">
      <div class="intern-role">AMD, Quantization Group</div>
      <div class="intern-meta"><i class="far fa-calendar"></i> Feb. 2025 – Aug. 2025 · Beijing</div>
      <div class="intern-meta"><i class="fas fa-user-graduate"></i> Research Intern</div>
      <div class="intern-mentors">Working with <a href="https://rocm.blogs.amd.com/authors/lin-zhao.html">Lin Zhao</a></div>
    </div>
  </div>

  <div class="intern-card">
    <div class="intern-logo"><img src="/images/MSRA.png" alt="Microsoft Research Asia"></div>
    <div class="intern-body">
      <div class="intern-role">Microsoft Research Asia, NLC Group</div>
      <div class="intern-meta"><i class="far fa-calendar"></i> Mar. 2024 – Dec. 2024 · Beijing</div>
      <div class="intern-meta"><i class="fas fa-user-graduate"></i> Research Intern</div>
      <div class="intern-mentors">Working with <a href="https://scholar.google.com/citations?user=w2qu71oAAAAJ&hl=en">Dongdong Zhang</a> and <a href="https://scholar.google.com/citations?user=G-V1VpwAAAAJ&hl=en">Furu Wei</a></div>
      <div class="intern-award">🏆 I got the <a href="https://my.feishu.cn/file/E9q9bP7uvo9bXOx5jIPcO61AnkW?from=from_copylink">"Microsoft Stars of Tomorrow" Award</a> during the internship</div>
    </div>
  </div>

  <div class="intern-card">
    <div class="intern-logo"><img src="/images/tencent-hunyuan.png" alt="Tencent Hunyuan"></div>
    <div class="intern-body">
      <div class="intern-role">Tencent, Hunyuan</div>
      <div class="intern-meta"><i class="far fa-calendar"></i> Sept. 2025 – Dec. 2026 · Shenzhen</div>
      <div class="intern-meta"><i class="fas fa-user-graduate"></i> Research Intern</div>
      <div class="intern-mentors">Working with <a href="https://scholar.google.com/citations?user=j3OX8KUAAAAJ&hl=en">Ruobing Xie</a></div>
      <div class="intern-program">
        <i class="fas fa-award" aria-hidden="true"></i>
        <span>Joined the <strong>Tencent Rhino-Bird Elite Research Program</strong> during this internship, and received the <a href="https://my.feishu.cn/file/SydHbB70jo2C3MxKLwScDFwHncb?from=from_copylink">"Outstanding Student (2/75)" Award</a>.</span>
      </div>
    </div>
  </div>

</div>


<br>
<span class='anchor' id='-honor'></span>

# 🏅 Selected Honors and Awards

<div class="honor-grid">
  <div class="honor-item"><span class="honor-year">2025</span><span>HKU Y S and Christabel Lung Postgraduate Scholarship (Top 3%, HKD $20,000)</span></div>
  <div class="honor-item"><span class="honor-year">2024</span><span>Tsinghua University Comprehensive First-Class Scholarship (Top 3%, RMB ¥10,000)</span></div>
  <div class="honor-item"><span class="honor-year">2023</span><span>Tsinghua University General Excellence Scholarship (Top 5%, RMB ¥4,000)</span></div>
  <div class="honor-item"><span class="honor-year">2019–21</span><span>National Scholarship (Top 1%, 3 Times, RMB ¥24,000)</span></div>
  <div class="honor-item"><span class="honor-year">2022</span><span>Outstanding Graduate Student of Beijing (Top 3%)</span></div>
  <div class="honor-item"><span class="honor-year">2021</span><span>Excellent League Member of Beijing (Top 3%)</span></div>
  <div class="honor-item"><span class="honor-year">2021</span><span>Merit Student of Beijing (Top 3%)</span></div>
  <div class="honor-item"><span class="honor-year">2021</span><span>Meritorious Winner of Interdisciplinary Contest in Modeling (Top 5%)</span></div>
  <div class="honor-item"><span class="honor-year">2020</span><span>Computer Design Competition National Second Prize (Top 5%)</span></div>
  <div class="honor-item"><span class="honor-year">2020</span><span>CUMCM-Beijing Area First Prize (Top 5%)</span></div>
  <div class="honor-item"><span class="honor-year">2022</span><span>Xiaomi Third Hacker Marathon Excellence (Top 7%, RMB ¥3,000)</span></div>
</div>



<!-- <br>
<span class='anchor' id='-miscellaneous'></span>
# ⛳️ Extracurricular Activities
- Vice Minister of the Academic Department, SIGS Student Union, Tsinghua University  -->


<br>
<span class='anchor' id='-miscellaneous'></span>
# 📌 Miscellaneous
 <!-- [[**Rednote**]] -->
## 📖 Academic & Community Engagement
- I once led the Academic Department of SIGS Student Union at Tsinghua University. During which, I organized academic activities such as academic forums and experience-sharing sessions. I am also a member of the Beijing Xiamen ECC (北京厦门企业商会), actively participating in sharing activities (<a class="inline-link" href="https://mp.weixin.qq.com/s/DFG97r0-hL12VYFAeshpHA"><i class="fas fa-arrow-up-right-from-square" aria-hidden="true"></i>event announcement</a>). Furthermore, I am keen on participating in academic events to present my ideas and making a positive impact on the community.

<div style="display: flex; justify-content: space-between; gap: 2%; margin-top: 15px;">
  <!-- 注意：请将这里的 src 替换为你真实的学术活动照片路径 -->
  <img src="images/academic1.jpg" alt="Academic Activity 1" style="width: 32%; border-radius: 8px; object-fit: cover; aspect-ratio: 4/3;" />
  <img src="images/academic2.jpg" alt="Academic Activity 2" style="width: 32%; border-radius: 8px; object-fit: cover; aspect-ratio: 4/3;" />
  <img src="images/academic3.jpg" alt="Academic Activity 3" style="width: 32%; border-radius: 8px; object-fit: cover; aspect-ratio: 4/3;" />
</div>


<ul class="misc-list">
  <li>I am actually a person with a strong desire to share. In my spare time, I actively write blogs on <a class="share-pill" href="https://www.xiaohongshu.com/user/profile/5b436cc5f7e8b976f413343f?xsec_token=YBv9botEIHUitz7ZFPPhcIIdqhpMeuw6qak58zvB3MiLc=&xsec_source=app_share&xhsshare=CopyLink&appuid=5b436cc5f7e8b976f413343f&apptime=1746533636&share_id=4cf62cfa0abb409ab33119e85f32af07"><img src="https://cdn.simpleicons.org/xiaohongshu/FF2442" alt="">Rednote</a>, <a class="share-pill" href="https://mp.weixin.qq.com/mp/profile_ext?action=home&__biz=Mzk0NTI3ODI2OQ==&scene=124#wechat_redirect"><img src="https://cdn.simpleicons.org/wechat/07C160" alt="">WeChat Official Account</a>, and <a class="share-pill" href="https://space.bilibili.com/14709944?spm_id_from=333.1007.0.0"><img src="https://cdn.simpleicons.org/bilibili/FB7299" alt="">Bilibili</a> (阿源的NLP碎碎念) to share knowledge and experiences. The selected blogs are as follows:
    <div class="blog-grid">
      <a class="blog-item" href="https://mp.weixin.qq.com/s/D4z8zHmr3cij5_d5rOgLwg"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>Interpreting Arithmetic Calculation Modules within LLMs</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/3693Q7NPnRoH0r4S0RiEDA?token=889452301&lang=zh_CN"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>Interpreting Security Modules within Large Language Model</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/8EB1q8w9DmIw_M7msK_cgw?token=889452301&lang=zh_CN"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>Do Llama Work in English?</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/-FHKqUieqJuO3VoTozS4Mw"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>Interpreting Linguistic Regions with in LLMs</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/udjiYzt7cwCdlH1a98ylbA"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>Prevent Catastrophic Forgetting via SoftMask Mechanism</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/hXMEQ7ZPF53-iyOzZRXXZg"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>The Key Components in Transformer</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/m3RHJ9q-RCkGL33AewdDUg"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>The Evaluation of Instruction Following</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/x61tHD896Leoz8DO-0weAg"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>Skill Localization of Large Language Model</span></a>
      <a class="blog-item" href="https://mp.weixin.qq.com/s/fQ6t96aqAgvRDAIjIt9QYA"><i class="fas fa-pen-nib" aria-hidden="true"></i><span>iMAge-guided Text GeneratIon with CLIP</span></a>
    </div>
  </li>
  <li>I also participated in social activities such as rural revitalization, representing Tsinghua in a Swiss "Global Warming" forum, and helping international students with Chinese, computer, and math.</li>
</ul>

<div style="display: flex; justify-content: space-between; gap: 2%; margin-top: 15px;">
  <!-- 注意：请将这里的 src 替换为你真实的学术活动照片路径 -->
  <img src="images/fuding.jpg" alt="Extra Activity 1" style="width: 32%; border-radius: 8px; object-fit: cover; aspect-ratio: 4/3;" />
  <img src="images/swiss.jpg" alt="Extra Activity 2" style="width: 32%; border-radius: 8px; object-fit: cover; aspect-ratio: 4/3;" />
  <img src="images/tutoring.jpg" alt="Extra Activity 3" style="width: 32%; border-radius: 8px; object-fit: cover; aspect-ratio: 4/3;" />
</div>

<br>

## 🎸 Hobbies & Life
- I used to be a guitarist 🎸 in a band when I was in high school. Also, I love playing badminton 🏸, table tennis 🏓 and, soccer ⚽️. During holidays, I will also seize any opportunity to travel around the world ⛳️.

<p style="margin-top: 20px; font-weight: bold; color: #555;">🎤 Band & Singing</p>
<div style="display: flex; flex-wrap: wrap; gap: 15px; justify-content: center; margin-top: 15px;">
<!-- 带有 Video 标签的 4 张唱歌照片 -->
  <div style="width: 22%; text-align: center; position: relative;">
    <!-- <img src="images/singing1.jpg" alt="Singing 1" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" /> -->
    <img src="images/singing4_1.png" alt="Singing 1" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: contain; background-color: #f8f9fa;" />
    <!-- 注意：请将这里的 href 替换为你真实的视频链接 -->
    <a href="https://www.bilibili.com/video/BV1T4411a7KH/?spm_id_from=333.1387.upload.video_card.click" target="_blank" style="display: inline-block; margin-top: 8px; padding: 4px 8px; background-color: #f8f9fa; border-radius: 4px; font-size: 0.85em; color: #d9534f; text-decoration: none; font-weight: bold; border: 1px solid #ddd; transition: 0.3s;">▶️ Watch Video</a>
  </div>
  <div style="width: 22%; text-align: center; position: relative;">
    <img src="images/singing3_1.jpg" alt="Singing 2" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
    <a href="https://www.bilibili.com/video/BV1d7411z7YY/?spm_id_from=333.1387.upload.video_card.click" target="_blank" style="display: inline-block; margin-top: 8px; padding: 4px 8px; background-color: #f8f9fa; border-radius: 4px; font-size: 0.85em; color: #d9534f; text-decoration: none; font-weight: bold; border: 1px solid #ddd; transition: 0.3s;">▶️ Watch Video</a>
  </div>
  <div style="width: 22%; text-align: center; position: relative;">
    <img src="images/singing1.jpg" alt="Singing 3" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
    <a href="https://xhslink.cn/o/12Ts05yJIa7" target="_blank" style="display: inline-block; margin-top: 8px; padding: 4px 8px; background-color: #f8f9fa; border-radius: 4px; font-size: 0.85em; color: #d9534f; text-decoration: none; font-weight: bold; border: 1px solid #ddd; transition: 0.3s;">▶️ Watch Video</a>
  </div>
  <div style="width: 22%; text-align: center; position: relative;">
    <img src="images/singing2.jpg" alt="Singing 4" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
    <a href="https://xhslink.cn/o/2hHmwf3llLf" target="_blank" style="display: inline-block; margin-top: 8px; padding: 4px 8px; background-color: #f8f9fa; border-radius: 4px; font-size: 0.85em; color: #d9534f; text-decoration: none; font-weight: bold; border: 1px solid #ddd; transition: 0.3s;">▶️ Watch Video</a>
  </div>
</div>

<p style="margin-top: 35px; font-weight: bold; color: #555;">🏸 Sports & Travel</p>
<div style="display: flex; flex-wrap: wrap; gap: 15px; justify-content: center;">
  <!-- 原有的 4 张图片 -->
  <div style="width: 22%; text-align: center;">
    <img src="images/badminton.jpg" alt="Life 1" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
  <div style="width: 22%; text-align: center;">
    <img src="images/life2_1.png" alt="Life 2" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
  <div style="width: 22%; text-align: center;">
    <img src="images/life3_1.png" alt="Life 3" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
  <div style="width: 22%; text-align: center;">
    <img src="images/life4.png" alt="Life 4" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>


  <!-- 剩余的 6 张兴趣/生活照片 -->
  <div style="width: 22%; text-align: center;">
    <img src="images/life5.jpg" alt="Life 5" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
  <div style="width: 22%; text-align: center;">
    <img src="images/life6.jpg" alt="Life 6" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
  <div style="width: 22%; text-align: center;">
    <img src="images/hollywood.jpg" alt="Life 7" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
  <div style="width: 22%; text-align: center;">
    <img src="images/life8_2.jpg" alt="Life 8" style="width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover;" />
  </div>
</div>


