---
layout: archive
title: "Research & Industry Impact"
permalink: /media/
author_profile: true
description: "How Xiangxiang Chu’s work reached AMAP, Meituan and Xiaomi products, open-source frameworks and independent benchmarks."
---

<div class="impact-report">
  <nav aria-label="Impact sections">
    <a href="#industry-adoption">Industry</a>
    <a href="#open-source-ecosystem">Open source</a>
    <a href="#independent-evaluations">Evaluations</a>
    <a href="#selected-media-coverage">Coverage</a>
  </nav>

  <section id="public-dreamx-signals" aria-labelledby="industry-adoption">
    <h2 id="industry-adoption">Industry Adoption</h2>
    <dl>
      <dt id="navigation-live"><span>Alibaba · AMAP</span>Navigation Live</dt>
      <dd id="agent-systems">
        I led the nationwide rollout of <strong>Navigation Live</strong>, powered by DreamX Agent. When positioning is unreliable, pedestrians can point their phone at a street corner to identify nearby buildings and see which way to walk.
        <small><a href="https://www.prnewswire.com/news-releases/amap-street-stars-marks-the-first-anniversary-with-spatial-intelligence-upgrade-302874994.html">AMAP announcement</a> · <a href="https://m.ithome.com/html/1003383.htm" hreflang="zh-CN">Product coverage (CN)</a></small>
      </dd>
      <dt id="saojiebang"><span>Alibaba · AMAP</span>Saojiebang</dt>
      <dd>
        My team uses DreamX Creator to enhance photos and generate videos for <strong>Saojiebang</strong>, AMAP’s local business rankings. People can preview a place before deciding where to go.
        <small><a href="/team/#dreamx-system-map">DreamX systems</a> · <a href="https://github.com/AMAP-ML/DreamX-Creator">Creator research</a></small>
      </dd>
      <dt id="object-detection"><span>Meituan</span>YOLOv6 &amp; Twins</dt>
      <dd>
        I led YOLOv6 and oversaw the deployment of YOLOv6 and Twins at Meituan. One challenge was preserving accuracy after INT8 quantization. In <a href="https://arxiv.org/pdf/2212.01593#page=7">QARepVGG</a>, we reduced the loss on YOLOv6-S from <strong>7.4 to 1.3 mAP points</strong>.
        <small><a href="https://tech.meituan.com/2022/09/22/YOLOv6-Quantization-in-meituan.html" hreflang="zh-CN">Quantization at Meituan (CN)</a> · <a href="https://tech.meituan.com/2022/03/24/twins-revisiting-the-design-of-spatial-attention-in-vision-transformers.html" hreflang="zh-CN">Twins architecture (CN)</a></small>
      </dd>
      <dt id="automl--neural-architecture-search"><span>Xiaomi</span>Smartphone cameras</dt>
      <dd>
        I founded Xiaomi’s AutoML team. Our real-time super-resolution and portrait segmentation models ran on <strong>more than 100 million smartphones</strong>.
        <small><a href="https://arxiv.org/abs/1901.07261">FALSR paper</a> · <a href="https://github.com/xiaomi-automl/FALSR">Code</a> · <a href="https://arxiv.org/abs/1907.01845">FairNAS</a></small>
      </dd>
    </dl>
  </section>

  <section aria-labelledby="open-source-ecosystem">
    <h2 id="open-source-ecosystem">Open-Source Ecosystem</h2>
    <dl>
      <dt>GPG</dt>
      <dd>The <a href="https://verl.readthedocs.io/en/latest/algo/gpg.html">verl training framework</a> supports Group Policy Gradient for training reasoning models without a critic or a reference model.</dd>
      <dt>YOLOv6</dt>
      <dd>OpenMMLab’s <a href="https://github.com/open-mmlab/mmyolo/blob/main/configs/yolov6/README.md">MMYOLO</a> provides training configurations, checkpoints and COCO results for YOLOv6 detectors.</dd>
      <dt>Twins</dt>
      <dd>The <a href="https://github.com/huggingface/pytorch-image-models/blob/main/timm/models/twins.py">timm library</a> implements Twins. Developers can load our <a href="https://huggingface.co/timm/twins_svt_small.in1k">ImageNet-pretrained Twins-SVT-S</a> for classification or feature extraction.</dd>
    </dl>
  </section>

  <section aria-labelledby="independent-evaluations">
    <h2 id="independent-evaluations">Independent Evaluations</h2>
    <dl>
      <dt>DreamX-World</dt>
      <dd>
        <a href="https://arxiv.org/html/2604.21686v2#S3.T3">WorldMark</a> tested how quickly ten interactive world models responded to camera commands. In first-person scenes from the real world, DreamX-World scored <strong>96.1/100</strong> for translation response and <strong>97.0/100</strong> for rotation response.
      </dd>
      <dt>LongHorizon-Harness</dt>
      <dd>
        The <a href="https://arxiv.org/html/2610.17616#S4.T1">StateHarness study</a> compared coding agents using the same underlying model. Across five Long-Horizon Terminal-Bench tasks, mean reward was <strong>0.525</strong> for LongHorizon-Harness, 0.427 for Claude Code and 0.576 for StateHarness.
      </dd>
    </dl>
  </section>

  <section id="foundation-models--vision" aria-labelledby="selected-media-coverage">
    <h2 id="selected-media-coverage">Selected Media Coverage</h2>
    <dl>
      <dt>IT Home</dt>
      <dd><a href="https://m.ithome.com/html/1003383.htm" hreflang="zh-CN">How Navigation Live uses cameras and conversation to guide travelers</a> (CN)</dd>
      <dt>MarkTechPost</dt>
      <dd><a href="https://www.marktechpost.com/2024/01/03/meet-mobilevlm-a-competent-multimodal-vision-language-model-mmvlm-targeted-to-run-on-mobile-devices/">Running MobileVLM on mobile devices</a></dd>
      <dt>Roboflow</dt>
      <dd><a href="https://roboflow.com/blog/yolov6">A guide to YOLOv6 architecture and performance</a></dd>
      <dt>Synced</dt>
      <dd><a href="https://syncedreview.com/2019/02/21/nas-generated-model-achieves-sota-in-super-resolution/">How Xiaomi used neural architecture search for image super-resolution</a></dd>
    </dl>
    <details>
      <summary>More coverage in Chinese</summary>
      <ul lang="zh-CN">
        <li><a href="https://mp.weixin.qq.com/s/nMI6nyWWam110EoMGl821A">多模态 Agent</a></li>
        <li><a href="https://mp.weixin.qq.com/s/grFI_fapRtjVp7CbPkfTNA">VisionLLaMA：面向视觉任务的统一架构</a></li>
        <li>端侧视觉语言模型：<a href="https://mp.weixin.qq.com/s/-KnewDBeCN7a1XPk22u9Pw">MobileVLM</a> · <a href="https://mp.weixin.qq.com/s/WPLWmxkjlc6_2sn8ToHBqg">MobileVLM V2</a></li>
        <li><a href="https://www.jiqizhixin.com/articles/2022-06-26-2">美团开源 YOLOv6</a> · <a href="https://www.jiqizhixin.com/articles/2021-02-26">视觉 Transformer 的条件位置编码</a></li>
        <li><a href="https://mp.weixin.qq.com/s/lMLAd2sTZdRjbMa38HS3vg">专访小米 AutoML 团队</a> · <a href="https://www.jiqizhixin.com/articles/2019-07-05-6">FairNAS</a> · <a href="https://www.jiqizhixin.com/articles/2019-02-20-14">FALSR</a> · <a href="https://weibo.com/1771925961/I3RJIzzj0">小米 AI 实验室成果</a></li>
      </ul>
    </details>
  </section>
</div>
