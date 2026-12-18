---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hello! I am <span class="accent-text">Ziqi Zhou</span>, a Ph.D. student at the <a href="https://www.rit.edu/computing/" class="link-accent">Golisano College of Computing and Information Sciences</a>, <i class="fas fa-university"></i> **Rochester Institute of Technology**, advised by Prof. <a href="https://ztao.cc/" class="link-accent">Zhiqiang Tao</a>.

Prior to RIT, I spent one year at <i class="fas fa-university"></i> **University of California, Santa Cruz** as a research assistant. I received my M.S. in Computer Science from <i class="fas fa-university"></i> **Nanjing University** in 2023, advised by Prof. <a href="https://cs.nju.edu.cn/shiyh/" class="link-accent">Yinghuan Shi</a>, and my B.Eng. in Computer Science from <i class="fas fa-university"></i> **Nanjing Normal University** in 2020, fortunately working with Prof. <a href="https://mlt-nnu.github.io/" class="link-accent">Wanqi Yang</a>.

<div class="quote-accent">
My research focuses on <span class="primary-gradient-text">computer vision</span>, <span class="primary-gradient-text">multi-modal large language models</span>, and <span class="primary-gradient-text">generative AI</span>.
</div>
<!-- 
<div class="highlight-blocks">
  <div class="highlight-block floating-card">
    <h3><i class="fas fa-microscope"></i> Research Interests</h3>
    <ul>
      <li>Computer Vision</li>
      <li>Multi-Modal LLM</li>
      <li>LLM Agent</li>
    </ul>
  </div>

  <div class="highlight-block floating-card">
    <h3><i class="fas fa-graduation-cap"></i> Education</h3>
    <ul>
      <li>Ph.D. at <span class="accent-text">RIT</span> (2024–present)</li>
      <li>M.S. at <span class="primary-gradient-text">Nanjing University</span></li>
      <li>B.Eng. at <span class="primary-gradient-text">Nanjing Normal University</span></li>
    </ul>
  </div>

  <div class="highlight-block floating-card">
    <h3><i class="fas fa-globe-asia"></i> Miscellaneous</h3>
    <ul>
      <li>Photography</li>
      <li>Car enthusiast</li>
      <li>Formula 1</li>
    </ul>
  </div>
</div> -->

# <i class="fas fa-fire"></i> News
- *2026.12*: &nbsp;🎉 One paper on Multi-Objective Diffusion RL is accepted by **ICLR 2027**.
- *2026.06*: &nbsp;🎉 One paper on Visual AutoRegressive Modeling is accepted by **IROS 2026**.
- *2026.05*: I am recognized as an Outstanding Reviewer for **CVPR 2026**.
- *2025.08*: &nbsp;🎉 One paper on Token Refinement for Visual AutoRegressive Modeling is accepted by **EMNLP (Findings) 2025**.
- *2025.05*: &nbsp;I have joined **NEC Laboratories America** as a research intern.
- *2024.08*: &nbsp;I have started my Ph.D. at **Rochester Institute of Technology**, advised by Prof. <a href="https://ztao.cc/" class="link-accent">Zhiqiang Tao</a>.
- *2024.07*: &nbsp;🎉 One paper on Property-Level Image Segmentation is accepted by **ECCV 2024**.
- *2024.06*: &nbsp;I have joined **Bosch AI** as a research intern, working with Dr. <a href="https://scholar.google.com/citations?user=XJLtaG4AAAAJ&hl=en" class="link-accent">Chaithanya Kumar Mummadi</a> and Dr. <a href="https://scholar.google.com/citations?user=uX5Y9XUAAAAJ&hl=en" class="link-accent">Chen Qiu</a>.

<span class='anchor' id='-publications'></span>

# <i class="fas fa-file-alt"></i> Selected Publications

<!-- <small>"\*" denotes equal contribution.</small> -->

<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">ICLR 2027</div>
    <img src='images/pub_images/iclr_2027_stb.png' alt="STB" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Smooth Then Balance: Gradient Smoothing and Preference Anchoring for Multi-Objective Diffusion RL</a></h3>
    <div class="authors"><strong>Ziqi Zhou</strong>, Xin Li, Haibo Yang, Xumin Liu, Zhiqiang Tao</div>
    <div class="venue">In The Fifteenth International Conference on Learning Representations (ICLR 2027)</div>
    <div class="links">
      <!-- <a href="/cast/" class="btn-accent"><i class="fas fa-home"></i> Project</a> -->
      <!-- <a href="https://arxiv.org/pdf/2612.06785" class="btn-accent"><i class="fas fa-file-alt"></i>ArXiv</a> -->
      <a href="https://github.com/zzzqzhou/STB" class="btn-accent"><i class="fab fa-github"></i>Code</a>
      <a href="https://huggingface.co/Ericzhourit/STB-SD3.5-Medium" class="btn-accent">
        <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg"
            alt="Hugging Face"
            style="width: 18px; height: 18px; vertical-align: middle; margin-right: 5px;">Model
      </a>
    </div>
  </div>
</div>

<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">IROS 2026</div>
    <img src='images/pub_images/iros_2026_perception_var.png' alt="Perception-VAR" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Visual Autoregressive Modeling Through Online Multi-Scale Preference Optimization for Low-Level Image Perception</a></h3>
    <div class="authors"><strong>Ziqi Zhou</strong>, Jiamian Wang, Chen Qiu, Chaithanya Kumar Mummadi, Qi Yu, Zhiqiang Tao</div>
    <div class="venue">In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS 2026)</div>
    <div class="links">
      <!-- <a href="/cast/" class="btn-accent"><i class="fas fa-home"></i> Project</a> -->
      <a href="https://arxiv.org/pdf/2612.06785" class="btn-accent"><i class="fas fa-file-alt"></i> ArXiv</a>
      <!-- <a href="" class="btn-accent"><i class="fab fa-github"></i> Code</a> -->
    </div>
  </div>
</div>

<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">EMNLP 2025 Findings</div>
    <img src='images/pub_images/emnlp_2025_var_refine.png' alt="Visual Self-Refinement" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Visual Self-Refinement for Autoregressive Models</a></h3>
    <div class="authors">Jiamian Wang, <strong>Ziqi Zhou</strong>, Chaithanya Kumar Mummadi, Sohail Dianat, Majid Rabbani, Raghuveer Rao, Chen Qiu, Zhiqiang Tao</div>
    <div class="venue">In Findings of the 2025 Conference on Empirical Methods in Natural Language Processing (EMNLP 2025)</div>
    <div class="links">
      <!-- <a href="/cast/" class="btn-accent"><i class="fas fa-home"></i> Project</a> -->
      <a href="https://arxiv.org/pdf/2510.00993.pdf" class="btn-accent"><i class="fas fa-file-alt"></i> ArXiv</a>
      <!-- <a href="" class="btn-accent"><i class="fab fa-github"></i> Code</a> -->
    </div>
  </div>
</div>


<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">ECCV 2024</div>
    <img src='images/pub_images/eccv_2025_prolab.png' alt="ProLab" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">A Semantic Space is Worth 256 Language Descriptions: Make Stronger Segmentation Models with Descriptive Properties</a></h3>
    <div class="authors">Junfei Xiao, <strong>Ziqi Zhou</strong>, Wenxuan Li, Shiyi Lan, Jieru Mei, Zhiding Yu, Bingchen Zhao, Alan Yuille, Yuyin Zhou, Cihang Xie</div>
    <div class="venue">In European Conference on Computer Vision 2024</div>
    <div class="links">
      <!-- <a href="/cast/" class="btn-accent"><i class="fas fa-home"></i> Project</a> -->
      <a href="https://arxiv.org/pdf/2312.13764.pdf" class="btn-accent"><i class="fas fa-file-alt"></i> ArXiv</a>
      <a href="https://github.com/lambert-x/ProLab" class="btn-accent"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>



<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">ECCV 2022</div>
    <img src='images/pub_images/eccv_2022_ram_dsir.png' alt="RAM-DSIR" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Generalizable Medical Image Segmentation via Random Amplitude Mixup and Domain-Specific Image Restoration</a></h3>
    <div class="authors"><strong>Ziqi Zhou</strong>, Lei Qi, Yinghuan Shi</div>
    <div class="venue">In European Conference on Computer Vision 2022</div>
    <div class="links">
      <!-- <a href="/cast/" class="btn-accent"><i class="fas fa-home"></i> Project</a> -->
      <a href="https://arxiv.org/pdf/2208.03901.pdf" class="btn-accent"><i class="fas fa-file-alt"></i> ArXiv</a>
      <a href="https://github.com/zzzqzhou/RAM-DSIR" class="btn-accent"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>


<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">CVPR 2022</div>
    <img src='images/pub_images/cvpr_2022_dual_norm.png' alt="Dual-Normalization" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Generalizable Cross-modality Medical Image Segmentation via Style Augmentation and Dual Normalization</a></h3>
    <div class="authors"><strong>Ziqi Zhou</strong>, Lei Qi, Xin Yang, Dong Ni, Yinghuan Shi</div>
    <div class="venue">In IEEE/CVF Conference on Computer Vision and Pattern Recognition 2022</div>
    <div class="links">
      <a href="https://arxiv.org/pdf/2112.11177" class="btn-accent"><i class="fas fa-file-alt"></i> ArXiv</a>
      <a href="https://github.com/zzzqzhou/Dual-Normalization" class="btn-accent"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>


<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">TMI 2022</div>
    <img src='images/pub_images/tmi_2022_dsan.png' alt="DSAN" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Deep Symmetric Adaptation Network for Cross-Modality Medical Image Segmentation</a></h3>
    <div class="authors">Xiaoting Han, Lei Qi, Qian Yu, <strong>Ziqi Zhou</strong>, Yefeng Zheng, Yinghuan Shi, Yang Gao</div>
    <div class="venue">IEEE Transactions on Medical Imaging</div>
    <div class="links">
      <a href="https://arxiv.org/pdf/2101.06853.pdf" class="btn-accent"><i class="fas fa-file-alt"></i> ArXiv</a>
    </div>
  </div>
</div>


<div class='paper-box floating-card'>
  <div class='paper-box-image'>
    <div class="badge pulse-accent">MLMI 2019</div>
    <img src='images/pub_images/mlmi_2019_cma.png' alt="Cross-Modal Attention" width="100%">
  </div>
  <div class='paper-box-text'>
    <h3><a href="" style="color: inherit; text-decoration: none;">Cross-Modal Attention-Guided Convolutional Network for Multi-Modal Cardiac Segmentation</a></h3>
    <div class="authors"><strong>Ziqi Zhou*</strong>, Xinna Guo*, Wanqi Yang, Yinghuan Shi, Luping Zhou, Lei Wang, Ming Yang <small>(* equal contribution)</small></div>
    <div class="venue">In Machine Learning in Medical Imaging @ MICCAI 2019</div>
    <div class="links">
      <a href="https://link.springer.com/chapter/10.1007/978-3-030-32692-0_69" class="btn-accent"><i class="fas fa-file-alt"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='-education'></span>

# <i class="fas fa-graduation-cap"></i> Education
- *2024.08 - Present*: &nbsp;Ph.D., <a href="https://www.rit.edu/computing/" class="link-accent">Golisano College of Computing and Information Sciences</a>, **Rochester Institute of Technology**.
- *2020.09 - 2023.06*: &nbsp;M.S., <a href="https://cs.nju.edu.cn/" class="link-accent">Department of Computer Science and Technology</a>, **Nanjing University**.
- *2016.09 - 2020.06*: &nbsp;B.Eng., <a href="http://ceai.njnu.edu.cn/" class="link-accent">School of Computer and Electronic Information</a>, **Nanjing Normal University**.

<span class='anchor' id='-awards'></span>

# <i class="fas fa-award"></i> Honors and Awards
- **Outstanding Graduate Student**, Nanjing University, 2023.
- **Excellent Master Thesis (Nominee)**, CS Department, Nanjing University, 2023.
- **National Scholarship**, Ministry of Education of P.R. China, 2022.
- **4th Place**, The 8th CCF BDCI Remote Sensing Image Segmentation, 10,000 RMB Bonus, 2020. <a href="https://www.datafountain.cn/competitions/475" class="link-accent">[link]</a>
- **Outstanding Undergraduate Student Scholarship**, Nanjing Normal University, 2017–2020.

<span class='anchor' id='-services'></span>

# <i class="fas fa-handshake"></i> Services

**Conference Reviewer:** CVPR · ICCV · ECCV · NeurIPS · AAAI · ACM MM

**Journal Reviewer:** TPAMI · TCSVT · TMI · JBHI
