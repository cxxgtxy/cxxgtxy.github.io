---
permalink: /
title: "Xiangxiang Chu (初祥祥)"
seo_title: "Xiangxiang Chu (初祥祥) - DreamX, AMAP Spatial Intelligence"
og_title: "Xiangxiang Chu (初祥祥) - Head of DreamX"
excerpt: "Xiangxiang Chu (初祥祥) is Senior Director at Alibaba and Head of DreamX. His research spans spatial intelligence, efficient AI, generative models and reinforcement learning."
description: "Xiangxiang Chu (初祥祥) is Senior Director at Alibaba and Head of DreamX. His research spans spatial intelligence, efficient AI, generative models and reinforcement learning."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<p class="profile-subtitle">Senior Director & Head of DreamX, Alibaba</p>

<div class="profile-intro" markdown="1">
I lead [DreamX](/team/) at Alibaba, where we build foundation models, world models and agents for **spatial intelligence**. For nearly a decade, I’ve worked to **lower training and inference costs without sacrificing model quality**.

**Most of my research has reached production.** Our imaging models ran on over 100 million Xiaomi smartphones. At Meituan, I led [YOLOv6](https://github.com/meituan/YOLOv6) and oversaw its deployment alongside our [Twins](https://arxiv.org/abs/2104.13840) vision transformer. Today, DreamX Agent powers AMAP’s **Navigation Live**, and DreamX Creator enhances images and generates videos for **Saojiebang**, AMAP’s local business rankings.

My **first-author research** spans neural architecture search ([FairNAS](https://arxiv.org/abs/1907.01845)), on-device vision-language models ([MobileVLM](https://arxiv.org/abs/2312.16886)), image generation ([USP](https://arxiv.org/abs/2503.06132)) and reinforcement learning for reasoning ([GPG](https://arxiv.org/abs/2504.02546)).
</div>

<div class="profile-actions">
  <a class="profile-action" href="{{ site.data.research.scholar_url | escape_once }}">Google Scholar</a>
  <a class="profile-action" href="/publications/">Publications</a>
  <a class="profile-action profile-action--primary" href="#featured-projects">Featured Projects</a>
</div>

{% assign citation_floor = site.data.research.citations | remove: ',' | remove: '+' | plus: 0 %}
<div class="stats-grid profile-stats">
  <div class="stat-item">
    <span class="stat-number" title="{{ site.data.research.citations }}">{% if citation_floor >= 18000 %}{{ citation_floor | divided_by: 1000 }}K+{% else %}≈{{ citation_floor | divided_by: 1000.0 | round }}K{% endif %}</span>
    <span class="stat-label">Total Citations</span>
  </div>
  <div class="stat-item">
    <span class="stat-number" title="{{ site.data.research.first_author_citations }}">{{ site.data.research.first_author_citations | remove: ',' | remove: '+' | divided_by: 100 | divided_by: 10.0 }}K+</span>
    <span class="stat-label">First-Author Citations</span>
  </div>
  <div class="stat-item">
    <span class="stat-number">{{ site.data.research.venue_papers }}</span>
    <span class="stat-label">Top AI Conference &amp; Journal Papers</span>
  </div>
  <div class="stat-item">
    <span class="stat-number">300M+</span>
    <span class="stat-label">Daily AMAP Users</span>
  </div>
</div>

<p class="profile-proof">{{ site.data.research.as_of }} · <a href="/publications/">Publication counts</a></p>

<h2 id="recognition">Selected Recognition</h2>

<dl class="profile-recognition">
  <dt><a href="/cv/#professional-service">Area Chair</a></dt>
  <dd><a href="{{ site.data.research.iclr_ac_url }}">ICLR</a> · ICML&nbsp;2027 · <a href="{{ site.data.research.neurips_top_ac_url }}">NeurIPS (Top AC, 2026)</a></dd>
  <dt>World’s Top 2% Scientists</dt>
  <dd><a href="{{ site.data.research.annual_list_url }}">Stanford/Elsevier</a> · 2024–2026</dd>
  <dt>Paper Digest’s Most Influential Papers</dt>
  <dd>First author on all three: <a href="https://resources.paperdigest.org/2022/02/most-influential-iccv-papers-2022-02/">FairNAS</a>&nbsp;·&nbsp;<a href="https://www.paperdigest.org/2025/09/most-influential-nips-papers-2025-09-version/">Twins</a>&nbsp;·&nbsp;<a href="https://resources.paperdigest.org/2024/09/most-influential-iclr-papers-2024-09/">CPVT</a></dd>
  <dt>Top 100 AI Scholars</dt>
  <dd>AMiner · 2023 · <a href="{{ site.data.research.aminer_profile_url }}">Scholar profile</a></dd>
</dl>

---

Featured Projects
------

<div class="featured-projects">
  <section aria-labelledby="original-research">
    <h3 id="original-research">First-Author Research</h3>
    <article>
      <h4><a href="https://arxiv.org/abs/2504.02546">GPG</a></h4>
      <p>GPG trains reasoning models by rewarding correct answers. It’s supported by <a href="https://verl.readthedocs.io/en/latest/algo/gpg.html">verl</a>, an open-source reinforcement learning framework.</p>
      <p>Across five math benchmarks, GPG outscored DAPO on average at <strong>45% of the training cost</strong>.</p>
      <table class="training-comparison" aria-label="GPG paper, Table 9: average score on five math benchmarks and training cost relative to DAPO">
        <thead><tr><th scope="col">Model</th><th scope="col">Avg. score</th><th scope="col">Training cost</th></tr></thead>
        <tbody>
          <tr><th scope="row">GPG-Zero-7B</th><td>57.7%</td><td>0.45×</td></tr>
          <tr><th scope="row">DAPO-7B</th><td>56.0%</td><td>1.00×</td></tr>
        </tbody>
      </table>
      <footer><a href="https://arxiv.org/pdf/2504.02546#page=9">ICLR 2026, Table 9</a> · <a href="https://github.com/AMAP-ML/GPG">Code</a></footer>
    </article>
    <article>
      <h4><a href="https://arxiv.org/abs/2503.06132">USP</a></h4>
      <p>USP shares pretrained weights across image understanding and generation. DiT-XL/2 reached comparable image quality in <strong>16% of the GPU time</strong>, including pretraining.</p>
      <table class="training-comparison" aria-label="USP, Table 4: total training cost for DiT-XL/2 and Fréchet Inception Distance (lower is better)">
        <thead><tr><th scope="col">Training</th><th scope="col">H20 GPU-days</th><th scope="col">FID ↓</th></tr></thead>
        <tbody>
          <tr><th scope="row">With USP</th><td><span class="cost-bar" style="--days: 98">98</span></td><td>9.51</td></tr>
          <tr><th scope="row">From scratch</th><td><span class="cost-bar" style="--days: 622">622</span></td><td>9.60</td></tr>
        </tbody>
      </table>
      <footer><a href="https://arxiv.org/html/2503.06132v1#S3.T4">ICCV 2025, Table 4</a> · <a href="https://github.com/AMAP-ML/USP">Code</a></footer>
    </article>
    <article>
      <h4><a href="https://arxiv.org/abs/2104.13840">Twins</a> <a href="https://github.com/Meituan-AutoML/Twins"><img loading="lazy" src="https://img.shields.io/github/stars/Meituan-AutoML/Twins?style=social" alt="Twins on GitHub"></a></h4>
      <p>We deployed Twins at Meituan. It alternates local attention for fine details with global attention over a lower-resolution image.</p>
      <p>On ImageNet-1K, Twins-SVT-S reached <strong>81.7% top-1 accuracy</strong> versus 81.3% for Swin-T, with <strong>35% fewer FLOPs</strong>.</p>
      <footer><a href="https://arxiv.org/pdf/2104.13840#page=7">NeurIPS 2021, Table 1</a> · <a href="https://github.com/Meituan-AutoML/Twins">Code</a> · <a href="https://www.paperdigest.org/2025/09/most-influential-nips-papers-2025-09-version/">Paper Digest</a></footer>
    </article>
    <article>
      <h4><a href="https://arxiv.org/abs/2312.16886">MobileVLM</a> <a href="https://github.com/Meituan-AutoML/MobileVLM"><img loading="lazy" src="https://img.shields.io/github/stars/Meituan-AutoML/MobileVLM?style=social" alt="MobileVLM on GitHub"></a></h4>
      <p>In 2023, we built MobileVLM to answer questions about images directly on a phone. Our projector represents a 336×336 image with <strong>144 visual tokens</strong>, a quarter of the 576 used by LLaVA-1.5.</p>
      <p>With a 4-bit MobileLLaMA-1.4B language model, MobileVLM generated <strong>21.5&nbsp;tokens/s</strong> on a Snapdragon&nbsp;888 CPU.</p>
      <footer><a href="https://arxiv.org/html/2312.16886v2#S4.T6">On-device tests</a> · <a href="https://arxiv.org/abs/2402.03766">MobileVLM V2</a> · <a href="https://github.com/Meituan-AutoML/MobileVLM">Code</a></footer>
    </article>
  </section>
  <section aria-labelledby="systems-led">
    <h3 id="systems-led">Research &amp; Systems Under My Leadership</h3>
    <article id="longhorizon-harness">
      <h4><a href="https://arxiv.org/abs/2608.01964">LongHorizon-Harness</a> <a href="https://github.com/AMAP-ML/LongHorizon-Harness"><img loading="lazy" src="https://img.shields.io/github/stars/AMAP-ML/LongHorizon-Harness?style=social" alt="LongHorizon-Harness on GitHub"></a></h4>
      <p>Agents resume long tasks in a fresh context using only progress verified by an independent auditor.</p>
      <p>On Terminal-Bench 2.1, adding our harness to Qwen 3.7-Plus and Claude Code raised the success rate from <strong>69.7% to 77.2%</strong> with <strong>24% fewer tokens</strong>.</p>
      <footer><a href="https://arxiv.org/abs/2608.01964">Paper</a> · <a href="https://arxiv.org/html/2608.01964v2#S3.F5">Token usage</a> · <a href="https://github.com/AMAP-ML/LongHorizon-Harness">Code</a></footer>
    </article>
    <article id="dreamx-world">
      <h4><a href="https://amap-ml.github.io/DreamX_World/">DreamX-World</a></h4>
      <p>Our open 5B world model lets users steer the camera and trigger events in scenes lasting up to a minute. <a href="https://arxiv.org/html/2604.21686v2#S3.T3">WorldMark</a> evaluated its camera control and visual memory alongside nine other models.</p>
      <a class="world-preview" href="https://amap-ml.github.io/DreamX_World/" aria-label="Explore scenes from the DreamX-World demo">
        <img loading="lazy" decoding="async" src="https://amap-ml.github.io/DreamX_World/assets/demo_thumbs/real_video/01.jpg" alt="A realistic scene from DreamX-World">
        <img loading="lazy" decoding="async" src="https://amap-ml.github.io/DreamX_World/assets/demo_thumbs/dream_video/01.jpg" alt="An imagined scene from DreamX-World">
      </a>
      <footer><a href="https://amap-ml.github.io/DreamX_World/">Demo</a> · <a href="https://arxiv.org/abs/2606.16993">Report</a> · <a href="https://github.com/AMAP-ML/DreamX-World">Code</a></footer>
    </article>
    <article id="navigation-live">
      <h4>DreamX Agent · Navigation&nbsp;Live</h4>
      <p>When positioning is unreliable, Navigation Live uses the phone’s camera to recognize buildings and intersections, helping pedestrians pinpoint their location and see which way to walk.</p>
      <p>I led the nationwide rollout of AMAP’s multimodal navigation service, powered by DreamX Agent.</p>
      <footer><a href="https://www.prnewswire.com/news-releases/amap-street-stars-marks-the-first-anniversary-with-spatial-intelligence-upgrade-302874994.html">AMAP release</a> · <a href="https://m.ithome.com/html/1003383.htm" hreflang="zh-CN">IT Home (CN)</a> · <a href="/cv/#professional-experience">My role</a></footer>
    </article>
    <article id="yolov6">
      <h4><span><a href="https://arxiv.org/abs/2209.02976">YOLOv6</a> &amp; <a href="https://arxiv.org/abs/2212.01593">QARepVGG</a></span> <a href="https://github.com/meituan/YOLOv6"><img loading="lazy" src="https://img.shields.io/github/stars/meituan/YOLOv6?style=social" alt="YOLOv6 on GitHub"></a></h4>
      <p>I led YOLOv6, a real-time detector <a href="https://tech.meituan.com/2022/09/22/YOLOv6-Quantization-in-meituan.html" hreflang="zh-CN">widely deployed at Meituan</a> and supported by <a href="https://github.com/open-mmlab/mmyolo/blob/main/configs/yolov6/README.md">MMYOLO</a>. With quantization-aware training, YOLOv6-S reached <strong>43.3 COCO AP at 869&nbsp;FPS</strong> on an NVIDIA T4 (batch size 32).</p>
      <p>In my first-author paper on <a href="https://ojs.aaai.org/index.php/AAAI/article/view/29045">QARepVGG (AAAI&nbsp;2024)</a>, we cut the accuracy loss on YOLOv6-S after INT8 post-training quantization from <strong>7.4 to 1.3&nbsp;mAP points</strong>.</p>
      <footer><a href="https://arxiv.org/pdf/2209.02976#page=12">YOLOv6, Table 17</a> · <a href="https://arxiv.org/pdf/2212.01593#page=7">QARepVGG, Table 8</a></footer>
    </article>
  </section>
</div>

---

<h2 id="recent-updates">Selected Updates</h2>

<div class="updates-list">
  <div class="update-item">
    <time class="update-item__date" datetime="2026-12">Dec 2026</time>
    <span class="update-item__text">ICLR 2027 accepted <a href="https://github.com/AMAP-ML/.github/blob/703055a0f74fe3f6d6102d33057b88f334774e52/profile/README.md#recent-updates">10 papers from DreamX</a>, including <a href="https://arxiv.org/abs/2608.28281">LoopArena</a>, our benchmark for how well models guide coding agents over multiple rounds.</span>
  </div>
  <div class="update-item">
    <time class="update-item__date" datetime="2026-09">Sep 2026</time>
    <span class="update-item__text">We launched <a href="#navigation-live">Navigation Live</a> across China. Drivers can ask AMAP to add a stop along their route <a href="https://m.ithome.com/html/1003383.htm" hreflang="zh-CN">without leaving navigation</a>.</span>
  </div>
  <div class="update-item">
    <time class="update-item__date" datetime="2026-09">Sep 2026</time>
    <span class="update-item__text">We released the <a href="https://huggingface.co/GD-ML/DreamX-Creator">model weights</a> and <a href="https://github.com/AMAP-ML/DreamX-Creator">inference code</a> for <strong>DreamX-Creator 1.0</strong>, which generates synchronized audio and video from an image and a prompt.</span>
  </div>
  <div class="update-item">
    <time class="update-item__date" datetime="2026-04">Apr 2026</time>
    <span class="update-item__text">My first-author paper on <a href="https://proceedings.iclr.cc/paper_files/paper/2026/hash/61715c5379f9061abc9d8efe3f1723e4-Abstract-Conference.html">GPG</a> appeared at <strong>ICLR 2026</strong>. We showed how to train reasoning models without a critic or a reference model. <a href="https://iclr.cc/media/iclr-2026/Slides/10007935.pdf">Slides (PDF)</a></span>
  </div>
</div>

[More news](/news/){: .profile-inline-link}

---

Research Journey
------

<div class="journey-timeline">
  <div class="journey-item journey-item--current">
    <div class="journey-item__period">2024 – Present · Alibaba</div>
    <div class="journey-item__title">Spatial intelligence at DreamX</div>
    <div class="journey-item__desc">I lead a team that builds world models and agents alongside the algorithms behind AMAP’s route planning, ETA prediction and recommendations.</div>
  </div>
  <div class="journey-item">
    <div class="journey-item__period">2020 – 2024 · Meituan</div>
    <div class="journey-item__title">Vision models for real-world applications</div>
    <div class="journey-item__desc">I built the foundational vision team. We deployed Twins and YOLOv6 across Meituan and developed 3D perception systems for delivery vehicles and drones.</div>
  </div>
  <div class="journey-item">
    <div class="journey-item__period">2017 – 2020 · Xiaomi</div>
    <div class="journey-item__title">AutoML for smartphone cameras</div>
    <div class="journey-item__desc">I founded Xiaomi’s AutoML team. Our real-time super-resolution and portrait segmentation models ran on more than <strong>100 million smartphones</strong>.</div>
  </div>
  <div class="journey-item">
    <div class="journey-item__period">2013 – 2017 · KingStar</div>
    <div class="journey-item__title">Power grid control</div>
    <div class="journey-item__desc">I studied how reinforcement learning could help control power grids.</div>
  </div>
  <div class="journey-item">
    <div class="journey-item__period">2012 – 2013 · IBM Research China</div>
    <div class="journey-item__title">Large-scale data analytics</div>
    <div class="journey-item__desc">I developed machine learning methods for analyzing large datasets.</div>
  </div>
</div>

---

Team & Opportunities
------

[DreamX](/team/) brings together researchers and engineers working on spatial intelligence, world models and agents at Alibaba. Explore our [open-source projects](https://github.com/AMAP-ML) or [join us](/team/#join-us) as a researcher, engineer or intern.

---

Education
------

- **M.S. in Electrical Engineering**, Tsinghua University, 2012
- **B.S. in Electrical Engineering**, Southeast University, 2010
