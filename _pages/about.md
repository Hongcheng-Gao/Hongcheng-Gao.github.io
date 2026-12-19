---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<!-- {% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %} -->

<span class='anchor' id='about-me'></span>

<p>Hongcheng Gao (高鸿成) is a first-year Ph.D. student at the <a href="https://collegeai.tsinghua.edu.cn/">College of AI</a>, <a href="https://www.tsinghua.edu.cn/">Tsinghua University</a>. He received his M.S. degree in July 2026 in UCAS and his B.S. degree in Computer Science and Technology from <a href="https://cqu.edu.cn/">Chongqing University</a> in June 2023.</p>

<p>His research interests include <strong>foundation models</strong>, <strong>multimodal intelligence</strong>, and <strong>agentic systems</strong> for engineering, scientific, and physical-world applications.</p>

<p><em>He is also a co-founder and Chief Scientist at <a href="https://hexafuture.ai/">HexaFuture</a>. His team is looking for collaborators and interns. Please feel free to reach out.</em></p>

# 🔥 News

<style>
  .homepage-news-frame {
    --news-accent: #386888;
    border: 1px solid #91a9b9;
    border-radius: 0.45rem;
  }
  .homepage-news-toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: flex-end;
    gap: 0.4em;
    padding: 0.45em 0.8em;
    color: #234a66;
    background: #edf4f8;
    border-bottom: 1px solid #bdcfdc;
    border-radius: 0.4rem 0.4rem 0 0;
    font-size: 0.9em;
  }
  .homepage-news-toolbar[hidden] {
    display: none;
  }
  .homepage-news-toolbar button {
    padding: 0.2em 0.55em;
    color: inherit;
    font: inherit;
    background: white;
    border: 1px solid #87a1b3;
    border-radius: 0.3em;
    cursor: pointer;
  }
  .homepage-news-toolbar button:disabled {
    opacity: 0.48;
    cursor: default;
  }
  #homepage-news {
    max-height: 20em;
    overflow-y: auto;
    scrollbar-color: var(--news-accent) #edf4f8;
    scrollbar-gutter: stable;
    scroll-snap-type: y proximity;
  }
  #homepage-news > ul {
    display: block;
    margin: 0;
    padding: 0 0.8em 0 2em;
  }
  #homepage-news > ul > li {
    margin: 0;
    padding: 0.25em 0;
    line-height: 1.5;
    scroll-snap-align: start;
  }
  @media (max-width: 48rem) {
    #homepage-news > ul > li {
      padding: 0.1em 0;
      line-height: 1.35;
    }
  }
  #homepage-news:focus-visible, .homepage-news-toolbar button:focus-visible {
    outline: 2px solid var(--news-accent);
    outline-offset: -2px;
  }
</style>

<div class="homepage-news-frame">
<div class="homepage-news-toolbar" id="homepage-news-toolbar" hidden>
  <button type="button" id="homepage-news-newer" aria-controls="homepage-news" disabled>↑ Newer</button>
  <button type="button" id="homepage-news-older" aria-controls="homepage-news">Older ↓</button>
</div>
<div id="homepage-news" role="region" aria-label="News" tabindex="0">
<ul>
  <li><em>2026.12</em>: Five papers accepted to <a href="#iclr-2027"><strong>ICLR 2027</strong></a>.</li>
  <li><em>2026.10</em>: Selected as NeurIPS 2026 <strong>Top Area Chair</strong>.</li>
  <li><em>2026.06</em>: Two papers accepted to ICML 2026.</li>
  <li><em>2026.03</em>: Invited to serve as <strong>Area Chair</strong> for NeurIPS 2026 and <strong>Senior PC Member</strong> for CIKM 2026.</li>
  <li><em>2026.01</em>: One paper accepted to ICLR 2026.</li>
  <li><em>2025.11</em>: One paper accepted to AAAI 2026.</li>
  <li><em>2025.09</em>: Two papers accepted to NeurIPS 2025, with one <strong>Oral</strong>.</li>
  <li><em>2025.06</em>: One paper accepted to ICCV 2025.</li>
  <li><em>2025.06</em>: Invited to serve as <strong>Senior PC Member</strong> for CIKM 2025.</li>
  <li><em>2025.01</em>: Two papers accepted to ICLR 2025, with one <strong>Oral</strong>.</li>
  <li><em>2024.10</em>: Selected as NeurIPS 2024 <strong>Top Reviewer</strong>.</li>
  <li><em>2024.09</em>: Three papers accepted to NeurIPS 2024, with <strong>two Spotlights</strong>.</li>
  <li><em>2024.09</em>: Two papers accepted to EMNLP 2024.</li>
  <li><em>2024.05</em>: One paper accepted to ACL 2024.</li>
  <li><em>2024.04</em>: One paper accepted to NAACL 2024.</li>
  <li><em>2024.01</em>: 🎉 One paper accepted to ICLR 2024.</li>
  <li><em>2023.09</em>: 🎉 One paper accepted to NeurIPS 2023 (D&B Track).</li>
  <li><em>2023.05</em>: 🎉 One paper accepted to ACL 2023!</li>
  <li><em>2022.10</em>: 🎉 Two papers accepted by EMNLP 2022!</li>
  <li><em>2022.08</em>: 🎉 One paper accepted by NAACL 2022!</li>
</ul>
</div>
</div>

<script>
  (() => {
    const region = document.getElementById('homepage-news');
    const list = region.querySelector('ul');
    const pageSize = 10;
    const toolbar = document.getElementById('homepage-news-toolbar');
    const newer = document.getElementById('homepage-news-newer');
    const older = document.getElementById('homepage-news-older');
    const items = Array.from(list.children);
    const lastStart = Math.max(0, items.length - pageSize);
    let pageStart = 0;

    function updateButtons() {
      newer.disabled = region.scrollTop <= 1;
      older.disabled = region.scrollHeight - region.clientHeight - region.scrollTop <= 1;
    }

    function fitNews() {
      toolbar.hidden = items.length <= pageSize;
      if (toolbar.hidden) {
        region.style.maxHeight = 'none';
        return;
      }
      const top = items[pageStart].getBoundingClientRect().top;
      const bottom = items[pageStart + pageSize - 1].getBoundingClientRect().bottom;
      region.style.maxHeight = (bottom - top) + 'px';
      updateButtons();
    }

    function turnPage(direction) {
      const top = region.getBoundingClientRect().top;
      const first = items.findIndex(item => item.getBoundingClientRect().bottom > top + 1);
      pageStart = Math.max(0, Math.min(lastStart, first + direction * pageSize));
      fitNews();
      region.scrollTop = items[pageStart].getBoundingClientRect().top - list.getBoundingClientRect().top;
      updateButtons();
    }

    newer.addEventListener('click', () => turnPage(-1));
    older.addEventListener('click', () => turnPage(1));
    region.addEventListener('scroll', updateButtons, { passive: true });
    fitNews();
    if ('ResizeObserver' in window) {
      new ResizeObserver(fitNews).observe(list);
    } else {
      window.addEventListener('resize', fitNews);
    }
  })();
</script>

<!-- - *2022.06*: &nbsp;🎉🎉 Our textual backdoor learning toolkit *OpenBackdoor* has been released. Please check out [here](https://github.com/thunlp/OpenBackdoor)! -->

# 📝 Preprint&Technical Report
\* indicates equal contribution; † indicates corresponding author; ‡ indicates project lead.

- **Kimi k1.5: Scaling Reinforcement Learning with LLMs** [\[Paper\]](https://arxiv.org/abs/2501.12599)<br>
**Kimi Team**

- **Kimi-vl Technical Report** [\[Paper\]](https://arxiv.org/abs/2504.07491)<br>
**Kimi Team**

- **Kimi k2: Open Agentic Intelligence** [\[Paper\]](https://arxiv.org/abs/2507.20534)<br>
**Kimi Team**

- **Kimi k2.5: Visual Agentic Intelligence** [\[Paper\]](https://arxiv.org/abs/2602.02276)<br>
**Kimi Team**

- **Kimi K3: Open Frontier Intelligence** [\[Paper\]](https://arxiv.org/abs/2607.24653)<br>
**Kimi Team**

- **PerceptionBench: Evaluating Atomic Visual Perception in Multimodal Large Language Models** [\[Paper\]](https://arxiv.org/abs/2607.24957)<br>
**Kimi Team**

- **OpenWorldLib: A Unified Codebase and Definition of Advanced World Models** [\[Paper\]](https://arxiv.org/abs/2604.04707)<br>
**DataFlow Team**

- **Self-Evolving Coding Agents: From Digital Programs to Physical-World Intelligence** [\[Paper\]](https://arxiv.org/abs/2609.35432)<br>
**Hongcheng Gao**\*‡, Jingjing Zhou\*, Zelin Zheng, Shijia Ge, Jay Zhu, Yazhe Wang, Jianshu Zeng, Xuan Shangguan, Di Wu, Lingyu He, Zhiqi Jia, Sihang Wu†, Xiao He†

- **StreamOPD: A Post-Training Recipe with Spatio-Temporal Cue Gating for Streaming Video Understanding** [\[Paper\]](https://arxiv.org/abs/2608.16320)<br>
Keming Wu, Baoyi Wang, Kaichen Zhang, Xiang An, Zuhao Yang, Sudong Wang, Haowei Zhu, Tingxuan Huang, **Hongcheng Gao**, Bin Wang

- **AgentOmnia: Scaling Agentic Models for Full-Scenario Applications** [\[Paper\]](https://arxiv.org/abs/2607.23124)<br>
**AgentOmnia Team**

- **SpatialWorld: Benchmarking Interactive Spatial Reasoning of Multimodal Agents in Real-World Tasks** [\[Paper\]](https://arxiv.org/abs/2606.09669)<br>
**Hongcheng Gao**\*†, Hailong Qu\*, Jingyi Tang, Jiahao Wang, Zihao Huang, Hengkang Qiao et al.

- **JoyAI-Image: Awaking Spatial Intelligence in Unified Multimodal Understanding and Generation** [\[Paper\]](https://arxiv.org/abs/2605.04128)<br>
Joy Team

- **GuardReasoner: Towards Reasoning-based LLM Safeguards** [\[Paper\]](https://arxiv.org/abs/2501.18492)<br>
Yue Liu, **Hongcheng Gao**, Shengfang Zhai, Jun Xia, Tianyi Wu, Zhiwei Xue, Yulin Chen, Kenji Kawaguchi, Jiaheng Zhang, Bryan Hooi

- **StruEdit: Structured Outputs Enable the Fast and Accurate Knowledge Editing for Large Language Models** [\[Paper\]](https://arxiv.org/abs/2409.10132)<br>
Baolong Bi, Shenghua Liu, Yiwei Wang, Lingrui Mei, **Hongcheng Gao**, Junfeng Fang, Xueqi Cheng

- **Evaluating the Robustness of Text-to-image Diffusion Models against Real-world Attacks** [\[Paper\]](https://arxiv.org/abs/2306.13103)<br>
**Hongcheng Gao**, Hao Zhang, Yinpeng Dong, Zhijie Deng.<br>


# 📝 Publications
\* indicates equal contribution; † indicates corresponding author; ‡ indicates project lead.

<span class="anchor" id="iclr-2027"></span>

**2027**

- **EngiWorld: What Can Frontier Agents Deliver in Professional Engineering Environments?** [\[Paper\]](https://arxiv.org/abs/2609.37686)<br>
**Hongcheng Gao**\*†, Hailong Qu\*, Yu Lei\*, Henghui Sun, Haoyang Li, Yipeng Wei, Naihao Xue, Xiaohan Yu, Zhuo Tao et al.<br>
***ICLR 2027***

- **Make Code as Policy Great Again: Frontier Agents Write, Call, and Evolve Robot Tools** [\[Paper\]](https://arxiv.org/abs/2609.39018)<br>
Shijia Ge, Alex Zhou, Jianshu Zeng, Yexing Wan, Di Wu, Zelin Zheng, Yazhe Wang, Zhiqi Jia, Xuan Shangguan, Jay Zhu, Yijun Liu, Xiao He†, **Hongcheng Gao**†<br>
***ICLR 2027***

- **When the Simulator Fails, Not the Policy: Auditing Contact Artifacts in Simulated Robot Benchmarks** [\[Paper\]](https://arxiv.org/abs/2610.41857)<br>
Alex Zhou, Junhao Wu, **Hongcheng Gao**, Xueyang Zhou, Di Zhu, Zhenghao Zhang, Yixiao Huo, Yongchao Chen<br>
***ICLR 2027***

- **Suppression or Relocation? Safe-Anchored Relocation for LLM Unlearning** [\[OpenReview\]](https://openreview.net/forum?id=d943RAfDAV)<br>
Peng Cui, Xiaotian Lin, **Hongcheng Gao**, Luqing Wang, Yuyu Luo, Lijie Hu<br>
***ICLR 2027***

- **OmniaBench: Benchmarking General AI Agents Across Diverse Scenarios** [\[Paper\]](https://arxiv.org/abs/2607.14989)<br>
Chengyu Shen, Yujie Fu, Gangtao Xin, Yanheng Hou, Wenlong Fei, Guojie Zhu, Jiawei Li, **Hongcheng Gao** et al.<br>
***ICLR 2027***

**2026**

- **Exploring Hallucination of Large Multimodal Models in Video Understanding: Benchmark, Analysis and Mitigation** [\[Paper\]](https://arxiv.org/abs/2503.19622)<br>
**Hongcheng Gao**\*, Jiashu Qu\*, Jingyi Tang\*, Baolong Bi, Yue Liu, Hongyu Chen, Li Liang, Li Su, Qingming Huang.<br>
***TACL 2026***

- **Efficient Inference for Large Reasoning Models: A Survey** [\[Paper\]](https://arxiv.org/abs/2503.23077)<br>
Yue Liu, Jiaying Wu, Yufei He, **Hongcheng Gao**, Hongyu Chen, Baolong Bi, Jiaheng Zhang, Zhiqi Huang, Bryan Hooi.<br>
***IEEE TPAMI 2026***

- **TreeReasoner: Reinforcing Tool-Augmented Tree-of-Videos Reasoning** [\[Paper\]](https://openreview.net/forum?id=59PrehaK6T)<br>
**Hongcheng Gao**, Jingyi Tang, Zihao Huang, Liang Li, Li Su, Qingming Huang.<br>
***CVPRW 2026***

- **ExtendAttack: Attacking Servers of LRMs via Extending Reasoning** [\[Paper\]](https://arxiv.org/abs/2506.13737)<br>
Zhenhao Zhu, Yue Liu, Zhiwei Xu, Yingwei Ma, **Hongcheng Gao**, Nuo Chen, Yanpei Guo, Wenjie Qu, Huiying Xu, Zifeng Kang, Xinzhong Zhu, Jiaheng Zhang. <br>
***AAAI 2026***

- **How Far Are LLMs from Professional Poker Players? Revisiting Game-Theoretic Reasoning with Agentic Tool Use** [\[Paper\]](https://openreview.net/forum?id=vV54ShHvGi)<br>
Minhua Lin, Enyan Dai, Hui Liu, Xianfeng Tang, Yuliang Yan, Zhenwei Dai, Jingying Zeng, Zhiwei Zhang, Fali Wang, **Hongcheng Gao**, Chen Luo, Xiang Zhang, Qi He, Suhang Wang. <br>
***ICLR 2026***

- **Pixels, Patterns, but No Poetry: To See the World Like Humans** [\[Paper\]](https://arxiv.org/abs/2507.16863)<br>
**Hongcheng Gao**\*, Zihao Huang\*, Jingyi Tang\*, Lin Xu, Xinhao Li, Haoyang Li, Yue Liu, Minhua Lin, Xinlong Yang, Taihang Hu, Ge Wu, Balong Bi, Hongyu Chen, Olive Huang, Wentao Zhang<br>
***ICML 2026***

- **MedScope: Incentivizing "Think with Videos" for Clinical Reasoning via Coarse-to-Fine Tool Calling** [\[Paper\]](https://arxiv.org/abs/2602.13332)<br>
Wenjie Li, Yujie Zhang, Haoran Sun, Xingqi He, **Hongcheng Gao**, Chenglong Ma, Ming Hu, Guankun Wang, Shiyi Yao, Renhao Yang, Hongliang Ren, Lei Wang, Junjun He, Yankai Jiang<br>
***ICML 2026***

**2025**

- **FlowReasoner: Reinforcing Query-Level Meta-Agents** [\[Paper\]](https://arxiv.org/abs/2504.15257)<br>
**Hongcheng Gao**\*, Yue Liu\*, Yufei He, Longxu Dou, Chao Du, Zhijie Deng, Bryan Hooi, Min Lin, Tianyu Pang.<br>
***ICML 2025 Workshop***

- **Representation Entanglement for Generation: Training Diffusion Transformers Is Much Easier Than You Think** [\[Paper\]](https://arxiv.org/abs/2507.01467)<br>
Ge Wu, Shen Zhang, Ruijing Shi, Shanghua Gao, Zhenyuan Chen, Lei Wang, Zhaowei Chen, **Hongcheng Gao**, Yao Tang, Jian Yang, Ming-Ming Cheng, Xiang Li. <br>
***NeurIPS 2025***

- **Guardreasoner-vl: Safeguarding vlms via reinforced reasoning** [\[Paper\]](https://arxiv.org/abs/2505.11049)<br>
Yue Liu, Shengfang Zhai, Mingzhe Du, Yulin Chen, Tri Cao, **Hongcheng Gao**, Cheng Wang, Xinfeng Li, Kun Wang, Junfeng Fang, Jiaheng Zhang, Bryan Hooi<br>
***NeurIPS 2025***

- **Meta-Unlearning on Diffusion Models: Preventing Relearning Unlearned Concepts** [\[Paper\]](https://arxiv.org/abs/2410.12777)<br>
**Hongcheng Gao**\*, Tianyu Pang\*, Chao Du, Taihang Hu, Zhijie Deng, Min Lin. <br>
***ICCV 2025***

- **Spider 2.0: Evaluating language models on real-world enterprise text-to-sql workflows** [\[Paper\]](https://arxiv.org/abs/2411.07763)<br>
Fangyu Lei\*, Jixuan Chen\*, Yuxiao Ye, Ruisheng Cao, Dongchan Shin, Hongjin Su, Zhaoqing Suo, **Hongcheng Gao**, Wenjing Hu, Pengcheng Yin, Victor Zhong, Caiming Xiong, Ruoxi Sun, Qian Liu, Sida Wang, Tao Yu. <br>
***ICLR 2025***

- **Is factuality decoding a free lunch for llms? evaluation on knowledge editing benchmark** [\[Paper\]](https://arxiv.org/abs/2404.00216)<br>
Baolong Bi, Shenghua Liu, Yiwei Wang, Lingrui Mei, Junfeng Fang, **Hongcheng Gao**, Shiyu Ni, Xueqi Cheng. <br>
***ICLR 2025***

**2024**

- **Spider2-V: How Far Are Multimodal Agents From Automating Data Science and Engineering Workflows?** [\[Paper\]](https://arxiv.org/abs/2406.13233)<br>
Ruisheng Cao, Fangyu Lei, Haoyuan Wu, Jixuan Chen, Yeqiao Fu, **Hongcheng Gao** et al. <br>
***NeurIPS 2024 (Spotlight)***

- **Leveraging Catastrophic Forgetting to Develop Safe Diffusion Models against Malicious Finetuning** [\[Paper\]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d0949cbcec31c09431610553a284f94a-Abstract-Conference.html)<br>
Jiadong Pan\*, **Hongcheng Gao**\*, Zongyu Wu, Tanghang Hu, Li Su, Qingming Huang, Liang Li. <br>
***NeurIPS 2024 (Spotlight)***

- **Token Merging for Training-Free Semantic Binding in Text-to-Image Synthesis** [\[Paper\]](https://arxiv.org/abs/2411.07132)<br>
Taihang Hu, Linxuan Li, Joost van de Weijer, **Hongcheng Gao**, Fahad Shahbaz Khan, Jian Yang, Ming-Ming Cheng, Kai Wang, Yaxing Wang. <br>
***NeurIPS 2024***

- **AdaMoE: Token-Adaptive Routing with Null Experts for Mixture-of-Experts Language Models** [\[Paper\]](https://arxiv.org/abs/2406.13233)<br>
Zihao Zeng\*, Yibo Miao\*, **Hongcheng Gao**, Hao Zhang, Zhijie Deng. <br>
*Findings of **EMNLP 2024***.<br>

- **Adaptive Token Biaser: Knowledge Editing via Biasing Key Entities** [\[Paper\]](https://arxiv.org/abs/2406.12468)<br>
Baolong Bi, Shenghua Liu, Yiwei Wang, Lingrui Mei, **Hongcheng Gao**, Yilong Xu, Xueqi Cheng. <br>
*Findings of **EMNLP 2024***.<br>

- **Efficient Detection of LLM-generated Texts with a Bayesian Surrogate Model** [\[Paper\]](https://arxiv.org/abs/2305.16617)<br>
Zhijie Deng\*, **Hongcheng Gao**\*, Yibo Miao, Hao Zhang. <br>
*Findings of **ACL 2024***.<br>

- **Universal Prompt Optimizer for Safe Text-to-Image Generation** [\[Paper\]](https://arxiv.org/abs/2402.10882)<br>
Zongyu Wu\*, **Hongcheng Gao**\*, Yueze Wang, Xiang Zhang, Suhang Wang. <br>
***NAACL 2024***

- **Generative Pretraining in Multimodality** [\[Paper\]](https://arxiv.org/abs/2307.05222)<br>
Quan Sun\*, Qiying Yu\*, Yufeng Cui\*, Fan Zhang\*, Xiaosong Zhang\*, Yueze Wang, **Hongcheng Gao**, Jingjing Liu, Tiejun Huang, Xinlong Wang<br>
***ICLR 2024***

**2023**

- **Revisiting Out-of-distribution Robustness in NLP: Benchmark, Analysis, and LLMs Evaluations** [\[Paper\]](http://arxiv.org/abs/2306.04618)<br>
Lifan Yuan, Yangyi Chen, Ganqu Cui, **Hongcheng Gao**, Fangyuan Zou, Xingyi Cheng, Heng Ji, Zhiyuan Liu, Maosong Sun. <br>
***NeurIPS 2023 (D&B Track)***

- **From Adversarial Arms Race to Model-centric Evaluation: Motivating a Unified Automatic Robustness Evaluation Framework** [\[Paper\]](https://arxiv.org/abs/2305.18503)<br>
Yangyi Chen\*, **Hongcheng Gao**\*, Ganqu Cui\*, Lifan Yuan, Dehan Kong, Hanlu Wu, Ning Shi, Bo Yuan, Longtao Huang, Hui Xue, Zhiyuan Liu, Maosong Sun, Heng Ji. <br>
*Findings of **ACL 2023***.<br>

**2022**

- **Why Should Adversarial Perturbations be Imperceptible? Rethink the Research Paradigm in Adversarial NLP** [\[Paper\]](https://arxiv.org/abs/2210.10683)<br>
Yangyi Chen\*, **Hongcheng Gao**\*, Ganqu Cui, Fanchao Qi, Longtao Huang, Zhiyuan Liu, Maosong Sun. <br>
***EMNLP 2022***.<br>

- **Textual Backdoor Attacks Can Be More Harmful via Two Simple Tricks** [\[Paper\]](https://arxiv.org/abs/2110.08247)<br>
Yangyi Chen\*, Fanchao Qi\*, **Hongcheng Gao**, Zhiyuan Liu, Maosong Sun. <br>
***EMNLP 2022***.<br>

- **Exploring the Universal Vulnerability of Prompt-based Learning Paradigm** [\[Paper\]](https://arxiv.org/abs/2204.05239)<br>
Lei Xu, Yangyi Chen, Ganqu Cui, **Hongcheng Gao**, Zhiyuan Liu.<br>
*Findings of **NAACL 2022***.<br>

# 💻 Projects

- [RobTest](https://github.com/thunlp/RobTest): an open-source toolkit for textual model robustness evaluation.<br>
- [Spider2-V](https://github.com/xlang-ai/Spider2-V): a multimodal agent benchmark spanning the full data science and engineering workflow.<br>
- [OpenAttack](https://github.com/thunlp/OpenAttack): an open-source Python-based textual adversarial attack toolkit.<br>
- [Emu](https://github.com/baaivision/Emu): an open multimodal generalist for both image-to-text and text-to-image tasks.<br>

# 📄 Academic Services
- Area Chair / Senior PC Member:
  - 2026: NeurIPS, CIKM
  - 2025: NeurIPS, CIKM

- Reviewer / PC Member:
  - 2025: ICML, AISTATS, ICCV, ACL, ARR, ECAI<br>
  - 2024: NeurIPS (**Top Reviewer**), ICLR, CVPR, ACL, EMNLP, NAACL, ARR, Machine Learning, AISTATS.

<!-- # 📄 Academic Services
- Journey Reviews:
<a href="https://www.springer.com/journal/10994">Machine Learning</a>,  -->

<!-- **Conference Reviews**

2023: ACL, ARR.

2022: NeurIPS, EMNLP, ARR. --> 
