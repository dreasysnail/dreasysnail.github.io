---
permalink: /
title: "Yizhe Zhang"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
.highlight-box {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
  border-radius: 10px;
  margin: 25px 0;
  color: white;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.highlight-box a {
  color: #fff;
  text-decoration: underline;
  font-weight: bold;
}

.news-items {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin: 20px 0;
}

.news-item {
  background: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
  border-left: 3px solid #52adc8;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

.news-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(82, 173, 200, 0.15);
  border-left: 3px solid #667eea;
}

.news-date-badge {
  display: inline-block;
  background: #52adc8;
  color: white;
  padding: 4px 12px;
  border-radius: 15px;
  font-size: 0.85em;
  font-weight: 600;
  margin-bottom: 10px;
}

.news-item > strong {
  font-size: 1.05em;
  color: #2c3e50;
  display: block;
  margin-bottom: 8px;
}

.news-item a {
  color: #52adc8;
  text-decoration: none;
  font-weight: 500;
}

.news-item a:hover {
  text-decoration: underline;
}

.section-heading {
  font-size: 1.5em;
  font-weight: 700;
  margin-top: 30px;
  margin-bottom: 15px;
  color: #52adc8;
  border-left: 4px solid #52adc8;
  padding-left: 15px;
}

.research-topics {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 15px;
  margin: 20px 0;
}

.research-card {
  background: #f8f9fa;
  padding: 18px;
  border-radius: 8px;
  border-left: 3px solid #667eea;
  transition: transform 0.2s, box-shadow 0.2s;
  font-size: 0.95em;
  cursor: pointer;
}

.research-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
}

.research-card-link {
  text-decoration: none;
  color: inherit;
  display: block;
}

.research-card-link:hover .research-card {
  transform: translateY(-4px);
  box-shadow: 0 6px 16px rgba(102, 126, 234, 0.25);
  border-left: 3px solid #52adc8;
}

.research-card strong {
  font-size: 1.05em;
  color: #2c3e50;
  display: block;
  margin-bottom: 5px;
}

.bio-section {
  line-height: 1.8;
  font-size: 1.05em;
}

.service-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 15px 0;
}

.badge {
  background: #e9ecef;
  padding: 5px 12px;
  border-radius: 15px;
  font-size: 0.9em;
  color: #495057;
  border: 1px solid #dee2e6;
}

.visitor-tracker {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  margin: 20px 0;
}

.visitor-map {
  width: 100%;
  max-width: 650px;
}
</style>

## About Me

<div class="bio-section">

I am a <strong>Research Scientist</strong> at <a href="https://ai.meta.com">Meta</a>. My current work focuses on <strong>AutoResearch and AI scientist systems</strong>: evaluating, training, and optimizing recursive self-improvement (RSI) loops, especially <strong>inference optimization</strong>, and developing <strong>latent reasoning</strong> that improves model performance without increasing latency.

I build systems that <strong>close the loop between hypothesis and result</strong>: agents that write and run code, the <strong>environments and verifiers</strong> they train against, and <strong>post-training</strong> methods that let a model improve itself without a teacher. Recent work spans code agents (<a href="https://github.com/SWE-Gym/SWE-Gym">SWE-Gym</a>, <a href="https://arxiv.org/abs/2402.01030">CodeAct</a>), agentic evaluation (<a href="https://github.com/apple/ToolSandbox">ToolSandbox</a>, <a href="https://arxiv.org/abs/2603.01357">ASTRA-bench</a>), self-improvement (<a href="https://github.com/apple/ml-ssd">SSD</a>), latent reasoning (<a href="https://arxiv.org/abs/2510.04573">LaDiR</a>, <a href="https://github.com/apple/ml-clara">CLaRa</a>, <a href="https://arxiv.org/abs/2602.01705">LaDi-RL</a>), and text diffusion (<a href="https://github.com/apple/ml-diffucoder">DiffuCoder</a>, <a href="https://arxiv.org/abs/2510.01329">CADD</a>, <a href="https://arxiv.org/abs/2509.20624">FS-DFM</a>).

Before joining Meta in May 2026, I was a <strong>Staff Research Scientist</strong> at <a href="https://machinelearning.apple.com">Apple MLR</a> (2022–2026). Previously, I worked at <a href="https://ai.meta.com">Meta AI</a> and <a href="https://www.microsoft.com/en-us/research/group/natural-language-processing/">Microsoft Research</a> on natural language generation and pre-training (including <a href="https://github.com/microsoft/DialoGPT">DialoGPT</a>).

I received my <strong>Ph.D.</strong> and <strong>M.S.</strong> degrees from <a href="https://gradschool.duke.edu">Duke University</a>. Before that, I received my <strong>B.Sc. degree in Physics</strong> from <a href="http://dii.nju.edu.cn/kuangym/?lang=en">Nanjing University</a>, Kuang Yaming Honors School, in 2011.

</div>

<div class="highlight-box">
<strong>What I want to build</strong><br>
I want to build AI with genuine <strong>intuition</strong>—models that form a strong first guess, put it to the test, and learn from what comes back, getting better without a teacher. I think the shortest path runs through <strong>code</strong>, where a hunch is cheap to check, and through models that see the answer before they argue for it, rather than narrating every step. <a href="/posts/2026/08/what-i-want-to-build/">Read the full vision →</a>
</div>

---

<div class="section-heading">News</div>

<div class="news-items">
  <div class="news-item">
    <div class="news-date-badge">Dec 2026</div>
    <strong>8 Papers Accepted to ICLR 2027</strong>
    Our work advances autonomous research, agent skills, efficient reasoning, and diffusion language models:
    <ul style="margin: 8px 0 0; padding-left: 20px;">
      <li><a href="https://openreview.net/forum?id=T4I5nd5qHf"><strong>HarnessTTT</strong></a>: Learns agent harnesses from scientific-discovery feedback while keeping the executor frozen.</li>
      <li><a href="https://openreview.net/forum?id=spFrOKHwhv"><strong>SkillFM</strong></a>: Generates task-conditioned agent skills through single-step latent flow matching.</li>
      <li><a href="https://openreview.net/forum?id=jBge92WJps"><strong>NF-CoT</strong></a>: Models continuous thoughts with normalizing flows for efficient reasoning with exact likelihoods and KV-cache-compatible decoding.</li>
      <li><a href="https://openreview.net/forum?id=ERyfhFnfcY"><strong>LT2</strong></a>: Combines looped transformers, linear attention, and historical KV replay to improve the efficiency-quality trade-off.</li>
      <li><a href="https://openreview.net/forum?id=MWwGSaKNXE"><strong>Uni-LaDiR</strong></a>: Unifies multimodal reasoning in a shared latent space to reduce the cost of switching between modalities.</li>
      <li><a href="https://openreview.net/forum?id=8QDrmv2Qn9"><strong>LaDi-RL</strong></a>: Uses reinforcement learning over latent diffusion trajectories to improve math and code reasoning while preserving diversity.</li>
      <li><a href="https://openreview.net/forum?id=ZZnPPrOTIA"><strong>MAPLE</strong></a>: Uses teacher-derived token dependencies to guide masked-diffusion training while preserving parallel decoding.</li>
      <li><a href="https://openreview.net/forum?id=k9hRsLVqDf"><strong>CrossDLM</strong></a>: Distills autoregressive knowledge into diffusion language models using sequence-context-aware supervision for bidirectional reconstruction.</li>
    </ul>
  </div>

  <div class="news-item">
    <div class="news-date-badge">Oct 2026</div>
    <strong>Senior Area Chair for ICML 2027</strong>
    I will serve as a Senior Area Chair for ICML 2027.
  </div>

  <div class="news-item">
    <div class="news-date-badge">Oct 2026</div>
    <strong>RSI-Inference Released</strong>
    A long-horizon benchmark for coding agents that improve LLM inference systems: 37 tasks spanning new-model support, inference optimization, and regression fixes in vLLM and SGLang, evaluated on real GPUs. <a href="https://htmlpreview.github.io/?https://github.com/apple-aiml-research/ml-rsi-inference-bench/blob/main/docs/leaderboard.html">Leaderboard</a> <a href="https://github.com/apple-aiml-research/ml-rsi-inference-bench">GitHub</a>
  </div>

  <div class="news-item">
    <div class="news-date-badge">Oct 2026</div>
    <strong>Hosting a NeurIPS 2026 Workshop on Diffusion Language Models</strong>
    We’re co-organizing <a href="https://7amin.github.io/diffulm-neurips2026/"><strong>DiffuLM: Foundations, Efficiency, and Reasoning</strong></a>, the first NeurIPS workshop dedicated to diffusion language models. Join us on December 11 in Sydney for invited talks, paper presentations, and a panel discussion.
  </div>

  <div class="news-item">
    <div class="news-date-badge">Sep 2026</div>
    <strong>4 Papers Accepted to NeurIPS 2026</strong>
    Our work advances efficient generation and self-improving models, covering energy-guided distillation for few-step discrete flow matching (<a href="https://arxiv.org/abs/2605.07924"><strong>Trajectory as the Teacher</strong></a>), denoising-aware credit assignment for reinforcement learning in diffusion language models (<a href="https://arxiv.org/abs/2605.16342"><strong>DACA-GRPO</strong></a>), unified multimodal generation with language models and normalizing flows (<a href="https://arxiv.org/abs/2605.08029"><strong>STARFlow2</strong></a>), and self-training from test-time scaling (<a href="https://arxiv.org/abs/2605.11299"><strong>Primal Generation, Dual Judgment</strong></a>).
  </div>

  <div class="news-item">
    <div class="news-date-badge">May 2026</div>
    <strong>Joined Meta</strong>
    I joined Meta as a Research Scientist, working on recursive self-improvement, inference optimization, and latent reasoning.
  </div>

  <div class="news-item">
    <div class="news-date-badge">Apr 2026</div>
    <strong>SSD Released</strong>
    Simple self-distillation boosts Qwen3-30B from 42.4% to 55.3% pass@1 on LiveCodeBench v6—no external verifiers or teachers needed. <a href="https://arxiv.org/abs/2604.01193">Paper</a> <a href="https://github.com/apple/ml-ssd">GitHub</a> <img src="https://img.shields.io/github/stars/apple/ml-ssd?style=social" alt="GitHub stars" style="vertical-align: middle; margin-left: 5px;">
  </div>

  <div class="news-item">
    <div class="news-date-badge">Feb 2026</div>
    <strong>LaDi-RL Released</strong>
    Latent reasoning + RL achieving 20.5 on AIME25 and 52.7 on LCB v6 for an 8B model with 2x faster reasoning. Surprisingly, RL for latent reasoning doesn't suffer from entropy/diversity collapse! <a href="https://arxiv.org/abs/2602.01705">Paper</a>
  </div>

  <div class="news-item">
    <div class="news-date-badge">Jan 2026</div>
    <strong>6 Papers Accepted to ICLR 2026</strong>
    Our work on diffusion-based language models continues to advance, covering masked diffusion for code generation (<a href="https://arxiv.org/abs/2506.20639">DiffuCoder</a>), latent diffusion for text reasoning (<a href="https://arxiv.org/abs/2510.04573">LaDiR</a>), few-step diffusion for long text generation (<a href="https://arxiv.org/abs/2509.20624">FS-DFM</a>), continuous augmentation for discrete diffusion (<a href="https://arxiv.org/abs/2510.01329">CADD</a>), adaptive reward shaping for efficient reasoning (<a href="https://arxiv.org/abs/2505.15612">LASER</a>), and Bayesian experimental design with LLMs (<a href="https://arxiv.org/abs/2508.21184">BED-LLM</a>).
  </div>

  <div class="news-item">
    <div class="news-date-badge">Dec 2025</div>
    <strong>CLaRa Released</strong>
    CLaRa bridges retrieval and generation with continuous latent reasoning. 1k+ GitHub stars! <a href="https://github.com/apple/ml-clara">GitHub</a> <img src="https://img.shields.io/github/stars/apple/ml-clara?style=social" alt="GitHub stars" style="vertical-align: middle; margin-left: 5px;">
  </div>

  <div class="news-item">
    <div class="news-date-badge">Jul 2025</div>
    <strong>DiffuCoder Released</strong>
    Masked diffusion for code generation with Coupled-GRPO, achieving +4.4% on EvalPlus. <a href="https://github.com/apple/ml-diffucoder">GitHub</a> <img src="https://img.shields.io/github/stars/apple/ml-diffucoder?style=social" alt="GitHub stars" style="vertical-align: middle; margin-left: 5px;">
  </div>

  <div class="news-item">
    <div class="news-date-badge">May 2025</div>
    <strong>SWE-Gym at ICML 2025</strong>
    A training environment for software-engineering agents and verifiers—now <strong>1.8M+ dataset downloads/month</strong> on Hugging Face. Training on ~500 trajectories yields strong SWE-bench gains, and a learned verifier gives log-linear inference-time scaling. <a href="https://arxiv.org/abs/2412.21139">Paper</a> <a href="https://github.com/SWE-Gym/SWE-Gym">GitHub</a> <img src="https://img.shields.io/github/stars/SWE-Gym/SWE-Gym?style=social" alt="GitHub stars" style="vertical-align: middle; margin-left: 5px;">
  </div>
</div>

---

<div class="section-heading">Research Interests</div>

My research focuses on giving language models stronger **intuition** and generalization, with the code domain as the main proving ground:

<div class="research-topics">
  <a href="/publications/#code-llm-agents" class="research-card-link">
    <div class="research-card">
      <strong>Code LLMs & Agents</strong>
      Coding models and autonomous software agents, and the environments and verifiers they learn against
    </div>
  </a>

  <a href="/publications/#coding-ai-scientist" class="research-card-link">
    <div class="research-card">
      <strong>AI Scientist</strong>
      Agents that form their own hypotheses, design and run experiments, and learn from the results
    </div>
  </a>

  <a href="/publications/#long-horizon-planning" class="research-card-link">
    <div class="research-card">
      <strong>Long-Horizon Planning & Reasoning</strong>
      Multi-step reasoning, planning, and agentic benchmarks that stress long horizons
    </div>
  </a>

  <a href="/publications/#rag-reasoning" class="research-card-link">
    <div class="research-card">
      <strong>RAG & Latent Reasoning</strong>
      Retrieval-augmented generation and reasoning in a compressed, continuous latent space
    </div>
  </a>

  <a href="/publications/#text-diffusion" class="research-card-link">
    <div class="research-card">
      <strong>Text Diffusion Models</strong>
      Non-autoregressive generation through diffusion, for text and code
    </div>
  </a>
</div>

<div class="highlight-box">
<strong>Collaborations</strong><br>
I am always happy to hear from strong students and researchers interested in <strong>code agents, post-training and self-improvement, latent reasoning, text diffusion, and the AI scientist</strong>. Feel free to reach out by <a href="mailto:yizhezhang10@gmail.com">email</a> with your latest CV.
</div>

---

<div class="section-heading">Academic Service</div>

**Senior Area Chair:**

<div class="service-badges">
  <span class="badge">ICML 2027</span>
</div>

**Area Chair / Senior Program Committee:**

<div class="service-badges">
  <span class="badge">ICLR 2023-2026</span>
  <span class="badge">ICML 2022-2026</span>
  <span class="badge">NeurIPS 2020-2026</span>
  <span class="badge">ACL 2020-2021</span>
  <span class="badge">EMNLP 2022</span>
  <span class="badge">NAACL 2023</span>
  <span class="badge">AAAI 2018-2021</span>
</div>

**Editorial Roles:**
- **Action Editor** for Transactions on Machine Learning Research (TMLR, since 2023)
- **Action Editor** for ACL Rolling Review (ARR, since 2023)

**Organization:**
- Organization Committee Member, ACL 2020

---

<div class="section-heading">Visitor Map</div>

<div class="visitor-tracker">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=dreasysnail.github.io&amp;left_color=%232c3e50&amp;right_color=%233498db&amp;left_text=Page%20Views" alt="Page views" style="border-radius: 6px;">
  <div class="visitor-map">
    {% if site.mapmyvisitors_id %}
    <script type="text/javascript" id="mapmyvisitors" src="https://mapmyvisitors.com/map.js?d={{ site.mapmyvisitors_id | url_encode }}&amp;cl=ffffff&amp;w=a"></script>
    {% else %}
    <script type="text/javascript" id="clustrmaps" src="https://clustrmaps.com/map_v2.js?d=BKvwLE-wb4FnDWME9A_55wQ5wkYK4jb0k6AobZ72d5o&amp;cl=ffffff&amp;w=a"></script>
    {% endif %}
  </div>
</div>
