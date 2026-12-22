---
permalink: /
title: "Yulin Luo - Homepage"
excerpt: "Ph.D. candidate at Peking University. Research on open-world generalization for embodied intelligence."
author_profile: true
redirect_from:
  - /about/
  - /about.html
header:
  og_image: images/og-card.png       # 站外分享（Google/微信/Twitter）用图
  teaser: images/og-card.png          # 站内缩略图
---


<span class='anchor' id='about-me'></span>
My name is <strong class="intro-name">Yulin Luo</strong> (罗峪霖). I am a Ph.D. candidate at the <a href="https://cs.pku.edu.cn/" class="intro-link">School of Computer Science</a>, Peking University (since 2023), advised by Prof. <a href="https://www.shanghangzhang.com/" class="intro-link">Shanghang Zhang</a>. Previously, I received my B.Eng. in Automation from Shanghai Jiao Tong University in 2023. My research focuses on <em class="intro-vision">open-world generalization for embodied intelligence</em>. More details are available in my <a href="/files/Yulin_Luo_CV.pdf" class="intro-link">curriculum vitae</a>.

<details class="quick-jump-nav">
  <summary aria-label="Open section navigation">
    <i class="fas fa-compass"></i>
    <span>Sections</span>
  </summary>
  <nav aria-label="Quick section navigation">
    <a href="#about-me"><i class="fas fa-arrow-up"></i><span>Top</span></a>
    <a href="#news"><i class="fas fa-fire"></i><span>News</span></a>
    <a href="#education"><i class="fas fa-graduation-cap"></i><span>Education</span></a>
    <a href="#experience"><i class="fas fa-briefcase"></i><span>Experience</span></a>
    <a href="#publications"><i class="fas fa-file-lines"></i><span>Publications</span></a>
    <a href="#awards"><i class="fas fa-trophy"></i><span>Awards</span></a>
    <a href="#services"><i class="fas fa-glasses"></i><span>Services</span></a>
    <a href="#interests"><i class="fas fa-futbol"></i><span>Interests</span></a>
    <a href="#travel"><i class="fas fa-plane"></i><span>Travel</span></a>
    <a href="#friends"><i class="fas fa-link"></i><span>Friends</span></a>
  </nav>
</details>


<section class="agenda-section" aria-labelledby="research-agenda-title">
  <div class="agenda-header">
    <h2 id="research-agenda-title">Research Agenda</h2>
    <p>Closing the loop between embodied foundation models, goal-aligned evaluation, and data co-evolution.</p>
  </div>
  <div class="agenda-pillars">
    <div class="agenda-pillar">
      <div class="pillar-index">01</div>
      <h3>Generalizable Models</h3>
      <p>Foundation architectures generalizing across objects, skills, and embodiments.</p>
      <div class="pillar-links">
        <a href="#pub-deepvision-vla">DeepVision-VLA <span>MM&apos;26</span></a>
        <a href="#pub-moase">MoASE <span>AAAI&apos;26</span></a>
      </div>
    </div>
    <div class="agenda-pillar">
      <div class="pillar-index">02</div>
      <h3>Goal-Aligned Benchmarks</h3>
      <p>Realistic diagnostic benchmarks predictive of open-world robot performance.</p>
      <div class="pillar-links">
        <a href="#pub-robobench">RoboBench <span>ECCV&apos;26</span></a>
      </div>
    </div>
    <div class="agenda-pillar">
      <div class="pillar-index">03</div>
      <h3>Model&ndash;Data Co-Evolution</h3>
      <p>Turning diagnosed failure modes into targeted data and model redesign.</p>
      <div class="pillar-links">
        <a href="#pub-ssd-llm">SSD-LLM <span>ECCV&apos;24</span></a>
      </div>
    </div>
  </div>
  <figure class="generalization-figure agenda-figure">
    <img src="images/open_world_generalization_teaser_en.webp?v=20261218-editorial" alt="Open-world generalization ladder for embodied intelligence" width="2400" height="1350" decoding="async" fetchpriority="high">
    <figcaption>Open-world generalization ladder for embodied intelligence &mdash; click to expand.</figcaption>
  </figure>
</section>

<span class='anchor' id='news'></span>
# News
<div class="news-panel">
  <ul class="news-stream">
    <li>
      <span class="news-date">2026.12</span>
      <div class="news-body"><a class="news-paper-link" href="https://www.pi.website/blog/pi1" target="_blank" rel="noopener">Physical Intelligence &pi;<sub>1</sub></a> adopts <a class="news-paper-link" href="#pub-robobench">RoboBench</a> in its vision-language evaluation suite.</div>
    </li>
    <li>
      <span class="news-date">2026.07</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-deepvision-vla">DeepVision-VLA</a> accepted to <strong>ACM MM 2026</strong> <span class="news-role">(first author)</span>.</div>
    </li>
    <li>
      <span class="news-date">2026.07</span>
      <div class="news-body">
        <a class="news-paper-link" href="#pub-robobench">RoboBench</a> accepted to <strong>ECCV 2026</strong> <span class="news-role">(first author)</span>.
        <span class="news-evaluations" role="group" aria-label="RoboBench external evaluations">
          <span class="news-evaluations-label">External evaluations</span>
          <a class="news-evaluation-link" href="https://www.pi.website/blog/pi1" target="_blank" rel="noopener"><span>Physical Intelligence &pi;<sub>1</sub></span><time datetime="2026-12">2026.12</time></a>
          <a class="news-evaluation-link" href="https://arxiv.org/abs/2611.26519" target="_blank" rel="noopener"><span>ACE-Brain-0.7</span><time datetime="2026-11">2026.11</time></a>
          <a class="news-evaluation-link" href="https://arxiv.org/abs/2609.24526" target="_blank" rel="noopener"><span>Li Auto ME-VLM</span><time datetime="2026-09">2026.09</time></a>
          <a class="news-evaluation-link" href="https://arxiv.org/abs/2609.19659" target="_blank" rel="noopener"><span>ZTE EmbodiedMind</span><time datetime="2026-09">2026.09</time></a>
          <a class="news-evaluation-link" href="https://github.com/Tencent-Hunyuan/HY-Embodied" target="_blank" rel="noopener"><span>Tencent HY-Embodied</span><time datetime="2026-07">2026.07</time></a>
        </span>
      </div>
    </li>
    <li>
      <span class="news-date">2025.11</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-moase">MoASE</a> accepted as <span class="news-highlight-oral">Oral</span> at <strong>AAAI 2026</strong> <span class="news-role">(co-first author)</span>.</div>
    </li>
    <li>
      <span class="news-date">2025.09</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-seear1">SEEA-R1</a> accepted to <strong>NeurIPS 2025</strong>.</div>
    </li>
    <li>
      <span class="news-date">2025.04</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-robomind">RoboMIND</a> accepted to <strong>RSS 2025</strong>.</div>
    </li>
    <li>
      <span class="news-date">2025.01</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-draw-and-understand">Draw-and-Understand</a> accepted to <strong>ICLR 2025</strong>.</div>
    </li>
    <li>
      <span class="news-date">2024.07</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-ssd-llm">SSD-LLM</a> accepted to <strong>ECCV 2024</strong> <span class="news-role">(first author)</span>.</div>
    </li>
    <li>
      <span class="news-date">2023.12</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-mofme">MoFME</a> accepted to <strong>AAAI 2024</strong>.</div>
    </li>
    <li>
      <span class="news-date">2023.09</span>
      <div class="news-body">Started Ph.D. at <strong>Peking University</strong>, advised by Prof. <a href="https://www.shanghangzhang.com/" target="_blank" rel="noopener">Shanghang Zhang</a>.</div>
    </li>
    <li>
      <span class="news-date">2023.06</span>
      <div class="news-body">Graduated with B.Eng. in Automation from <strong>Shanghai Jiao Tong University</strong>.</div>
    </li>
    <li>
      <span class="news-date">2022.06</span>
      <div class="news-body"><a class="news-paper-link" href="#pub-randstainna">RandStainNA</a> accepted to <strong>MICCAI 2022</strong> <span class="news-role">(co-first author)</span>.</div>
    </li>
  </ul>
</div>

<span class='anchor' id='education'></span>
# Education
<div class="cv-list">
  <div class="cv-row">
    <img class="cv-logo" src="images/pku-logo-official.png" alt="Peking University logo" width="360" height="360" decoding="async" loading="lazy">
    <div class="cv-main">
      <div class="cv-top">
        <h3>Peking University</h3>
        <span class="cv-period">2023.09 &ndash; Present</span>
      </div>
      <div class="cv-role">Ph.D. Candidate, School of Computer Science</div>
      <div class="cv-desc">Advisor: Prof. <a href="https://www.shanghangzhang.com/" target="_blank" rel="noopener">Shanghang Zhang</a></div>
    </div>
  </div>
  <div class="cv-row">
    <img class="cv-logo" src="images/sjtu-logo-official.svg" alt="Shanghai Jiao Tong University logo" width="75" height="75" decoding="async" loading="lazy">
    <div class="cv-main">
      <div class="cv-top">
        <h3>Shanghai Jiao Tong University</h3>
        <span class="cv-period">2019.09 &ndash; 2023.06</span>
      </div>
      <div class="cv-role">B.Eng. in Automation, School of Electronic Information and Electrical Engineering</div>
      <div class="cv-desc">GPA: 3.87 / 4.30 &middot; Major Rank: 2 / 89</div>
    </div>
  </div>
</div>

<span class='anchor' id='experience'></span>
# Research Experience
<div class="cv-list">
  <div class="cv-row">
    <img class="cv-logo" src="images/evophys-logo-official.png" alt="EvoPhys logo" width="1182" height="1182" decoding="async" loading="lazy">
    <div class="cv-main">
      <div class="cv-top">
        <h3><a href="https://evophys.com/" target="_blank" rel="noopener">EvoPhys</a> <span class="cn-name">(宇万智能)</span></h3>
        <span class="cv-period">2026.07 &ndash; Present</span>
      </div>
      <div class="cv-role">Chief AI Officer (CAIO)</div>
      <div class="cv-desc">Unified foundation models integrating world engine and world policy.</div>
    </div>
  </div>
  <div class="cv-row">
    <img class="cv-logo cv-logo-wide" src="images/simplexity-logo.svg" alt="Simplexity Robotics logo" width="80" height="21" decoding="async" loading="lazy">
    <div class="cv-main">
      <div class="cv-top">
        <h3><a href="https://www.simplexityrobotics.com/" target="_blank" rel="noopener">Simplexity Robotics</a> <span class="cn-name">(至简动力)</span></h3>
        <span class="cv-period">2025.12 &ndash; 2026.07</span>
      </div>
      <div class="cv-role">Research Intern</div>
      <div class="cv-desc">Embodied intelligence and generalizable robot foundation models.</div>
    </div>
  </div>
  <div class="cv-row">
    <img class="cv-logo" src="images/baai-logo.png" alt="BAAI logo" width="80" height="80" decoding="async" loading="lazy">
    <div class="cv-main">
      <div class="cv-top">
        <h3><a href="https://www.baai.ac.cn/zh-cn/research" target="_blank" rel="noopener">Beijing Academy of Artificial Intelligence (BAAI)</a></h3>
        <span class="cv-period">2024.08 &ndash; 2025.10</span>
      </div>
      <div class="cv-role">Research Intern</div>
      <div class="cv-desc">Embodied-brain benchmarks for multimodal large language models and robot intelligence.</div>
    </div>
  </div>
  <div class="cv-row">
    <img class="cv-logo" src="images/bytedance-logo.ico" alt="ByteDance logo" width="300" height="300" decoding="async" loading="lazy">
    <div class="cv-main">
      <div class="cv-top">
        <h3><a href="https://www.bytedance.com/zh/" target="_blank" rel="noopener">ByteDance</a></h3>
        <span class="cv-period">2024.03 &ndash; 2024.08</span>
      </div>
      <div class="cv-role">Research Intern</div>
      <div class="cv-desc">Trust &amp; Safety Applied Algorithm Team for Ads and E-commerce.</div>
    </div>
  </div>
</div>

<span class='anchor' id='publications'></span>
# Publications

<section class="research-trajectory floating-card" aria-labelledby="research-trajectory-title">
  <div class="trajectory-heading">
    <div>
      <h2 id="research-trajectory-title">Research Trajectory</h2>
      <p>Selected works since 2024 &middot; hollow = arXiv v1, solid = accepted.</p>
    </div>
    <div class="trajectory-legend" aria-label="Timeline legend">
      <span><i class="dot dot-arxiv"></i> arXiv v1</span>
      <span><i class="dot dot-accepted"></i> Accepted</span>
      <span><i class="dot dot-highlight"></i> Oral / highlight</span>
    </div>
  </div>
  <div class="trajectory-axis" aria-hidden="true">
    <span style="left: 0%">2024</span>
    <i class="axis-tick" style="left: 5.6%"></i>
    <i class="axis-tick" style="left: 13.9%"></i>
    <i class="axis-tick" style="left: 22.2%"></i>
    <span style="left: 33.3%">2025</span>
    <i class="axis-tick" style="left: 38.9%"></i>
    <i class="axis-tick" style="left: 47.2%"></i>
    <i class="axis-tick" style="left: 55.6%"></i>
    <span style="left: 66.7%">2026</span>
    <i class="axis-tick" style="left: 72.2%"></i>
    <i class="axis-tick" style="left: 80.6%"></i>
    <i class="axis-tick" style="left: 88.9%"></i>
    <span style="left: 100%">2027</span>
  </div>
  <div class="trajectory-lanes">
    <div class="trajectory-lane">
      <div class="lane-label"><i class="fas fa-microchip"></i><span>Model</span></div>
      <div class="lane-track">
        <a class="trajectory-link trajectory-span" href="#pub-moase" style="--start:11.1%; --end:61.1%; --mid:36.1%; --y:34%;" title="MoASE: arXiv v1 2024.05 → AAAI Oral acceptance 2025.11">
          <span class="timeline-label label-above" style="left: var(--mid);">MoASE <span class="timeline-venue">(AAAI'26 Oral)</span></span>
          <span class="span-line"></span>
          <span class="timeline-dot arxiv-dot" style="left: var(--start);"></span>
          <span class="timeline-dot accepted-dot highlight-dot" style="left: var(--end);"></span>
        </a>
        <a class="trajectory-link trajectory-span" href="#pub-deepvision-vla" style="--start:72.2%; --end:83.3%; --mid:77.8%; --y:72%;" title="DeepVision-VLA: arXiv v1 2026.03 → ACM MM 2026 acceptance 2026.07">
          <span class="timeline-label label-below" style="left: var(--mid);">DeepVision-VLA <span class="timeline-venue">(ACM MM'26)</span></span>
          <span class="span-line"></span>
          <span class="timeline-dot arxiv-dot" style="left: var(--start);"></span>
          <span class="timeline-dot accepted-dot" style="left: var(--end);"></span>
        </a>
      </div>
    </div>
    <div class="trajectory-lane">
      <div class="lane-label"><i class="fas fa-clipboard-check"></i><span>Evaluation</span></div>
      <div class="lane-track">
        <a class="trajectory-link trajectory-span" href="#pub-robomind" style="--start:30.6%; --end:41.7%; --mid:36.1%; --y:34%;" title="RoboMIND: arXiv v1 2024.12 → RSS 2025 acceptance 2025.04">
          <span class="timeline-label label-above" style="left: var(--mid);">RoboMIND <span class="timeline-venue">(RSS'25)</span></span>
          <span class="span-line"></span>
          <span class="timeline-dot arxiv-dot" style="left: var(--start);"></span>
          <span class="timeline-dot accepted-dot" style="left: var(--end);"></span>
        </a>
        <a class="trajectory-link trajectory-span" href="#pub-robobench" style="--start:58.3%; --end:83.3%; --mid:70.8%; --y:72%;" title="RoboBench: arXiv v1 2025.10 → ECCV 2026.07">
          <span class="timeline-label label-below" style="left: var(--mid);">RoboBench <span class="timeline-venue">(ECCV'26)</span></span>
          <span class="span-line"></span>
          <span class="timeline-dot arxiv-dot" style="left: var(--start);"></span>
          <span class="timeline-dot accepted-dot" style="left: var(--end);"></span>
        </a>
      </div>
    </div>
    <div class="trajectory-lane trajectory-lane-compact">
      <div class="lane-label"><i class="fas fa-arrows-spin"></i><span>Model-Data Co-evolution</span></div>
      <div class="lane-track">
        <a class="trajectory-link trajectory-span" href="#pub-ssd-llm" style="--start:11.1%; --end:16.7%; --mid:13.9%; --y:50%;" title="SSD-LLM: arXiv v1 2024.05 → ECCV 2024 acceptance 2024.07">
          <span class="timeline-label label-above" style="left: var(--mid);">SSD-LLM <span class="timeline-venue">(ECCV'24)</span></span>
          <span class="span-line"></span>
          <span class="timeline-dot arxiv-dot" style="left: var(--start);"></span>
          <span class="timeline-dot accepted-dot" style="left: var(--end);"></span>
        </a>
      </div>
    </div>
  </div>
</section>

<p class="pub-legend"><sup>*</sup> Equal contribution &middot; <sup>&dagger;</sup> Project lead &middot; <sup>&#9993;</sup> Corresponding &middot; Click figures to zoom or switch <strong>Teaser / Method</strong>.</p>
<div id="publications-wrapper">
  <div id="filter-container" class="filter-bar">
    <div class="filter-group">
      <label for="filter-venue">Venue Tier</label>
      <select id="filter-venue" data-dim="venue">
        <option value="">All</option>
        <option value="CCF-A">CCF-A</option>
        <option value="CCF-B">CCF-B</option>
      </select>
    </div>
    <div class="filter-group">
      <label for="filter-domain">Domain</label>
      <select id="filter-domain" data-dim="domain">
        <option value="">All</option>
        <option value="Embodied AI">Embodied AI</option>
        <option value="Computer Vision">Computer Vision</option>
        <option value="Medical Imaging">Medical Imaging</option>
        <option value="Data-centric AI">Data-centric AI</option>
      </select>
    </div>
    <div class="filter-group">
      <label for="filter-focus">Focus</label>
      <select id="filter-focus" data-dim="focus">
        <option value="">All</option>
        <option value="VLA">VLA</option>
        <option value="Benchmark">Benchmark</option>
        <option value="Agentic">Agentic</option>
        <option value="World Model">World Model</option>
        <option value="MoE">MoE</option>
        <option value="Data Augmentation">Data Augmentation</option>
        <option value="MLLM">MLLM</option>
      </select>
    </div>
    <button id="filter-reset" class="filter-reset-btn">Reset</button>
  </div>

  <div class="pub-group" id="pub-group-first">
  <div id="pub-deepvision-vla" class='paper-box floating-card' data-order="20260315618" data-tags="First Author, Conference, CCF-A, Embodied AI, VLA">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/deepvision-vla-teaser.webp" aria-label="Open full-size DeepVision-VLA teaser">
        <img src="images/deepvision-vla-teaser.webp" alt="DeepVision-VLA teaser" width="1281" height="521" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/deepvision-vla-teaser.webp" data-fig-alt="DeepVision-VLA teaser" data-fig-w="1281" data-fig-h="521">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/deepvision-vla-method.webp" data-fig-alt="DeepVision-VLA method diagram" data-fig-w="1800" data-fig-h="926">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>Look Before Acting: Enhancing Vision Foundation Representations for Vision-Language-Action Models</h3>
      <div class="authors"><span class="author-highlight">Yulin Luo</span><sup>*</sup>, Hao Chen<sup>*&dagger;</sup>, Zhuangzhe Wu<sup>*</sup>, Bowen Sui<sup>*</sup>, Jiaming Liu<sup>*&dagger;</sup>, et al., Shanghang Zhang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="ACM International Conference on Multimedia (ACM MM), 2026 · arXiv 2026.03">ACM MM 2026</span>
        <span class="paper-role-pill">First author</span>
      </div>
      <p class="paper-tldr">Visual-token sensitivity decays with VLA depth; <b>DeepVision-VLA</b> injects multi-level vision features via VL-MoT and action-guided pruning, delivering <b>+9.0% / +7.5%</b> over prior SOTA on simulation and real robots.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2603.15618" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://deepvision-vla.github.io/" class="btn-accent"><i class="fas fa-globe"></i> Project</a>
        <a href="https://github.com/yulin-luo/deepvision-vla" class="btn-accent"><i class="fab fa-github"></i> Code</a>
        <a href="https://huggingface.co/collections/lyl010221-pku/deepvision-vla-6b030965d2acd95487d39617" class="btn-accent"><i class="fas fa-cube"></i> Models</a>
        <a href="https://mp.weixin.qq.com/s/q9brBo3pf750Lq6UXchK3g" class="btn-accent media-link" target="_blank" rel="noopener"><i class="fas fa-newspaper"></i> 量子位</a>
      </div>
    </div>
  </div>

  <div id="pub-robobench" class='paper-box floating-card' data-order="20251017801" data-tags="First Author, Conference, CCF-B, Embodied AI, Benchmark">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/robobench.webp" aria-label="Open full-size RoboBench teaser">
        <img src="images/robobench.webp" alt="RoboBench teaser" width="1800" height="1128" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/robobench.webp" data-fig-alt="RoboBench teaser" data-fig-w="1800" data-fig-h="1128">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/robobench-method.webp" data-fig-alt="RoboBench construction pipeline" data-fig-w="1800" data-fig-h="803">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>RoboBench: A Comprehensive Evaluation Benchmark for Multimodal Large Language Models as Embodied Brain</h3>
      <div class="authors"><span class="author-highlight">Yulin Luo</span><sup>*</sup>, Chun-Kai Fan<sup>*</sup>, Menghang Dong<sup>*</sup>, Jiayu Shi<sup>*</sup>, Xiangju Mi<sup>*</sup>, Mengdi Zhao<sup>*&dagger;</sup>, Bo-Wen Zhang<sup>*</sup>, Cheng Chi<sup>*&dagger;</sup>, et al., Shanghang Zhang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="European Conference on Computer Vision (ECCV), 2026 · arXiv 2025.10">ECCV 2026</span>
        <span class="paper-role-pill">First author</span>
      </div>
      <p class="paper-tldr">Evaluates MLLMs as embodied brains across <b>6,092 QA pairs</b> and 5 cognitive dimensions, showing cognitive scores predict downstream VLA performance; adopted by Physical Intelligence &pi;<sub>1</sub>, Tencent HY-Embodied, Li Auto, ZTE, and ACE Robotics.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2510.17801" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://robo-bench.github.io/" class="btn-accent"><i class="fas fa-globe"></i> Project</a>
        <a href="https://github.com/yulin-luo/RoboBench" class="btn-accent"><i class="fab fa-github"></i> Code</a>
        <a href="https://huggingface.co/datasets/LeoFan01/RoboBench" class="btn-accent"><i class="fas fa-database"></i> Dataset</a>
        <a href="https://mp.weixin.qq.com/s/SdGEqu_1mz14DhUumTZ3FQ" class="btn-accent media-link" target="_blank" rel="noopener"><i class="fas fa-newspaper"></i> 具身智能之心</a>
      </div>
    </div>
  </div>

  <div id="pub-moase" class='paper-box floating-card' data-order="20240516486" data-tags="Co-First Author, Conference, CCF-A, Oral, Computer Vision, MoE">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/moase-teaser.webp" aria-label="Open full-size MoASE teaser">
        <img src="images/moase-teaser.webp" alt="MoASE teaser" width="1800" height="540" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/moase-teaser.webp" data-fig-alt="MoASE teaser" data-fig-w="1800" data-fig-h="540">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/moase-method.webp" data-fig-alt="MoASE method diagram" data-fig-w="1322" data-fig-h="440">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>Decomposing the Neurons: Activation Sparsity via Mixture of Experts for Continual Test-Time Adaptation</h3>
      <div class="authors">Rongyu Zhang<sup>*</sup>, Aosong Cheng<sup>*</sup>, <span class="author-highlight">Yulin Luo</span><sup>*</sup>, Gaole Dai, Huanrui Yang, et al., Shanghang Zhang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill paper-venue-oral" title="AAAI Conference on Artificial Intelligence (AAAI), 2026 (Oral) · arXiv 2024.05">AAAI 2026 · Oral</span>
        <span class="paper-role-pill">Co-first author</span>
      </div>
      <p class="paper-tldr"><b>MoASE</b> decomposes domain-specific sparse neuron activations into MoE experts for continual test-time adaptation, reaching SOTA across 4 CTTA benchmarks without revisiting past data.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2405.16486" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://doi.org/10.1609/aaai.v40i42.40922" class="btn-accent"><i class="fas fa-award"></i> AAAI</a>
        <a href="https://github.com/RoyZry98/MoASE-Pytorch" class="btn-accent"><i class="fab fa-github"></i> Code</a>
      </div>
    </div>
  </div>

  <div id="pub-ssd-llm" class='paper-box floating-card' data-order="20240502363" data-tags="First Author, Conference, CCF-B, Data-centric AI, Data Augmentation">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/ssdllm.webp" aria-label="Open full-size SSD-LLM teaser">
        <img src="images/ssdllm.webp" alt="SSD-LLM teaser" width="1800" height="1039" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/ssdllm.webp" data-fig-alt="SSD-LLM teaser" data-fig-w="1800" data-fig-h="1039">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/ssdllm-method.webp" data-fig-alt="SSD-LLM method diagram" data-fig-w="1800" data-fig-h="688">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>LLM as Dataset Analyst: Subpopulation Structure Discovery with Large Language Model</h3>
      <div class="authors"><span class="author-highlight">Yulin Luo</span><sup>*</sup>, Ruichuan An<sup>*</sup>, Bocheng Zou, Yiming Tang, Jiaming Liu, Shanghang Zhang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="European Conference on Computer Vision (ECCV), 2024 · arXiv 2024.05">ECCV 2024</span>
        <span class="paper-role-pill">First author</span>
      </div>
      <p class="paper-tldr"><b>SSD-LLM</b> casts an LLM as an automated dataset analyst to discover four-layer subpopulation structures, unifying subpopulation organization, shift mitigation, and slice discovery.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2405.02363" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://llm-as-dataset-analyst.github.io/" class="btn-accent"><i class="fas fa-globe"></i> Project</a>
        <a href="https://github.com/yulin-luo/SSDLLM" class="btn-accent"><i class="fab fa-github"></i> Code</a>
        <a href="https://www.youtube.com/watch?v=pw-ZPzlXtQA" class="btn-accent" target="_blank" rel="noopener"><i class="fab fa-youtube"></i> Video</a>
      </div>
    </div>
  </div>

  </div>

  <details class="pub-group-details" id="pub-group-coauthor">
    <summary><i class="fas fa-layer-group"></i><span>Co-authored Papers</span><span class="pub-group-count">5</span></summary>
    <div class="pub-group-body">
  <div id="pub-seear1" class='paper-box floating-card' data-order="20250621669" data-tags="Other, Conference, CCF-A, Embodied AI, Agentic, World Model">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/seear1-teaser.webp" aria-label="Open full-size SEEA-R1 teaser">
        <img src="images/seear1-teaser.webp" alt="SEEA-R1 teaser" width="789" height="390" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/seear1-teaser.webp" data-fig-alt="SEEA-R1 teaser" data-fig-w="789" data-fig-h="390">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/seear1-method.webp" data-fig-alt="SEEA-R1 data and model evolution framework" data-fig-w="1800" data-fig-h="1010">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>SEEA-R1: Tree-Structured Reinforcement Fine-Tuning for Self-Evolving Embodied Agents</h3>
      <div class="authors">Wanxin Tian<sup>*</sup>, Shijie Zhang<sup>*</sup>, Kevin Zhang<sup>*</sup>, Xiaowei Chi, Chun-Kai Fan, Junyu Lu, <span class="author-highlight">Yulin Luo</span>, et al., Shanghang Zhang<sup>&#9993;</sup>, Jian Tang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="Advances in Neural Information Processing Systems (NeurIPS), 2025 · arXiv 2025.06">NeurIPS 2025</span>
      </div>
      <p class="paper-tldr">Tree-structured RL fine-tuning with a multimodal generative reward model for self-evolving embodied agents, surpassing GPT-4o on ALFWorld without ground-truth rewards.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2506.21669" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/7103cd82de95a7b30983fcf74ba499ac-Abstract-Conference.html" class="btn-accent"><i class="fas fa-award"></i> NeurIPS</a>
        <a href="https://seea-r1.github.io/" class="btn-accent"><i class="fas fa-globe"></i> Project</a>
        <a href="https://github.com/AurumTian/seea-r1" class="btn-accent"><i class="fab fa-github"></i> Code</a>
      </div>
    </div>
  </div>

  <div id="pub-robomind" class='paper-box floating-card' data-order="20241213877" data-tags="Other, Conference, CCF-B, Embodied AI, Benchmark">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/robomind.webp" aria-label="Open full-size RoboMIND teaser">
        <img src="images/robomind.webp" alt="RoboMIND teaser" width="500" height="366" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/robomind.webp" data-fig-alt="RoboMIND teaser" data-fig-w="500" data-fig-h="366">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/robomind-method.webp" data-fig-alt="RoboMIND annotation process" data-fig-w="1533" data-fig-h="385">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>RoboMIND: Benchmark on Multi-Embodiment Intelligence Normative Data for Robot Manipulation</h3>
      <div class="authors">Kun Wu<sup>*</sup>, Chengkai Hou<sup>*</sup>, Jiaming Liu<sup>*</sup>, Zhengping Che<sup>*&dagger;</sup>, Xiaozhu Ju<sup>*&dagger;</sup>, ..., <span class="author-highlight">Yulin Luo</span>, ..., Shanghang Zhang<sup>&#9993;</sup>, Jian Tang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="Robotics: Science and Systems (RSS), 2025 · arXiv 2024.12">RSS 2025</span>
      </div>
      <p class="paper-tldr">Large-scale multi-embodiment manipulation dataset with <b>107k trajectories</b> across 479 tasks and 4 robot embodiments on a unified platform.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2412.13877" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://roboticsconference.org/2025/program/papers/152/" class="btn-accent"><i class="fas fa-award"></i> RSS</a>
        <a href="https://x-humanoid-robomind.github.io/" class="btn-accent"><i class="fas fa-globe"></i> Project</a>
        <a href="https://github.com/x-humanoid-robomind" class="btn-accent"><i class="fab fa-github"></i> Code</a>
        <a href="https://huggingface.co/datasets/x-humanoid-robomind/RoboMIND" class="btn-accent"><i class="fas fa-database"></i> Dataset</a>
      </div>
    </div>
  </div>

  <div id="pub-draw-and-understand" class='paper-box floating-card' data-order="20240320271" data-tags="Other, Conference, CCF-A, Computer Vision, MLLM">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/drawandunderstand-teaser.webp" aria-label="Open full-size Draw-and-Understand teaser">
        <img src="images/drawandunderstand-teaser.webp" alt="Draw-and-Understand teaser" width="1800" height="560" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/drawandunderstand-teaser.webp" data-fig-alt="Draw-and-Understand teaser" data-fig-w="1800" data-fig-h="560">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/drawandunderstand-method.webp" data-fig-alt="Draw-and-Understand training strategy and model architecture" data-fig-w="1800" data-fig-h="959">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>Draw-and-Understand: Leveraging Visual Prompts to Enable MLLMs to Comprehend What You Want</h3>
      <div class="authors">Weifeng Lin<sup>*</sup>, Xinyu Wei<sup>*</sup>, Ruichuan An, Peng Gao, Bocheng Zou, <span class="author-highlight">Yulin Luo</span>, Siyuan Huang, Shanghang Zhang, Hongsheng Li<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="International Conference on Learning Representations (ICLR), 2025 · arXiv 2024.03">ICLR 2025</span>
      </div>
      <p class="paper-tldr">Enables MLLMs to follow point, box, and free-form visual prompts via 1.2M instruction triplets (MDVP-Instruct-Data) and MDVP-Bench.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2403.20271" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://iclr.cc/virtual/2025/poster/29098" class="btn-accent"><i class="fas fa-award"></i> ICLR</a>
        <a href="https://github.com/AFeng-x/Draw-and-Understand" class="btn-accent"><i class="fab fa-github"></i> Code</a>
        <a href="https://huggingface.co/datasets/Afeng-x/Draw-and-Understand/tree/main/stage_2_fine-tuning/MDVP-Data" class="btn-accent"><i class="fas fa-database"></i> Data</a>
        <a href="https://huggingface.co/Afeng-x/SPHINX-V-Model" class="btn-accent"><i class="fas fa-cube"></i> CKPT</a>
      </div>
    </div>
  </div>

  <div id="pub-mofme" class='paper-box floating-card' data-order="20231216610" data-tags="Other, Conference, CCF-A, Computer Vision, MoE">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/mofme.webp" aria-label="Open full-size MoFME teaser">
        <img src="images/mofme.webp" alt="MoFME teaser" width="1800" height="562" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/mofme.webp" data-fig-alt="MoFME teaser" data-fig-w="1800" data-fig-h="562">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/mofme-method.webp" data-fig-alt="MoFME method diagram" data-fig-w="1800" data-fig-h="740">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>Efficient Deweather Mixture-of-Experts with Uncertainty-Aware Feature-Wise Linear Modulation</h3>
      <div class="authors">Rongyu Zhang, <span class="author-highlight">Yulin Luo</span>, Jiaming Liu, Huanrui Yang, Zhen Dong, et al., Yuan Du<sup>&#9993;</sup>, Shanghang Zhang<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="AAAI Conference on Artificial Intelligence (AAAI), 2024 · arXiv 2023.12">AAAI 2024</span>
      </div>
      <p class="paper-tldr"><b>MoFME</b> implicitly instantiates weather experts via uncertainty-aware feature modulation, matching SOTA deweathering while cutting <b>72% parameters</b> and <b>39% inference time</b>.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2312.16610" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://doi.org/10.1609/aaai.v38i15.29622" class="btn-accent"><i class="fas fa-award"></i> AAAI</a>
        <a href="https://github.com/RoyZry98/MoFME-Pytorch" class="btn-accent"><i class="fab fa-github"></i> Code</a>
      </div>
    </div>
  </div>

  <div id="pub-randstainna" class='paper-box floating-card' data-order="20220612694" data-tags="Co-First Author, Conference, CCF-B, Medical Imaging, Data Augmentation">
    <div class="paper-box-image paper-box-figure-switcher">
      <a class="paper-image-link" href="images/randstainna.webp" aria-label="Open full-size RandStainNA teaser">
        <img src="images/randstainna.webp" alt="RandStainNA teaser" width="1800" height="1147" decoding="async" loading="lazy">
      </a>
      <div class="paper-fig-tabs" role="tablist" aria-label="Figure view">
        <button class="paper-fig-tab active" type="button" role="tab" aria-selected="true" data-fig-src="images/randstainna.webp" data-fig-alt="RandStainNA teaser" data-fig-w="1800" data-fig-h="1147">Teaser</button>
        <button class="paper-fig-tab" type="button" role="tab" aria-selected="false" data-fig-src="images/randstainna-method.webp" data-fig-alt="RandStainNA method diagram" data-fig-w="1800" data-fig-h="1066">Method</button>
      </div>
    </div>
    <div class="paper-box-text">
      <h3>RandStainNA: Learning Stain-Agnostic Features from Histology Slides by Bridging Stain Augmentation and Normalization</h3>
      <div class="authors">Yiqing Shen<sup>*</sup>, <span class="author-highlight">Yulin Luo</span><sup>*</sup>, Dinggang Shen, Jing Ke<sup>&#9993;</sup></div>
      <div class="paper-meta-row">
        <span class="paper-venue-pill" title="Medical Image Computing and Computer Assisted Intervention (MICCAI), 2022 · arXiv 2022.06">MICCAI 2022</span>
        <span class="paper-role-pill">Co-first author</span>
      </div>
      <p class="paper-tldr">Unifies stain normalization and augmentation via random color-space sampling for stain-agnostic histology generalization across backbones and clinical tasks.</p>
      <div class="links">
        <a href="https://arxiv.org/abs/2206.12694" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
        <a href="https://doi.org/10.1007/978-3-031-16434-7_21" class="btn-accent"><i class="fas fa-award"></i> MICCAI</a>
        <a href="https://github.com/yiqings/RandStainNA" class="btn-accent"><i class="fab fa-github"></i> Code</a>
      </div>
    </div>
  </div>

    </div>
  </details>
</div>

<span class='anchor' id='awards'></span>
# Awards
<div class="award-card award-card-group floating-card">
  <div class="award-group-header">
    <img class="award-group-logo" src="images/sjtu-logo-official.svg" alt="Shanghai Jiao Tong University logo" width="75" height="75" decoding="async" loading="lazy">
    <div class="award-group-name">Shanghai Jiao Tong University</div>
  </div>
  <ul class="award-group-list">
    <li><span class="award-item-name">Outstanding Graduate</span><span class="award-item-year">2023.06</span></li>
    <li><span class="award-item-name">Weichai Power Scholarship</span><span class="award-item-year">2022.10</span></li>
    <li><span class="award-item-name">Huawei Scholarship</span><span class="award-item-year">2021.12</span></li>
    <li><span class="award-item-name">B-Class Merit Scholarship</span><span class="award-item-year">2020 · 2021 · 2022</span></li>
  </ul>
</div>

<span class='anchor' id='services'></span>
# Services
<div class="service-card floating-card">
  <div class="service-line"><i class="fas fa-pen-to-square"></i><span class="service-role">Conference Reviewer</span></div>
  <div class="service-tags">
    <span class="service-tag">AAAI 2026</span>
    <span class="service-tag">ICLR 2026</span>
    <span class="service-tag">CVPR 2026</span>
    <span class="service-tag">ECCV 2026</span>
    <span class="service-tag">NeurIPS 2026 Datasets &amp; Benchmarks</span>
  </div>
</div>
<!-- TODO(可选): 期刊审稿 -->

<span class='anchor' id='interests'></span>
# Interests
<div class="interest-card floating-card">
  <div class="interest-header">
    <img class="interest-hero" src="images/interest/neuer.webp" alt="Manuel Neuer in the FC Bayern goalkeeper kit" width="550" height="418" decoding="async" loading="lazy">
    <div class="interest-intro">
      <div class="interest-title">Football · Goalkeeper</div>
      <div class="interest-text">
        Huge fan of <b>Manuel Neuer</b> (Germany &amp; FC Bayern München) — the sweeper-keeper who redefined the position.
        I guard the goal myself: starting goalkeeper for <b>SEIEE Team B</b> at Shanghai Jiao Tong University during my undergrad,
        and currently first-choice goalkeeper for the <b>Changping United</b> team — a joint squad of the Integrated Circuits,
        Computer Science, and Electronics schools at Peking University.
      </div>
    </div>
  </div>
  <div class="interest-photos">
    <figure class="interest-photo">
      <img src="images/interest/sjtu-seie-b.webp" alt="SEIEE Team B group photo, Shanghai Jiao Tong University" width="1920" height="1275" decoding="async" loading="lazy">
      <figcaption>SEIEE Team B, SJTU · 2019 Freshman Cup</figcaption>
    </figure>
    <figure class="interest-photo">
      <img src="images/interest/pku-changping.webp" alt="Changping United team photo (IC / CS / EE joint squad), Peking University" width="1493" height="1119" decoding="async" loading="lazy">
      <figcaption>Changping United (IC · CS · EE joint team), PKU · 2026</figcaption>
    </figure>
  </div>
</div>

<div class="interest-card floating-card">
  <div class="interest-header">
    <figure class="interest-hero-figure">
      <img class="interest-hero interest-hero-landscape" src="images/interest/badminton.webp" alt="Lab team with silver medals at the school badminton tournament" width="1800" height="1350" decoding="async" loading="lazy">
      <figcaption>Lab team at the school badminton tournament, PKU · silver medal</figcaption>
    </figure>
    <div class="interest-intro">
      <div class="interest-title">Badminton · Lab Team</div>
      <div class="interest-text">
        Regular badminton player with my lab mates — we entered the <b>school badminton tournament</b> together and <b>took silver</b>.
        Nothing resets the brain after a long research day like a few hard-fought rallies on court.
      </div>
    </div>
  </div>
</div>

<span class='anchor' id='travel'></span>
# Travel
<div class="interest-card floating-card">
  <div class="interest-intro">
    <div class="interest-title">Academic Conferences</div>
    <div class="interest-text">
      Conferences double as my way to see the world: <b>ICLR 2025</b> in Singapore, and <b>ECCV 2024</b> in Milan, Italy —
      with hopefully many more stamps in the passport to come.
    </div>
  </div>
  <div class="travel-group">
    <div class="travel-group-title"><i class="fas fa-location-dot"></i> ICLR 2025 · Singapore</div>
    <div class="interest-photos interest-photos-quad">
      <figure class="interest-photo">
        <img src="images/conference/iclr2025_1.webp" alt="NUS campus and city walk, Singapore" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
      <figure class="interest-photo">
        <img src="images/conference/iclr2025_2.webp" alt="Singapore coastline views" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
      <figure class="interest-photo">
        <img src="images/conference/iclr2025_3.webp" alt="Sentosa seaside and water park, Singapore" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
      <figure class="interest-photo">
        <img src="images/conference/iclr2025_4.webp" alt="Beach swings and seaside in Singapore" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
    </div>
  </div>
  <div class="travel-group">
    <div class="travel-group-title"><i class="fas fa-location-dot"></i> ECCV 2024 · Milan, Italy</div>
    <div class="interest-photos interest-photos-quad">
      <figure class="interest-photo">
        <img src="images/conference/eccv2024_1.webp" alt="Ponte Vecchio and the Arno river, Italy" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
      <figure class="interest-photo">
        <img src="images/conference/eccv2024_2.webp" alt="Varenna and Lake Como views, Italy" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
      <figure class="interest-photo">
        <img src="images/conference/eccv2024_3.webp" alt="Mandello del Lario railway station, Italy" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
      <figure class="interest-photo">
        <img src="images/conference/eccv2024_4.webp" alt="Lake Como ferry docks and lakeside, Italy" width="1080" height="1080" decoding="async" loading="lazy">
      </figure>
    </div>
  </div>
</div>

<span class='anchor' id='friends'></span>
# Academic Friends
<div class="friends-card floating-card">
  <p class="friends-text">
    My academic friends include
    {% for group in site.data.friends %}
      {% for member in group.members %}{% if forloop.last and group.members.size > 1 %}and {% endif %}{% if member.url %}<a class="friend-link" href="{{ member.url }}" target="_blank" rel="noopener">{{ member.name }}</a>{% else %}<span>{{ member.name }}</span>{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}
      from {{ group.affiliation }}{% unless forloop.last %}; {% else %}.{% endunless %}
    {% endfor %}
  </p>
  <p class="friends-note">Too many great collaborators and friends to list everyone &mdash; drop me a note if I missed you.</p>
</div>

<script>
document.addEventListener('DOMContentLoaded', function() {
  const wrapper = document.getElementById('publications-wrapper');
  if (!wrapper) return;

  const paperBoxes = Array.from(wrapper.querySelectorAll('.paper-box'));

  // Default order is reverse chronological within each group container.
  const groupContainers = Array.from(new Set(paperBoxes.map(box => box.parentElement)));
  groupContainers.forEach(container => {
    const boxes = Array.from(container.children).filter(el => el.classList && el.classList.contains('paper-box'));
    boxes.sort((a, b) => Number(b.dataset.order || 0) - Number(a.dataset.order || 0));
    boxes.forEach(box => container.appendChild(box));
  });

  // 锚点命中折叠区时自动展开
  function openCollapsedFor(target) {
    if (!target) return;
    const details = target.closest('details.pub-group-details');
    if (details) details.open = true;
  }
  document.querySelectorAll('a[href^="#pub-"]').forEach(link => {
    link.addEventListener('click', () => {
      openCollapsedFor(document.querySelector(link.getAttribute('href')));
    });
  });
  if (location.hash) openCollapsedFor(document.querySelector(location.hash));
  window.addEventListener('hashchange', () => openCollapsedFor(document.querySelector(location.hash)));

  const filterContainer = document.getElementById('filter-container');
  const selects = filterContainer ? filterContainer.querySelectorAll('select[data-dim]') : [];
  const resetBtn = document.getElementById('filter-reset');

  const dimensionMap = {
    venue: ['CCF-A', 'CCF-B'],
    domain: ['Embodied AI', 'Computer Vision', 'Medical Imaging', 'Data-centric AI'],
    focus: ['VLA', 'Benchmark', 'Agentic', 'World Model', 'MoE', 'Data Augmentation', 'MLLM']
  };

  function setupFigureSwitchers() {
    paperBoxes.forEach(box => {
      const link = box.querySelector('.paper-box-figure-switcher .paper-image-link');
      const img = link ? link.querySelector('img') : null;
      const tabs = box.querySelectorAll('.paper-fig-tab');
      if (!link || !img || !tabs.length) return;
      tabs.forEach(tab => {
        tab.addEventListener('click', () => {
          tabs.forEach(t => {
            const active = t === tab;
            t.classList.toggle('active', active);
            t.setAttribute('aria-selected', String(active));
          });
          const src = tab.dataset.figSrc;
          const alt = tab.dataset.figAlt || '';
          const w = tab.dataset.figW;
          const h = tab.dataset.figH;
          if (src) {
            link.href = src;
            link.setAttribute('aria-label', 'Open full-size ' + alt);
            img.src = src;
            img.alt = alt;
            if (w) img.width = Number(w);
            if (h) img.height = Number(h);
          }
        });
      });
    });
  }

  const optionLabels = {};
  selects.forEach(sel => {
    const dim = sel.dataset.dim;
    optionLabels[dim] = {};
    Array.from(sel.options).forEach(option => {
      if (option.value) optionLabels[dim][option.value] = option.textContent;
    });
  });

  function getDimensionTags(box, dim) {
    const tags = (box.getAttribute('data-tags') || '').split(',').map(t => t.trim());
    return tags.filter(t => dimensionMap[dim].includes(t));
  }

  function matchesCriteria(box, criteria) {
    for (const dim in criteria) {
      if (!getDimensionTags(box, dim).includes(criteria[dim])) return false;
    }
    return true;
  }

  function collectCriteria() {
    const criteria = {};
    selects.forEach(sel => { if (sel.value) criteria[sel.dataset.dim] = sel.value; });
    return criteria;
  }

  function resetFilters() {
    selects.forEach(sel => sel.value = '');
    filterPapers();
  }

  function applyPaperVisibility(criteria) {
    paperBoxes.forEach(box => {
      box.classList.toggle('hidden', !matchesCriteria(box, criteria));
    });
  }

  function filterPapers() {
    let criteria = collectCriteria();
    if (updateFilterOptions(criteria)) criteria = collectCriteria();
    applyPaperVisibility(criteria);
    updateFilterOptions(criteria);
  }

  function updateFilterOptions(criteria) {
    let changed = false;

    selects.forEach(sel => {
      const dim = sel.dataset.dim;
      const available = new Set();

      paperBoxes.forEach(box => {
        const peerCriteria = Object.fromEntries(
          Object.entries(criteria).filter(([key]) => key !== dim)
        );
        if (!matchesCriteria(box, peerCriteria)) return;
        getDimensionTags(box, dim).forEach(tag => available.add(tag));
      });

      if (sel.value && !available.has(sel.value)) {
        sel.value = '';
        changed = true;
      }

      const currentValue = sel.value;
      sel.replaceChildren(new Option('All', ''));
      dimensionMap[dim].forEach(value => {
        if (available.has(value)) sel.appendChild(new Option(optionLabels[dim][value] || value, value));
      });
      sel.value = currentValue;
    });

    return changed;
  }

  selects.forEach(sel => sel.addEventListener('change', filterPapers));

  if (resetBtn) {
    resetBtn.addEventListener('click', resetFilters);
  }

  document.querySelectorAll('.news-paper-link[href^="#pub-"]').forEach(link => {
    link.addEventListener('click', resetFilters);
  });

  setupFigureSwitchers();
  updateFilterOptions({});
});
</script>
