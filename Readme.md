# 👋 Hi, I'm JunGyu Lee

Ph.D. Student @ [Visual AI Lab](https://sites.google.com/site/hgjeoncv/home), Yonsei University
AI Researcher | Computer Vision | Human-Centered AI

[![Homepage](https://img.shields.io/badge/Homepage-255E63?logo=googlechrome&logoColor=white&style=flat-square)](https://jungyu0413.github.io/)
[![CV](https://img.shields.io/badge/CV-6E40C9?logo=googledocs&logoColor=white&style=flat-square)](https://jungyu0413.github.io/JunGyu_Lee_CV.pdf?v=20261201b)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=flat-square)](mailto:jungyu.lee@yonsei.ac.kr)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?logo=googlescholar&logoColor=white&style=flat-square)](https://scholar.google.com/citations?user=fAaH1PIAAAAJ&hl=ko)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=flat-square)](https://www.linkedin.com/in/jungyu-lee-0315sb/)

---

## 👨‍💻 About Me

I am a Ph.D. student in the Visual AI Lab at Yonsei University, advised by Prof. Hae-Gon Jeon. My research focuses on building human-centered AI systems that understand and predict complex human movements and behaviors. My ultimate goal is to develop AI technologies that genuinely help people and contribute to society through meaningful, human-focused research.

---

## 🔬 Research Interests

<table>
  <tr>
    <td align="center" width="25%" valign="top">
      <a href="https://jungyu0413.github.io/#interests"><img src="https://jungyu0413.github.io/interests/crowd-generation.jpg" alt="Crowd Generation" width="100%"></a><br>
      <b>Crowd Generation</b><br>
      <sub>Attribute-Aware Crowd Simulation, Pedestrian Behavior Modeling, Trajectory Datasets</sub>
    </td>
    <td align="center" width="25%" valign="top">
      <a href="https://jungyu0413.github.io/#interests"><img src="https://jungyu0413.github.io/interests/robot-navigation.jpg" alt="Social Robot Navigation" width="100%"></a><br>
      <b>Social Robot Navigation</b><br>
      <sub>Robot Navigation in Crowds, Human Trajectory Prediction, Human-Robot Interaction</sub>
    </td>
    <td align="center" width="25%" valign="top">
      <a href="https://jungyu0413.github.io/#interests"><img src="https://jungyu0413.github.io/interests/world-models.jpg" alt="World Models" width="100%"></a><br>
      <b>World Models</b><br>
      <sub>World-Model Planning, Controllable Simulation, Embodied AI</sub>
    </td>
    <td align="center" width="25%" valign="top">
      <a href="https://jungyu0413.github.io/#interests"><img src="https://jungyu0413.github.io/interests/visual-recognition.jpg" alt="Facial Expression Recognition" width="100%"></a><br>
      <b>Facial Expression Recognition</b><br>
      <sub>Label Ambiguity &amp; Noisy Labels, Video-based FER, Facial Behavior Analysis</sub>
    </td>
  </tr>
</table>

Earlier work also covered face recognition, medical image analysis, and real-time vision applications.

---

## 📢 News
- [2026.12] Our paper MoRE was accepted at ICLR 2027 🎉
- [2026.11] Our paper SGP-TTA was accepted at AAAI 2027 🎉
- [2026.11] Our preprint [ACG](https://arxiv.org/abs/2611.37014) on attribute-aware crowd generation, with our CAT dataset of attribute-annotated pedestrian trajectories, is now on arXiv, with code 🎉
- [2026.11] Our preprint [ε̃ (Epsilon Tilde)](https://arxiv.org/abs/2611.33816) on how initial noise biases diffusion-based action generation in vision-language-action models is now on arXiv, with code 🎉
- [2026.10] Our preprint [Ctrl-CWM](https://arxiv.org/abs/2610.09438) on controllable crowd generation through world-model planning is now on arXiv, with code 🎉
- [2026.10] Our preprint [MoRE](https://arxiv.org/abs/2610.07954) on language-based trajectory prediction is now on arXiv 🎉
- [2026.10] Our preprint [IORA](https://arxiv.org/abs/2610.30969) on support-aware grasp synthesis for immobilizing irregular objects with low-DoF robot hands is now on arXiv 🎉
- [2026.10] Our preprint [SGP-TTA](https://arxiv.org/abs/2610.11104) on test-time adaptation for thin curvilinear structure segmentation is now on arXiv, with code 🎉
- [2026.09] Our paper ComPose was accepted at NeurIPS 2026 🎉
- [2026.07] Our paper PSCT-Net was accepted at the MICCAI 2026 Workshop 🎉
- [2026.06] Our paper DTC-TRUS was accepted at MICCAI 2026 🎉
- [2026.03] Started my Ph.D. program at the Visual AI Lab, Yonsei University!
- [2025.03] Our paper V-NAW was accepted at the CVPR 2025 Workshop (ABAW Challenge) (Ranked 5th in EXPR Track) 🎉
- [2024.12] Our paper NLA was accepted at AAAI 2025 🎉

---

## 📝 Publications
### Under Review
- **[Attribute-Aware Crowd Generation](https://jungyu0413.github.io/ACG/)**  
  ACG is the first attribute-aware crowd generation pipeline. Trained on CAT, our dataset of attribute-annotated pedestrian trajectories with scene maps, it learns which pedestrians appear where in a scene and how age, mobility, accompanying children and phone use shape their motion; robot navigation policies trained on its crowds collide less.  
  [🌐 Project Page](https://jungyu0413.github.io/ACG/) | [📝 arXiv](https://arxiv.org/abs/2611.37014) | [💻 Code](https://github.com/jungyu0413/ACG)

- **[Controllable Crowd Generation through World-Model Planning](https://jungyu0413.github.io/Ctrl-CWM/)**  
  Ctrl-CWM is a controllable crowd world model that plans with imagined futures, so new user objectives can steer a simulated crowd at run time without retraining, including how pedestrians yield to or block a navigating robot.  
  [🌐 Project Page](https://jungyu0413.github.io/Ctrl-CWM/) | [📝 arXiv](https://arxiv.org/abs/2610.09438) | [💻 Code](https://github.com/jungyu0413/Ctrl-CWM)

- **[ε̃: Does Initial Noise Induce Directional Bias in Vision-Language-Action Models?](https://june65.github.io/Epsilon-Tilde/)**  
  Initial noise induces a directional bias in diffusion-based VLA action generation that follows the noise's temporal mean. Antithetic-noise consistency in training and temporal-mean removal at inference make π0.5 and GR00T N1.7 robust to it, raising the real-robot success rate of π0.5 from 40% to 68%.  
  [🌐 Project Page](https://june65.github.io/Epsilon-Tilde/) | [📝 arXiv](https://arxiv.org/abs/2611.33816) | [💻 Code](https://github.com/june65/Epsilon-Tilde)

- **[IORA: Irregular Object Immobilization under Restricted Actuation](https://sanghunhan92.github.io/conference/IORA/)**  
  Support-aware grasp synthesis that lets a low-DoF coupled robot hand immobilize irregular objects by using the tabletop as a load-bearing contact, demonstrated in real cooking tasks.  
  [🌐 Project Page](https://sanghunhan92.github.io/conference/IORA/) | [📝 arXiv](https://arxiv.org/abs/2610.30969)

### International Conferences
- **[Revisiting Numerical Forecasting Models for Language-Based Trajectory Prediction](https://jungyu0413.github.io/MoRE/)**  
  *ICLR, 2027*  
  MoRE builds on a pretrained language-based forecasting architecture and refines it using rewards from numerical experts.  
  [🌐 Project Page](https://jungyu0413.github.io/MoRE/) | [📝 arXiv](https://arxiv.org/abs/2610.07954) | [💻 Code](https://github.com/jungyu0413/MoRE)

- **[Skeleton-Guided Progressive Test-Time Adaptation for Thin Curvilinear Structures](https://boa-jang.github.io/SGP-TTA/)**  
  *AAAI, 2027*  
  Test-time adaptation for thin vessel and road segmentation under cross-modality shifts, adapting only batch-norm layers with progressive statistics blending and skeleton-guided consensus recall.  
  [🌐 Project Page](https://boa-jang.github.io/SGP-TTA/) | [📝 arXiv](https://arxiv.org/abs/2610.11104) | [💻 Code](https://github.com/Boa-Jang/SGPTTA)

- **[ComPose: When to Trust Hands for Object Pose Tracking](https://jsshin.com/ComPose/)**  
  *NeurIPS, 2026*  
  A 6DoF object pose tracking framework that treats the grasping hand as a complementary cue rather than an occluder, enabling robust tracking from RGB video under heavy hand occlusion.  
  [🌐 Project Page](https://jsshin.com/ComPose/) | [📝 arXiv](https://arxiv.org/abs/2605.23523)

- **[Distilling Temporal Coherence into 2D Networks for TRUS Prostate Video Segmentation](https://dydevelop.github.io/DTC-TRUS/)**  
  *MICCAI, 2026*  
  Distills temporal coherence into a standard 2D segmentation network during training, removing frame-to-frame flicker in ultrasound video at no extra inference cost.  
  [🌐 Project Page](https://dydevelop.github.io/DTC-TRUS/) | [📄 Paper](https://papers.miccai.org/miccai-2026/0295-Paper0460.html) | [📝 arXiv](https://arxiv.org/abs/2606.31198) | [💻 Code](https://github.com/DYDevelop/DTC-TRUS)

- **[PSCT-Net: Geometry-Aware Pediatric Skull CT Reconstruction via Differentiable Back-Projection and Attention-Guided Refinement](https://dydevelop.github.io/PSCT-Net/)**  
  *MICCAI Workshop, 2026*  
  Reconstructs 3D pediatric skull CT from sparse bi-planar X-rays with differentiable back-projection and attention-guided refinement, a low-dose alternative to CT.  
  [🌐 Project Page](https://dydevelop.github.io/PSCT-Net/) | [📄 Paper](https://papers.miccai.org/miccai-2026-sat/PedAItrics_004.html) | [📝 arXiv](https://arxiv.org/abs/2606.19867) | [💻 Code](https://github.com/DYDevelop/PSCT-Net)

- **[V-NAW: Video-based Noise-aware Adaptive Weighting for Facial Expression Recognition](https://arxiv.org/abs/2503.15970)**  
  *CVPR Workshop (ABAW Challenge), 2025*  
  An extension of NLA into the video domain. V-NAW leverages temporal dynamics and noise-aware sample emphasis for robust video-based FER.  
  [🌐 Project Page](https://jungyu0413.github.io/V-NAW/) | [📄 Paper](https://openaccess.thecvf.com/content/CVPR2025W/ABAW/html/Lee_V-NAW_Video-based_Noise-aware_Adaptive_Weighting_for_Facial_Expression_Recognition_CVPRW_2025_paper.html) | [📝 arXiv](https://arxiv.org/abs/2503.15970) | [💻 Official Code](https://github.com/jungyu0413/V-NAW)

- **[Navigating Label Ambiguity for Facial Expression Recognition in the Wild](https://ojs.aaai.org/index.php/AAAI/article/view/32476)**  
  *AAAI, 2025*  
  A novel method that addresses both label ambiguity and class imbalance in FER using adaptive weighting and consistency regularization.  
  [🌐 Project Page](https://jungyu0413.github.io/NLA/) | [📄 Paper](https://ojs.aaai.org/index.php/AAAI/article/view/32476) | [📝 arXiv](https://arxiv.org/abs/2502.09993) | [💻 Official Code](https://github.com/jungyu0413/NLA)

### Domestic Conferences
- **[Study on Facial Composite Feature Analysis for Determining Subject Anxiety Levels on Low-Power Computing Modules](https://www.dbpia.co.kr/pdf/pdfView.do?nodeId=NODE11890880)**  
  *IEIE Summer Annual Conference, 2024*  
  A study on estimating subject anxiety using eye blinking and facial expression recognition on embedded systems.  
  [🌐 Project Page](https://jungyu0413.github.io/Eye_Blink_Detection/) | [📄 Paper](https://www.dbpia.co.kr/pdf/pdfView.do?nodeId=NODE11890880) | [💻 Code](https://github.com/jungyu0413/Eye_Blink_Detection)

---

## 🚀 Projects & Open Source

### 👁️ Facial Expression & Affect Analysis
* [Expression Recognition App](https://github.com/jungyu0413/Expression_app): A PyQt-based application for multi-face detection and expression classification from images, videos, or real-time webcams. Visualizes softmax probability distributions.
* [Real-time Expression Recognition (Classification)](https://github.com/jungyu0413/Realtime_FER_Classification): Lightweight real-time facial expression recognition using softmax-based classification, including preprocessing and visualization pipelines.
* [Real-time Expression Recognition (Valence-Arousal)](https://github.com/jungyu0413/Realtime_FER_Estimation): An extension of expression recognition to continuous affect modeling via the valence–arousal space with visual affect mapping.

### 🎥 Real-time Vision Applications
* [Real-time Face Detector](https://github.com/jungyu0413/realtime_face_detector): A fast and lightweight face detector based on SSD and RetinaFace, optimized for single-person detection scenarios.
* [Real-time Eye Blink Detection](https://github.com/jungyu0413/Eye_Blink_Detection): Behavioral analysis tool tailored for human state monitoring. Optimized for lightweight deployment on embedded systems (useful for anxiety estimation).

<br>

<div align="center">
  <i>Feel free to check out my repositories, raise issues, or reach out for collaboration!</i>
</div>
