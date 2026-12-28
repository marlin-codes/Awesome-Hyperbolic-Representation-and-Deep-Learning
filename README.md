
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![Stars](https://img.shields.io/github/stars/marlin-codes/Awesome-Hyperbolic-Representation-and-Deep-Learning?color=yellow)  ![Forks](https://img.shields.io/github/forks/marlin-codes/Awesome-Hyperbolic-Representation-and-Deep-Learning?color=blue&label=Fork)

## Introduction

Recently, hyperbolic spaces have emerged as a promising alternative for processing data with a tree-like structure or power-law distribution, owing to its exponential growth property and tree-likeness prior. Different from the Euclidean space, which expands polynomially, the hyperbolic space grows exponentially which makes it gain natural advantages in abstracting tree-like or scale-free data with hierarchical organizations. In this repository, we organize papers into core methods, domain applications, and cross-domain task settings to make the taxonomy easier to navigate. We will keep updating this repository with the latest research developments. We are aware that there will inevitably be some mistakes and oversights, so if you have any questions or suggestions, please feel free to contact us (menglin.yang[@]outlook.com).

**Survey paper:** [A Survey of Non-Euclidean Geometric Learning from Hyperbolic to Mixed-Curvature Spaces](https://hyperboliclearning.github.io/survey/)

## Table of Contents

[Latest Update](#latest-update) | [Papers by Conference](#papers-by-conference): [2027](#2027) · [2026](#2026) · [2025](#2025) · [2024](#2024) | [Citation](#citation)

<table>
<tr><td colspan="2"><a href="papers.md#1-surveys-books-tools-tutorials" style="color:#B22222">1. Surveys, Books, Tools, Tutorials</a></td></tr>
<tr>
    <td>&ensp;<a href="papers.md#11-surveys">1.1 Surveys</a></td>
    <td>&ensp;<a href="papers.md#12-books">1.2 Books</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#13-tools">1.3 Tools</a></td>
    <td>&ensp;<a href="papers.md#14-tutorials">1.4 Tutorials</a></td>
</tr>
<tr><td colspan="2"><a href="papers.md#2-core-methods-and-geometry" style="color:#B22222">2. Core Methods and Geometry</a></td></tr>
<tr>
    <td>&ensp;<a href="papers.md#21-hyperbolic-shallow-models-and-embeddings">2.1 Hyperbolic Shallow Models and Embeddings</a></td>
    <td>&ensp;<a href="papers.md#22-hyperbolic-neural-networks">2.2 Hyperbolic Neural Networks</a></td>
</tr> 
<tr>
    <td>&ensp;<a href="papers.md#23-hyperbolic-graph-neural-networks">2.3 Hyperbolic Graph Neural Networks</a></td>
    <td>&ensp;<a href="papers.md#24-attention-transformers-and-sequence-models">2.4 Attention, Transformers, and Sequence Models</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#25-theory-analysis-and-numerical-stability">2.5 Theory, Analysis, and Numerical Stability</a></td>
    <td>&ensp;<a href="papers.md#26-hierarchy-and-tree-modeling">2.6 Hierarchy and Tree Modeling</a></td>
</tr> 
<tr>
    <td>&ensp;<a href="papers.md#27-mixed-curvature-and-alternative-geometries">2.7 Mixed-Curvature and Alternative Geometries</a></td>
    <td>&ensp;<a href="papers.md#28-hyperbolic-generative-models">2.8 Hyperbolic Generative Models</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#29-hyperbolic-classifiers-and-decision-models">2.9 Hyperbolic Classifiers and Decision Models</a></td>
    <td>&ensp;<a href="papers.md#210-hyperbolic-operations-and-representation-utilities">2.10 Hyperbolic Operations and Representation Utilities</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#211-llms-and-foundation-models">2.11 LLMs and Foundation Models</a></td>
    <td></td>
</tr>
<tr><td colspan="2"><a href="papers.md#3-domain-applications" style="color:#B22222">3. Domain Applications</a></td></tr>
<tr>
    <td>&ensp;<a href="papers.md#31-language-and-text-applications">3.1 Language and Text Applications</a></td>
    <td>&ensp;<a href="papers.md#32-computer-vision-graphics-and-robotics">3.2 Computer Vision, Graphics, and Robotics</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#33-graphs-and-networked-data">3.3 Graphs and Networked Data</a></td>
    <td>&ensp;<a href="papers.md#34-recommender-systems">3.4 Recommender Systems</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#35-knowledge-graphs">3.5 Knowledge Graphs</a></td>
    <td>&ensp;<a href="papers.md#36-biology-and-molecular-learning">3.6 Biology and Molecular Learning</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#37-code-representation">3.7 Code Representation</a></td>
    <td>&ensp;<a href="papers.md#38-education-and-learning-analytics">3.8 Education and Learning Analytics</a></td>
</tr>
<tr><td colspan="2"><a href="papers.md#4-task-oriented-settings" style="color:#B22222">4. Task-Oriented Settings</a></td></tr>
<tr>
    <td>&ensp;<a href="papers.md#41-multi-label-and-hierarchical-classification">4.1 Multi-label and Hierarchical Classification</a></td>
    <td>&ensp;<a href="papers.md#42-metric-learning-retrieval-and-clustering">4.2 Metric Learning, Retrieval, and Clustering</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#43-data-driven-geometry-learning-and-adaptation">4.3 Data-Driven Geometry Learning and Adaptation</a></td>
    <td>&ensp;<a href="papers.md#44-few-shot-and-low-data-learning">4.4 Few-Shot and Low-Data Learning</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#45-open-vocabulary-zero-shot-and-category-discovery">4.5 Open-Vocabulary, Zero-Shot, and Category Discovery</a></td>
    <td>&ensp;<a href="papers.md#46-safety-robustness-and-privacy">4.6 Safety, Robustness, and Privacy</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#47-environmental-monitoring">4.7 Environmental Monitoring</a></td>
    <td>&ensp;<a href="papers.md#48-multi-criteria-learning">4.8 Multi-Criteria Learning</a></td>
</tr>
<tr>
    <td>&ensp;<a href="papers.md#49-reinforcement-learning">4.9 Reinforcement Learning</a></td>
    <td></td>
</tr>
</table>

**Hyperbolic Slack Group**
- Slack: https://join.slack.com/t/hyperboliclearning/shared_invite/zt-1qcqgtwfr-HpsRSzDhvkAEal6dOnKDvA
- Website: https://hyperboliclearning.github.io/collection

## [Latest Update](#table-of-contents)

- December 28, 2026: add [Lorentz Busemann Language Models](#iclr-2027) (ICLR 2027) 🔥
- December 27, 2026: add [ICFTIC 2026](#icftic-2026) and [EMBC 2026](#embc-2026) papers 🔥
- December 20, 2026: add [11 ICLR 2027 papers](#iclr-2027)
- December 13, 2026: add [Riemannian Large Language Modeling](#emnlp-findings-2026) (Findings of EMNLP 2026) and [LLM Orchestration with Geometry-Aware Memory](#icbdml-2026) (ICBDML 2026), correct paper metadata and links, add five missing topic entries, and organize conferences by year
- November 30, 2026: add LoG 2026 paper
- November 22, 2026: add BMVC 2026 paper and update NeurIPS 2026 metadata
- November 8, 2026: add NeurIPS 2026 papers
- November 1, 2026: add UAI 2026, ICML 2026 papers
- October 25, 2026: add EMNLP 2026 papers
- October 18, 2026: add ACM MM 2026 papers
- October 11, 2026: add NeurIPS 2026 papers
- October 1, 2026: Add [survey paper](https://hyperboliclearning.github.io/survey/) for this awesome repo
- September 27, 2026: add ECCV 2026, ACM MM 2026, MICCAI 2026, RecSys 2026 papers
- August 8, 2026: add SIGIR 2026, KDD 2026 papers
- July 28, 2026: add ACL Findings 2026 paper
- July 18, 2026: add ACL 2026, KDD 2026, MIDL 2026 papers
- June 2, 2026: add CVPR 2026, AAAI 2026, IJCAI-ECAI 2026 papers
- May 22, 2026: add AISTATS 2026, ICML 2026, WSDM 2026 papers
- May 2, 2026: update WACV 2026, COLING 2025, ACL Findings 2025, TheWebConf 2026, SIGIR 2026 papers
- April 17, 2026: add WACV 2026, ICLR 2026, ACL Findings 2025, COLING 2025 papers
- March 11, 2026: add EMNLP 2025, WSDM 2025, RecSys 2025, AISTATS 2025, LoG 2025 papers
- March 7, 2026: add ICLR 2026, CVPR 2026 papers
- December 17, 2025: add NeurIPS 2025, AAAI 2026 papers 
- August 17, 2025: add ICCV 2025 papers
- Jun 10, 2025 : add ICML 2025, ICML 2024 papers
- Jun  7, 2025 : update CVPR 2025, SIGIR 2025, ACL 2025 paper
- Feb 26, 2025 : update ICLR 2025 papers 
- Dec 29, 2024 : update NeurIPS 2024 papers 
- Dec 16, 2024 : add NeurIPS 2024 papers
- Sept 8, 2024 : add ICML 2024, KDD 2024, WWW 2024, SIGIR 2024, ICDE 2024, CVPR 2024 papers

## Papers by Conference

### 2027

#### ICLR 2027

1. [RAP: Radial-Angular Random Projection for Hyperbolic Representations](https://openreview.net/forum?id=ijKTLDpoKI), ICLR 2027 \
*Jiahong Liu, Wenhao Yu, Yifan Li, Yanyu Chen, Rex Ying, Menglin Yang, Irwin King*

1. [Lorentz Busemann Language Models for Efficient Hyperbolic Language Modeling](https://openreview.net/forum?id=mEClfxTXs7), ICLR 2027 \
*Zihao Liu, Menglin Yang*

1. [Generative Modeling of Hypergraphs using Latent Hyperbolic Geometry](https://openreview.net/forum?id=9ecDs4ITk2), ICLR 2027 \
*Qinyan Liu, Shihao Wu, Gongjun Xu, Ji Zhu*

1. [Hyperbolic Inverse Reinforcement Learning](https://openreview.net/forum?id=V7TOJEo6ZT), ICLR 2027 \
*Iulia Rusu, Anoop Praturu, Sergei Gepshtein, Tatyana Sharpee*

1. [Hyperbolic Manifold Constrained Tabular Neural Network](https://openreview.net/forum?id=rOdAP1POZz), ICLR 2027 \
*Tian Li, Huizhi Liang, Lucy Robinson, Varun Ojha*

1. [Hyperbolic Time Series Forecasting with Learnable Decomposition and Manifold Dynamics](https://openreview.net/forum?id=4SNnvv6LxP), ICLR 2027 \
*Sarang Rajendra Patil, Vishal Fenn, Mengjia Xu*

1. [HyperGuide: Hyperbolic Guidance for Efficient Multi-Step Reasoning in Large Language Models](https://openreview.net/forum?id=49G8coxaba), ICLR 2027 \
*Yuyu Liu, Haotian Xu, Yanan He, Sarang Rajendra Patil, Mengjia Xu, Tengfei Ma*

1. [LocaLeJEPA: Maximum Entropy Representations under Geometric Priors](https://openreview.net/forum?id=X4kZhguynv), ICLR 2027 \
*Kartik Tandon, Alessio Borgi, Pavel Snopov, Inés García-Redondo, Davide D'Ascenzo, Sebastiano Cultrera di Montesano, Fabrizio Silvestri, Pietro Liò, Francesca Dominici, Randall Balestriero, Claudio Battiloro*

1. [New Hyperbolic Entailment Cones Beyond the Capacity–Feasibility Trade-off](https://openreview.net/forum?id=ebqRLiKG4l), ICLR 2027 \
*Makoto Misaizu, Koshi Watanabe, Keisuke Maeda, Takahiro Ogawa, Miki Haseyama*

1. [Pseudo-Hyperbolic Neural Networks](https://openreview.net/forum?id=GPLFJxsOgP), ICLR 2027 \
*Rui Wang, Mingzhe Yang, Zihao Bi, Xiaojun Wu, Josef Kittler, Nicu Sebe, Ziheng Chen*

1. [𝕊𝕃(n) Representation Learning: An Intrinsic Mixed-Curvature Space with Higher Curvature Capacities and Deeper Order-Aware Composition](https://openreview.net/forum?id=BiZ19ar6es), ICLR 2027 \
*Xingrun Li, Yusuke Mukuta, Xin Yang, Yinyu Ye, Tatsuya Harada*

1. [TheraWorld: A Medical World Model in Hyperbolic Space for Treatment-Driven Disease Trajectory Simulation](https://openreview.net/forum?id=zleftuH21d), ICLR 2027 \
*Junkai Li, Tianyi Zhu, Alexandre Gauthe, Yunghwei Lai, Xinyan Du, Yuchen Qiao, Weizhi Ma, Yang Liu*

### 2026

#### NeurIPS 2026

1. [GeoPMR: Preserving Relational and Hierarchical Geometry in Multimodal Molecular Representation Learning](https://neurips.cc/virtual/2026/poster/152380), NeurIPS 2026 \
*Lusheng Li, Menglin Yang*

1. [Hyperbolic Language Models: From Zipf to Compute-Optimal Scaling](https://neurips.cc/virtual/2026/poster/148771), NeurIPS 2026 \
*Jinrui Lin, Menglin Yang, Rex Ying*

1. [Concorde: Geometry-Aware Link Prediction via Decoupled Energy Minimization](https://neurips.cc/virtual/2026/poster/150148), NeurIPS 2026 \
*Ege Demirci, Ambuj K Singh*

1. [Curvature-Dependent Lower Bounds for Riemannian Online Convex Optimization](https://neurips.cc/virtual/2026/poster/153902), NeurIPS 2026 \
*Hibiki Fukushima, Shinji Ito*

1. [DisRFM: Polar Riemannian Flow Matching for Structure-Preserving Graph Domain Adaptation](https://neurips.cc/virtual/2026/poster/149863), NeurIPS 2026 \
*Yingxu Wang, Xinwang Liu, Siyang Gao, Mengzhu Wang, Nan Yin*

1. [ECHO: Continuous Hierarchical Memory for Vision-Language-Action Models](https://neurips.cc/virtual/2026/poster/149577), NeurIPS 2026 \
*Yanbin Hu, Jin Cui, Jiayi Lu, Ruixuan Yang, Jun Ye, Boran Zhao, Xingyu Chen, Xuguang Lan, Pengju Ren*

1. [Hierarchical Graph Alignment for Cross-Modal 3D Scene Grounding](https://neurips.cc/virtual/2026/poster/154207), NeurIPS 2026 \
*Tianyi Shang, Zhenyu Li*

1. [Hierarchical Semantic Tree Anchoring for CLIP-Based Class-Incremental Learning](https://neurips.cc/virtual/2026/poster/149193), NeurIPS 2026 \
*Tao Hu, Lan Li, Zhenhao Wen, Da-Wei Zhou*

1. [Risk Horizons: Structured Hypothesis Spaces for Longitudinal Clinical Prediction](https://neurips.cc/virtual/2026/poster/154851), NeurIPS 2026 \
*Zhan Qu, Michael Färber*

1. [SAGE: Mitigating Long-Horizon Reasoning Biases via Topological Guidance](https://neurips.cc/virtual/2026/poster/151519), NeurIPS 2026 \
*Xinyue Zeng, Jiawei zhang, Yujun Yan, Dawei Zhou*

1. [Building Transformation Layers for Riemannian Neural Networks](https://neurips.cc/virtual/2026/poster/151412), NeurIPS 2026 \
*Ziheng Chen*

1. [Busemannformer: Horospherical Self-Attention for Hyperbolic Graph Transformers](https://neurips.cc/virtual/2026/poster/151890), NeurIPS 2026 \
*Youheng Yao, Ziyao Zeng, Wenbo Liao, Tianqi Wang*

1. [Elastic Representations via Hyperbolic Geometry](https://neurips.cc/virtual/2026/poster/152639), NeurIPS 2026 \
*Arjun Ramesh Kaushik, Rudrasis Chakraborty, Nalini Ratha, Venu Govindaraju*

1. [H2G: Hierarchy-Aware Hyperbolic Grouping for 3D Scenes](https://neurips.cc/virtual/2026/poster/155050), NeurIPS 2026 \
*ByungHa Ko, Youngmin Lee, Dong Hwan Kim*

1. [Hierarchical Cross-Class Part Alignment for Prototypical Part Networks via Hyperbolic Entailment](https://neurips.cc/virtual/2026/poster/153644), NeurIPS 2026 \
*Keisuke Sano, Takayoshi Yamashita, Hironobu Fujiyoshi*

1. [Hyperbolic Concept Bottleneck Models](https://neurips.cc/virtual/2026/poster/151003), NeurIPS 2026 \
*Daniel Uyterlinde, Swasti S Mishra, Pascal Mettes*

1. [Hyperbolic Concept Embedding Models for Interpretable Medical Image Diagnosis](https://neurips.cc/virtual/2026/poster/150377), NeurIPS 2026 \
*Qihao Xu, Yadong Liu, Chengliang Liu, Yong Xu, Xiaoling Luo*

1. [Hyperbolic Displacement-Constrained Adaptation for CLIP-Based Class-Incremental Learning](https://neurips.cc/virtual/2026/poster/154612), NeurIPS 2026 \
*Quan Cheng, Zhenhao Wen, Lan Li, Da-Wei Zhou, Lijun Zhang*

1. [Hyperbolic Graph Neural Networks Under the Microscope: The Role of Geometry–Task Alignment](https://neurips.cc/virtual/2026/poster/150947), NeurIPS 2026 \
*Dionisia Naddeo, Jonas Linkerhägner, Nicola Toschi, Geri Skenderi, Veronica Lachi*

1. [HyperTree: Scalable Unsupervised Hierarchy Discovery in Hyperbolic Space](https://neurips.cc/virtual/2026/poster/150924), NeurIPS 2026 \
*Thomas Lang, Kevin Sidak, Anna Beer, Sebastian Tschiatschek, Yllka Velaj, Claudia Plant*

1. [Invariant Hyperbolic Unfolding: Radial Canonicalization for Label-Free Cross-Graph Link Prediction](https://neurips.cc/virtual/2026/poster/152389), NeurIPS 2026 \
*Taehee Lee*

1. [LAtte: Hyperbolic Lorentz Attention for Joint-Subject EEG Classification](https://neurips.cc/virtual/2026/poster/148511), NeurIPS 2026 \
*Ahmad Bdeir, Johannes Burchert, Tom Hanika, Lars Schmidt-Thieme, Niels Landwehr*

1. [Learning Pseudo-Riemannian Manifolds for Heterophilic Graphs via Graph Signature](https://neurips.cc/virtual/2026/poster/149305), NeurIPS 2026 \
*Yun Young Choi, Asung Kil, Sun Woo Park, Minho Lee, Seokhwan Kim*

1. [LLM-Enhanced Random Forests in Orthogonal Hyperbolic Subspaces for Tabular Learning](https://neurips.cc/virtual/2026/poster/154957), NeurIPS 2026 \
*Shengpeng Wang, Yisen Gao, Han Xiang, lingyun liu, Ziwei Zhang, Qingyun Sun, Xianxian LI, Xingcheng Fu*

1. [Mixed-Curvature Geometric Latent Diffusion Model for Graph Generation](https://neurips.cc/virtual/2026/poster/149462), NeurIPS 2026 \
*Minxue Qi, Xian Yang, Liang Bai*

1. [Orthogonal Origin Parking: Decoupling Lorentz Manifolds for Robust OOD Generalization](https://neurips.cc/virtual/2026/poster/150309), NeurIPS 2026 \
*Peter J Kampen, Anders N Christensen, Morten Rieger Hannemose, Anders Dahl, Josefine Vilsbøll Sundgaard*

1. [PVFormer: Proper Velocity Transformer for Stable and Scalable Hyperbolic Representation Learning](https://neurips.cc/virtual/2026/poster/155176), NeurIPS 2026 \
*Xianglong Shi, Nicu Sebe, Bernhard Schölkopf, Ziheng Chen*

1. [The Implicit Bias of Hyperbolic Representation Learning for Multiclass Data: A Busemann Risk Perspective](https://neurips.cc/virtual/2026/poster/148340), NeurIPS 2026 \
*Xingrun Li, Sho Kuno, Yusuke Mukuta, Xin Yang, Tatsuya Harada*

#### BMVC 2026

1. [Hyper$^2$: Unleashing Hyperbolic Geometry's Full Potential via Dual-Space Consistency](https://arxiv.org/abs/2608.22238), BMVC 2026 \
*Guantian Zheng, Haiyang Xu, Tianyu Gao*

#### ICFTIC 2026

1. [Topology-Guided Lorentz Tangent-Kernel Subspace Clustering](https://doi.org/10.1109/ICFTIC72439.2026.11830107), ICFTIC 2026 \
*Chengmao Wu, Yiguo Liu*

#### LoG 2026

1. [Hyperbolic Graph Embedders for Link Prediction and Topology Reconstruction](https://arxiv.org/abs/2608.07029), LoG 2026 \
*Robert Jankowski, Maksim Kitsak, Dorota Celińska-Kopczyńska*

#### ACM MM 2026

1. [TARAM: Text-Anchor Guided Riemann Angle Matching for Replay-based Continual Learning](https://doi.org/10.1145/3767308.3836243), ACM MM 2026 \
*Yuyang Chang, Yifan Jiao, Bing-Kun Bao*

1. [Dynamic Margin CLAP: Adaptive Positive-Pair Margins for Audio-Text Retrieval](https://doi.org/10.1145/3767308.3834970), ACM MM 2026 \
*Haoran Liang, Fengshan Liu, Selene Zhu, Yueling Yang, Xuanting Li*

1. [Geometric Guardrail: Manifold Geometric Constrainer for Noisy Multimodal Remote Sensing Image Feature Fusion](https://doi.org/10.1145/3767308.3835638), ACM MM 2026 \
*Fangzhou Han, Zhizhuo Jiang, Yunming Ye, Yu Liu, You He*

1. [Hyper-ReID: Granularity-Aware Hyperbolic Graph Learning for Multi-Modal Object Re-Identification](https://doi.org/10.1145/3767308.3836504), ACM MM 2026 \
*Shihao Li, Chenglong Li, Aihua Zheng, Jin Tang, Bin Luo*

1. [HRaLLM: Hyperbolic Rough Aware Large Language Model for Multimodal Action Reasoning](https://doi.org/10.1145/3767308.3836140), ACM MM 2026 \
*Haibo Li, Yaming Yang, Yaoxin Chen, Qicong Wang, Hongying Meng*

1. [Fed-HDDH: A Hyperbolic Directional Diffusion Hypernetwork for Federated Learning](https://doi.org/10.1145/3767308.3835623), ACM MM 2026 \
*Hui Wang, Renyu Yang, Hao Peng, Sun Jie, Yu Xiaolong, Jing Li, Tianyu Wo, Xudong Liu, Chao Tian, Jianwei Niu*

1. [ECHO: Euclidean-Hyperbolic Correlational Network for Cross-Scale Multi-View Learning](https://doi.org/10.1145/3767308.3836477), ACM MM 2026 \
*Wendi Zhao, Shide Du, Zhiyong Xu, Yilin Wu, Weihong Lin, Yiqing Shi, Shiping Wang*

1. [Exploring Imbalanced Building Damage Assessment via Hyperbolic Semantic-Consistent Contrastive Learning](https://doi.org/10.1145/3767308.3836299), ACM MM 2026 \
*Wenzhe Liu, Yuxiang Xie, Jiaxin Yan, Jianan Zhu, Xiaohui Xu, Zhongzhu Zhou, Mingrui Lao*

1. [HyPASE: Hyperbolic Geometry for Parameter-Efficient Speech Emotion Fine-Tuning Framework for Large Audio-Language Models](https://doi.org/10.1145/3767308.3836601), ACM MM 2026 \
*Tian Jin, Ruikang Zhang, Zefeng Zhao, Ding Luo, Jin Zeng*

1. [MixCurv: Geometry-Aware Multimodal Clustering with Mixed-Curvature Experts](https://doi.org/10.1145/3767308.3835948), ACM MM 2026 \
*Zhixiang Li, Zhiwen Luo, Xue Han, Yujian Lee, Nizar Bouguila, Weifeng Su, Wentao Fan*

1. [HyRAF: Reliability-Aware Multimodal Fusion in Hyperbolic Space for Robust Clinical Prediction](https://doi.org/10.1145/3767308.3835477), ACM MM 2026 \
*Tianao Chen, Aotian Chen, Yuan Xue*

1. [H$^2$AL: Hyperbolic Hierarchy-aware Aggregative Learning for Registration-based Few-shot Medical Image Segmentation](https://doi.org/10.1145/3767308.3834907), ACM MM 2026 \
*Jia Wang, Jiaming Cai, Zunying Hu, Zhanjie Wu, Jinyuan Liu, Hua Cheng, Yun Peng, Xin Fan*

1. [CurvSpec: Adaptive Multi-Curvature Learning for Partial Relevant Video Retrieval](https://doi.org/10.1145/3767308.3835167), ACM MM 2026 \
*Zhen Liu, Letian Li, Jinpeng Wang, Shuzhao Xie, Yuzhi Huang, Jingyan Jiang, Zhi Wang*

1. [HyperVOS: Video Object Segmentation via Hyperbolic Matching](https://doi.org/10.1145/3767308.3835633), ACM MM 2026 \
*Aoran Yang, Xinnan Shi, Minyu Li, Jiaqing Fan*

1. [HCNet: Hyperbolic Hierarchical Clause Network for Weakly Supervised Multi-task Visual Grounding](https://doi.org/10.1145/3767308.3836265), ACM MM 2026 \
*Yi Tian, Cheng Yang, Qingbao Huang*

#### EMNLP 2026

1. [Manifold Embedding: A Point-to-Hyperplane Approach](https://aclanthology.org/2026.emnlp-main.1532/), EMNLP 2026 \
*Xianglong Shi, Yunhan Jiang, Nicu Sebe, Ziheng Chen*

1. [HyDRA: Hyperbolic Damage-aware Recovery and Adaptation for Robust Multimodal Sentiment Analysis with Incomplete Data](https://aclanthology.org/2026.emnlp-main.2492/), EMNLP 2026 \
*Yun Luo, Zejiang He, Zhen Huang, Zhiliang Tian, Yanzhou Ma, Menglong Lu, Jingyuan Huang, Shanshan Liu, Faying Wu, Dongsheng Li*

#### EMNLP Findings 2026

1. [Riemannian Large Language Modeling](https://aclanthology.org/2026.findings-emnlp.2087/), Findings of EMNLP 2026 \
*Shu Xu, Jiahong Liu, Wenhao Zhuang, Jiabao Li, Yefan Wang, Ming Sun, Menglin Yang*

#### MICCAI 2026

1. [Angular-Constrained Hyperbolic Learning for Hierarchical Multimodal Survival Prediction](https://papers.miccai.org/miccai-2026/0064-Paper4614.html), MICCAI 2026 \
*Haotian Yang, Qing Zhang, Qingli Li, Yan Wang*

1. [BrainHTF: Learning Causal Graph Representation of Brain Connectome with Hyperbolic Transformer](https://papers.miccai.org/miccai-2026/0121-Paper2442.html), MICCAI 2026 \
*Qiyu Sun, Zhenlin Mao, Ruiqing Feng, Jiashuang Huang, Mingliang Wang*

1. [H2M-Net: Hierarchical Hyperbolic Memory Network for Pathological Report Generation](https://papers.miccai.org/miccai-2026/0440-Paper2164.html), MICCAI 2026 \
*Shuilian Yao, Qi Jia, Shirui Li, Yu Liu, Xin Fan*

1. [Hierarchical Hyperbolic Self-Attention Network for Medical Image Segmentation](https://papers.miccai.org/miccai-2026/0461-Paper1498.html), MICCAI 2026 \
*Shaocheng Jin, Rui Wang, Chen Hu, Tianyang Xu, Xiao-Jun Wu, Tao Zhou*

1. [Hyperbolic Contrastive Learning with Entailment for Spatial Transcriptomics](https://papers.miccai.org/miccai-2026/0480-Paper3824.html), MICCAI 2026 \
*Daniela Vega, Paula Cárdenas, Hannah Ceballos, Leonardo Manrique, Pablo Arbeláez*

1. [Hyperbolic Vision-Language Interaction for Semi-supervised Medical Image Segmentation](https://papers.miccai.org/miccai-2026/0481-Paper2184.html), MICCAI 2026 \
*Qiuchi He, Shaocheng Jin, Rui Wang, Tianyang Xu, Xiao-Jun Wu, Tao Zhou*

1. [HyperVLP: Enhancing Hierarchical Surgical Video-Language Pre-training in Hyperbolic Space](https://papers.miccai.org/miccai-2026/0482-Paper5295.html), MICCAI 2026 \
*Yaojun Hu, Kun Yuan, Nassir Navab, Haochao Ying, Jian Wu, Nicolas Padoy*

1. [HypOProto: Hyperbolic Ordinal Prototypes for Left Ventricular Filling Pressure Classification](https://papers.miccai.org/miccai-2026/0483-Paper5916.html), MICCAI 2026 \
*Victoria Wu, Nima Hashemi, Hooman Vaseli, Christina Luong, Purang Abolmaesumi, Teresa S. M. Tsang*

1. [Image-mediated fMRI-to-caption generation with visual pathway tokens and hyperbolic alignment](https://papers.miccai.org/miccai-2026/0489-Paper2335.html), MICCAI 2026 \
*Hyoungshin Choi, Youkyoung Lee, Bo-yong Park, Hyunjin Park*

#### RecSys 2026

1. [Towards Efficient Hyperbolic Representation Learning for Recommender Systems](https://doi.org/10.1145/3773078.3831789), RecSys 2026 \
*Tendai Mukande, Noel E. O Connor*

#### ECCV 2026

1. [Hyperbolic Hierarchical Clustering for Visual Representation Learning](https://eccv.ecva.net/virtual/2026/poster/3152), ECCV 2026 \
*Jianan Wei, Guikun Chen, Zhiyuan Weng, Chunchao Guo, Yujia Wang, Wenguan Wang*

1. [HHA: Hierarchical Hyperbolic Constraints for Imperceptible Point Cloud Attacks](https://eccv.ecva.net/virtual/2026/poster/4287), ECCV 2026 \
*Keke Tang, Yu Liao, Weilong Peng, Xiaofei Wang, Daizong Liu, Zhongyun Hua, Peican Zhu, Zhihong Tian*

1. [Rank-Aware Hyperbolic Alignment for Vision–Language Dataset Distillation](https://eccv.ecva.net/virtual/2026/poster/4352), ECCV 2026 \
*Jongoh Jeong, Sun-Kyung Lee, KUK-JIN YOON*

1. [Hierarchical Hyperbolic Representation Learning for Aerial-Ground Person Re-Identification](https://eccv.ecva.net/virtual/2026/poster/3795), ECCV 2026 \
*Qiwei Yang*

1. [ARGENT: Adaptive Hierarchical Image-Text Representations](https://eccv.ecva.net/virtual/2026/poster/5595), ECCV 2026 \
*Chuong Huynh, Hossein Souri, Abhinav Kumar, Vitali Petsiuk, Deen Dayal Mohan, Suren Kumar*

1. [HyFL-CLIP: Hyperbolic Fine-Tuning of CLIP for Robust Long-Context Understanding](https://eccv.ecva.net/virtual/2026/poster/5643), ECCV 2026 \
*jiha jang, Hayeon Kim, Junghun James Kim, Chulwon Lee, Se Young Chun*

#### UAI 2026

1. [Hyperbolic Belief Propagation](https://proceedings.mlr.press/v337/cheng26a.html), UAI 2026 \
*Zehua Cheng, Wei Dai, Jiahao Sun*

#### IJCAI-ECAI 2026

1. [HiCD: Hyperbolic Insight Through Decomposed Educational Graphs for Long-Tailed Cognitive Diagnosis](https://2026.ijcai.org/accepted-papers/), IJCAI-ECAI 2026 \
*Shengwei Ji, Wenli Wang, Yongqiang Xie, Fei Liu, Yonghui Yang*

#### KDD 2026

1. [Breaking Information Cocoons: A Hyperbolic Framework for Balancing Exploration and Exploitation in Recommender Systems](https://arxiv.org/abs/2411.13865), KDD 2026 \
*Qiyao Ma, Menglin Yang, Mingxuan Ju, Tong Zhao, Neil Shah, Rex Ying*

1. [Mitigating Privacy Risks in Graph Condensation from a Hyperbolic Geometry Perspective](https://dl.acm.org/doi/10.1145/3770854.3780335), KDD 2026 \
*Yuecen Wei, Liu Yang, Beining Yang, Qingyun Sun, Hao Peng, Tianyu Wo, Chunming Hu, Xingcheng Fu*

1. [Generalizing Graph Foundation Models via Hyperbolic Retrieval-Augmented Generation](https://dl.acm.org/doi/10.1145/3770855.3817750), KDD 2026 \
*Yifan Jin, Qirui Ji, Bin Qin, Jiangmeng Li, Lixiang Liu, Fuchun Sun, Changwen Zheng*

#### EMBC 2026

1. [Few-Shot Classification of C. elegans Developmental Stages via Explainable Hierarchical Hyperbolic Graph Embeddings](https://doi.org/10.1109/EMBC60369.2026.11837035), EMBC 2026 \
*Nazish Khalid, Logan Elliott, Tayo Obafemi-Ajayi, Donald Wunsch II, Andrea Scharf*

#### SIGIR 2026

1. [Multi-Perspective Driven Expected Location Preferences for Next POI Recommendations](https://sigir2026.org/SIGIR2026_program.pdf), SIGIR 2026 \
*Pengxiang Lan, Enneng Yang, Yuliang Liang, Jianzhe Zhao, Guibing Guo, Hai Zhao*

1. [StAR: Adaptive Structure-Aware Reranking for Semantic–Structural Alignment in GraphRAG](https://sigir2026.org/SIGIR2026_program.pdf), SIGIR 2026 (Short Paper) \
*Junghyun Oh, Sungsu Lim*

1. [HALO: Hyperbolic Adaptation via LoRA Overlay for Hierarchy-Aware Cross-Modal Retrieval](https://sigir2026.org/en-AU/pages/program/accepted-papers), SIGIR 2026 (Short Paper) \
*Teng Long, Andrew Yates*

#### MIDL 2026

1. [Hyperbolic U-Net for Robust Medical Image Segmentation](https://proceedings.mlr.press/v315/mishra26a.html), MIDL 2026 \
*Swasti S. Mishra, Max van Spengler, Erwin Berkhout, Pascal Mettes*

#### ICML 2026

1. [Attend to Anything: Foundation Model for Unified Human Attention Modeling](https://proceedings.mlr.press/v306/zhao26bc.html), ICML 2026 \
*Wenzhuo Zhao, Ronghao Xian, Keren Fu, Qijun Zhao*

1. [Asymmetric Multi-View Clustering with Hyperbolic Uncertainty Modeling](https://icml.cc/virtual/2026/poster/64351), ICML 2026 \
*Yiming Wang, Qun Li, Dongxia Chang, Jie Wen, Hua Dai, Fu Xiao*

1. [EEG-Based Multimodal Learning via Hyperbolic Mixture-of-Curvature Experts](https://icml.cc/virtual/2026/poster/63612), ICML 2026 \
*Runhe Zhou, Shanglin Li, Guanxiang Huang, Xinliang Zhou, Qibin Zhao, Motoaki Kawanabe, Yi Ding, Cuntai Guan*

1. [FlatLand: Personalized Graph Federated Learning via Tailored Lorentz Space](https://icml.cc/virtual/2026/poster/65064), ICML 2026 \
*Jiahong Liu, Ram Samarth B B, Xinyu Fu, Menglin Yang, Weixi Zhang, ZHITAO YING, Irwin King*

1. [HVAE: Hyperbolic Variational Autoencoder For Flexible Knowledge Transfer Across Multiple Domains](https://icml.cc/virtual/2026/poster/61457), ICML 2026 \
*Xiaolei Liu, Binfeng Wang, Kaixin Gao, Shaoshuai Li*

1. [HypCL: Adapting CLIP in Hyperbolic Space for Continual Learning](https://icml.cc/virtual/2026/poster/61473), ICML 2026 \
*Quan Cheng, Hao Yu, Da-Wei Zhou, Lijun Zhang*

1. [Hyperbolic Associative Memory Networks](https://icml.cc/virtual/2026/poster/61874), ICML 2026 \
*Boliang Hao, Bailing Zhang, Fangyu Wu*

1. [Hyperbolic Hierarchical Alignment for Video-Based Visible-Infrared Person Re-Identification](https://icml.cc/virtual/2026/poster/61983), ICML 2026 \
*Shuang Li, Changjiang Kuang, Jiaxu Leng, Mingpi Tan, Zhanjie Wu, Shuanglin Yan, Xinbo Gao*

1. [Hyperbolic Multimodal Continual Learning](https://icml.cc/virtual/2026/poster/62702), ICML 2026 \
*Jiahong Liu, Ming Shen, Xiaohao Liu, ZHITAO YING, Menglin Yang, Tat-Seng Chua, Irwin King*

1. [Hyperbolic Neural Operator](https://icml.cc/virtual/2026/poster/65554), ICML 2026 \
*jieyuan pei, Zhuoxuan Li, Wei Li, Haobo Zhang, jiawei jiang, Jianwei Zheng*

1. [Hyperbolic RQ-VAE enhanced Generative Recommendation with Differential-Length Codebook Strategy](https://icml.cc/virtual/2026/poster/65614), ICML 2026 \
*Aoran Zhang, Yu-Bin Yang, Yonghong Yu*

1. [Hyper-ICL: Attention Calibration with Hyperbolic Anchor Distillation for Multimodal In-Context Learning](https://icml.cc/virtual/2026/poster/61337), ICML 2026 \
*Niloufar Alipour Talemi, Hossein Kashiani, Fatemeh Afghah*

1. [Hyper-LLaVA: Hyperbolic Uncertainty-aware Modality-Balanced Routing for Multimodal Continual Instruction Tuning](https://icml.cc/virtual/2026/poster/66585), ICML 2026 \
*Kunlun Xu, YanQin Zhang, Wenwen Qiang, Jiahuan Zhou*

1. [HypRAG: Hyperbolic Dense Retrieval for Retrieval Augmented Generation](https://icml.cc/virtual/2026/poster/60847), ICML 2026 \
*Hiren Madhu, Ngoc Bui, Ali Maatouk, Leandros Tassiulas, Smita Krishnaswamy, Menglin Yang, Sukanta Ganguly, Kiran Srinivasan, ZHITAO YING*

1. [Klein Hyperbolic Metric Learning](https://icml.cc/virtual/2026/poster/62674), ICML 2026 \
*Yulin Zhang, Boxuan Hu, Huimin Li, Junlin Hu*

1. [Learning Attribute–Affordance Hierarchies in Hyperbolic Space for Open-Vocabulary 3D Object Affordance Grounding](https://icml.cc/virtual/2026/poster/63231), ICML 2026 \
*Yuxuan Wang, Tong Li, Yihang Zhu, Guangtao Lyu, Yukuan Min, Chenghao Xu, Jiexi Yan, Xu Yang, Cheng Deng*

1. [Path-Decoupled Hyperbolic Flow Matching for Few-Shot Adaptation](https://icml.cc/virtual/2026/poster/63540), ICML 2026 \
*Lin Li, Ziqi Jiang, Gefan Ye, Zhenqi He, Jiahui Li, Jun Xiao, Kwang-Ting Cheng, Long Chen*

1. [PointCHR: Point Cloud Analysis via Curvature-Aware Hyperbolic Rectification](https://icml.cc/virtual/2026/poster/60762), ICML 2026 \
*Xinxing Yu, Liying Yang, Hao Mo, Hui Ma, Fang Kai, Ajian Liu, Yanyan Liang*

1. [SkelHCC: A Hyperbolic CLIP-Driven Cache Adaptation Framework for Skeleton-based One-Shot Action Recognition](https://icml.cc/virtual/2026/poster/65336), ICML 2026 \
*Yanan Liu, Anqi Zhu, Jingmin Zhu, Jun Liu, Hossein Rahmani, Mohammed Bennamoun, Farid Boussaid, Dan Xu, Qiuhong Ke*

1. [Text-Driven Fusion for Infrared and Visible Images: Achieving Image Scene Adaptation on Hyperbolic Space](https://icml.cc/virtual/2026/poster/62712), ICML 2026 \
*Huan Kang, Hui Li, Tianyang Xu, Tao Zhou, Xiaojun Wu, Josef Kittler*

#### ACL 2026

1. [Beyond Single-View Detection: A Dual-Space Reasoning Framework for Interpretable Harmful Meme Understanding](https://aclanthology.org/2026.acl-long.480/), ACL 2026 \
*Wenqing Hou, Hongkui Tu, Ye Wang, Yue Zhang, Yuying Liu, Dong Zhu, Liqun Gao, Bin Zhou*

1. [TellWhisper: Tell Whisper Who Speaks When](https://aclanthology.org/2026.acl-long.861/), ACL 2026 \
*Yifan Hu, Peiji Yang, Zhisheng Wang, Yicheng Zhong, Rui Liu*

1. [Query-Aware Knowledge Retrieval via Hyperbolic Structuring](https://aclanthology.org/2026.acl-long.986/), ACL 2026 \
*Chuang Zhou, Junnan Dong, Yilin Xiao, Shengyuan Chen, Su Dong, di Yin, Xing Sun, Zhaozhuo Xu, Xiao Huang*

1. [MAGIC: Deep Geometric Evolution with Structural Consensus for Temporal Knowledge Graph Reasoning](https://aclanthology.org/2026.acl-long.1011/), ACL 2026 \
*Chengao Liu, Yuan Li, Yingze Wang, Jianbin Jiao*

1. [Prosody as Supervision: Bridging the Non-Verbal–Verbal for Multilingual Speech Emotion Recognition](https://aclanthology.org/2026.acl-long.1940/), ACL 2026 \
*Girish, Mohd Mujtaba Akhtar, Muskaan Singh*

1. [LOTUS: Evolving Multimodal Unlearning via Hyperbolic Entailment and Lorentz Transport](https://aclanthology.org/2026.acl-long.2195/), ACL 2026 \
*Zekun Wang, Jingjie Zeng, Yingxu Li, Hongfei Lin, Liang Yang*

#### ACL Findings 2026

1. [HypEHR: Hyperbolic Modeling of Electronic Health Records for Efficient Question Answering](https://aclanthology.org/2026.findings-acl.527/), Findings of ACL 2026 \
*Yuyu Liu, Sarang Rajendra Patil, Mengjia Xu, Tengfei Ma*

#### TheWebConf 2026

1. [SLFM: Semi-Supervised Local Community Detection Based on Hyperbolic Flow Matching](https://www2026.thewebconf.org/accepted/research-tracks.html), TheWebConf 2026 \
*Haixu Xiong, Li Sun, Yun Xiong, Suyang Zhou, Hongrun Ren, Yangyong Zhu*

1. [C-HyPOD: Causal Hyperbolic Learning with Prototype Orthogonal Disentanglement for Graph Out-of-Distribution Recommendation](https://www2026.thewebconf.org/accepted/research-tracks.html), TheWebConf 2026 \
*Jiahao Liang, Yutian Xiao, Haoran Yang, Zhiwen Yu, Jia-Nan Liu, Kaixiang Yang*

1. [Hyperbolic Multimodal Generative Representation Learning for Generalized Zero-Shot Multimodal Information Extraction](https://www2026.thewebconf.org/accepted/research-tracks.html), TheWebConf 2026 \
*Baohang Zhou, Kehui Song, Rize Jin, Yu Zhao, Xuhui Sui, Xinying Qian, Xingyue Guo, Ying Zhang*

#### CVPR 2026

1. [Hyperbolic Prototype Learning with Uncertainty-Aware Consistency for Continual Test-Time Segmentation](https://openaccess.thecvf.com/content/CVPR2026/html/Gole_Hyperbolic_Prototype_Learning_with_Uncertainty-Aware_Consistency_for_Continual_Test-Time_Segmentation_CVPR_2026_paper.html), CVPR 2026 \
*Siddhant Gole, Akash Pal, Amit More, S Divakar Bhat, Subhasis Chaudhuri, Biplab Banerjee*

1. [GeoWorld: Geometric World Models](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_GeoWorld_Geometric_World_Models_CVPR_2026_paper.html), CVPR 2026 \
*Zeyu Zhang, Danning Li, Ian Reid, Richard Hartley*

1. [HiTag: Hierarchical Image Tagging with Hyperbolic Vision-Language Modeling](https://bjxdw.github.io/), CVPR 2026 \
*Yi Yang, Ziyue Peng, Kang Zhang, Xincheng Tan, Fan Lu, Jingting Ding, Kecheng Zheng, Minfeng Zhu, Wei Chen*

1. [HypeVPR: Exploring Hyperbolic Space for Perspective to Equirectangular Visual Place Recognition](https://openaccess.thecvf.com/content/CVPR2026/html/Woo_HypeVPR_Exploring_Hyperbolic_Space_for_Perspective_to_Equirectangular_Visual_Place_CVPR_2026_paper.html), CVPR 2026 \
*Suhan Woo, Seongwon Lee, Jinwoo Jang, Euntai Kim*

1. [Learning Hierarchical Hyperbolic Mixture Model for Part-aware 3D Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Learning_Hierarchical_Hyperbolic_Mixture_Model_for_Part-aware_3D_Generation_CVPR_2026_paper.html), CVPR 2026 \
*Qitong Yang, Mingtao Feng, Zijie Wu, Huixin Zhu, Weisheng Dong, Yaonan Wang, Ajmal Mian*

1. [Hyperbolic Relational Prompts for Intersectional Fairness in Medical VLMs](https://openaccess.thecvf.com/content/CVPR2026/html/Qian_Hyperbolic_Relational_Prompts_for_Intersectional_Fairness_in_Medical_VLMs_CVPR_2026_paper.html), CVPR 2026 \
*Jiayu Qian, Zongxian Yang, Guanxing Chen, Pengwei Hu, KC Tan, Yan Wang, Yu-An Huang, Zhi-An Huang*

1. [HyperST: Hierarchical Hyperbolic Learning for Spatial Transcriptomics Prediction](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_HyperST_Hierarchical_Hyperbolic_Learning_for_Spatial_Transcriptomics_Prediction_CVPR_2026_paper.html), CVPR 2026 \
*Chen Zhang, Yilu An, Ying Chen, Hao Li, Xitong Ling, Lihao Liu, Junjun He, Yuxiang Lin, Zihui Wang, Rongshan Yu*

1. [Hyperbolic Defect Feature Synthesis for Few-Shot Defect Classification](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Hyperbolic_Defect_Feature_Synthesis_for_Few-Shot_Defect_Classification_CVPR_2026_paper.html), CVPR 2026 \
*Huimin Li, Boxuan Hu, Yulin Zhang, Xiuzhuang Zhou, Junlin Hu*

1. [H2-Surv: Hierarchical Hyperbolic Multimodal Representation Learning for Survival Prediction](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_H2-Surv_Hierarchical_Hyperbolic_Multimodal_Representation_Learning_for_Survival_Prediction_CVPR_2026_paper.html), CVPR 2026 \
*Jiaqi Yang, Wenting Chen, Xiangjian He, Yuanbai Li, Sen Yang, Linlin Shen, Xiaohan Xing*

1. [Hyperbolic Gramian Volumes for Multimodal Alignment](https://openaccess.thecvf.com/content/CVPR2026/html/Na_Hyperbolic_Gramian_Volumes_for_Multimodal_Alignment_CVPR_2026_paper.html), CVPR 2026 \
*Saiyang Na, Feng Jiang, Qifeng Zhou, Wenliang Zhong, Thao M. Dang, Yuzhi Guo, Hehuan Ma, Chunyuan Li, Weizhi An, Junzhou Huang*

1. [Hyperbolic Busemann Neural Networks](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Hyperbolic_Busemann_Neural_Networks_CVPR_2026_paper.html), CVPR 2026 \
*Ziheng Chen, Bernhard Schölkopf, Nicu Sebe*

1. [Uncertainty-guided Compositional Alignment with Part-to-Whole Semantic Representativeness in Hyperbolic Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_Uncertainty-guided_Compositional_Alignment_with_Part-to-Whole_Semantic_Representativeness_in_Hyperbolic_Vision-Language_CVPR_2026_paper.html), CVPR 2026 \
*Hayeon Kim, Ji Ha Jang, Junghun James Kim, Se Young Chun*

#### AISTATS 2026

1. [Hyperbolic Learning with Supervision from any Granularity](https://virtual.aistats.org/virtual/2026/poster/13707), AISTATS 2026 \
*Mina GhadimiAtigh, Max van Spengler, Teng Long, Melika Ayoughi, Tejaswi Kasarla, Pascal Mettes*

1. [Ergodic and Subhomogeneous Dynamics in Hyperbolic Neural Networks](https://virtual.aistats.org/virtual/2026/poster/13530), AISTATS 2026 \
*Nico Alvarado, Sebastian Burgos*

1. [Hyperbolic Part-Whole Image Segmentation](https://virtual.aistats.org/virtual/2026/poster/13361), AISTATS 2026 \
*Mikhail Vlasenko, Mina GhadimiAtigh, Pascal Mettes*

#### ICLR 2026

1. [Understanding and Improving Hyperbolic Deep Reinforcement Learning](https://openreview.net/forum?id=7rfdenlP1L), ICLR 2026 Poster \
*Timo Klein, Thomas Lang, Andrii Shkabrii, Alexander Sturm, Kevin Sidak, Lukas Miklautz, Claudia Plant, Yllka Velaj, Sebastian Tschiatschek*

1. [PoinnCARE: Hyperbolic Multi-Modal Learning for Enzyme Classification](https://openreview.net/forum?id=dGxAYNK6JU), ICLR 2026 Poster \
*Kun Xie, Peng Zhou, Xingyi Zhang, Wei Liu, Peilin Zhao, Sibo Wang, Biaobin Jiang*

1. [The Natural Geometry of Code: Hyperbolic Representation Learning for Program Reasoning](https://openreview.net/forum?id=oq4jXWaFyH), ICLR 2026 Poster \
*Weilin Zhou*

1. [Intrinsic Lorentz Neural Network](https://openreview.net/forum?id=NNnkLi1ALt), ICLR 2026 Poster \
*Xianglong Shi, Ziheng Chen, Yunhan Jiang, Nicu Sebe*

1. [PHyCLIP: $\ell_1$-Product of Hyperbolic Factors Unifies Hierarchy and Compositionality in Vision-Language Representation Learning](https://openreview.net/forum?id=I3Ct1eDmVI), ICLR 2026 Poster \
*Daiki Yoshikawa, Takashi Matsubara*

#### WACV 2026

1. [Lorentz Entailment Cone for Semantic Segmentation](https://openaccess.thecvf.com/content/WACV2026/html/Hasan_Lorentz_Entailment_Cone_for_Semantic_Segmentation_WACV_2026_paper.html), WACV 2026 \
*Zahid Hasan, Masud Ahmed, Nirmalya Roy*

1. [Dual-Domain Multimodal Hyperbolic Fusion for Cardiopulmonary Disease Diagnosis in Emergency Care](https://openaccess.thecvf.com/content/WACV2026/html/Nan_Dual-Domain_Multimodal_Hyperbolic_Fusion_for_Cardiopulmonary_Disease_Diagnosis_in_Emergency_WACV_2026_paper.html), WACV 2026 \
*Ke Nan, Maggie Samaan, Benjamin Burns, Xia Ning, Yuchi Han, Yuan Xue*

#### ICBDML 2026

1. [LLM Orchestration with Geometry-Aware Memory](https://doi.org/10.1109/ICBDML68582.2026.11544690), ICBDML 2026 \
*Dhruv Mojila*

#### WSDM 2026

1. [PR-CapsNet: Pseudo-Riemannian Capsule Network with Adaptive Curvature Routing for Graph Learning](https://wsdm-conference.org/2026/index.php/accepted-papers/), WSDM 2026 \
*Ye Qin, Jingchao Wang, Yang Shi, Haiying Huang, Junxu Li, Weijian Liu, Tinghui Chen, Jinghui Qin*

#### AAAI 2026

1. [Learning Protein–Ligand Binding in Hyperbolic Space](https://ojs.aaai.org/index.php/AAAI/article/view/37086), AAAI 2026 \
*Jianhui Wang, Wenyu Zhu, Bowen Gao, Xin Hong, Ya-Qin Zhang, Wei-Ying Ma, Yanyan Lan*

1. [Angular Gradient Sign Method: Uncovering Vulnerabilities in Hyperbolic Networks](https://ojs.aaai.org/index.php/AAAI/article/view/37475), AAAI 2026 \
*Minsoo Jo, Dongyoon Yang, Taesup Kim*

1. [HyFI: Hyperbolic Feature Interpolation for Brain-Vision Alignment](https://ojs.aaai.org/index.php/AAAI/article/view/37476), AAAI 2026 \
*Sangmin Jo, Wootaek Jeong, Da-Woon Heo, Yoohwan Hwang, Heung-Il Suk*

1. [Hyperbolic Hierarchical Alignment Reasoning Network for Text-3D Retrieval](https://ojs.aaai.org/index.php/AAAI/article/view/37576), AAAI 2026 \
*Wenrui Li, Yidan Lu, Yeyu Chai, Rui Zhao, Hengyu Man, Xiaopeng Fan*

1. [Towards LLM-Empowered Knowledge Tracing via LLM-Student Hierarchical Behavior Alignment in Hyperbolic Space](https://ojs.aaai.org/index.php/AAAI/article/view/38494), AAAI 2026 \
*Xingcheng Fu, Shengpeng Wang, Yisen Gao, Xianxian Li, Chunpei Li, Qingyun Sun, Dongran Yu*

1. [Hyperbolic-Enhanced Mixture-of-Experts Mamba for Sequential Recommendation](https://ojs.aaai.org/index.php/AAAI/article/view/38567), AAAI 2026 \
*Yuwen Liu, Lianyong Qi, Xingyuan Mao, Weiming Liu, Xuhui Fan, Qiang Ni, Xuyun Zhang, Yang Zhang, Yuan Tian, Amin Beheshti*

1. [FlorE: Integrating Full Lorentz Group and Directional Offsets for Effective Knowledge Graph Embedding](https://ojs.aaai.org/index.php/AAAI/article/view/39238), AAAI 2026 \
*Zehua Duo, Jiang Li, Xiangdong Su, Guanglai Gao*

1. [Adaptive Hyperbolic Kernels: Modulated Embedding in de Branges-Rovnyak Spaces](https://ojs.aaai.org/index.php/AAAI/article/view/39738), AAAI 2026 \
*Leping Si, Meimei Yang, Hui Xue, Shipeng Zhu, Pengfei Fang*

1. [Wasserstein-Aligned Hyperbolic Multi-View Clustering](https://ojs.aaai.org/index.php/AAAI/article/view/39851), AAAI 2026 \
*Rui Wang, Yuting Jiang, Xiaoqing Luo, Xiao-Jun Wu, Nicu Sebe, Ziheng Chen*

1. [Hyperbolic Continuous Structural Entropy for Hierarchical Clustering](https://ojs.aaai.org/index.php/AAAI/article/view/40035), AAAI 2026 \
*Guangjie Zeng, Hao Peng, Angsheng Li, Li Sun, Chunyang Liu, Shengze Li, Yicheng Pan, Philip S. Yu*

### 2025

#### LoG 2025

1. [Hyperbolic Kernel Convolution: A Generic Framework](https://proceedings.mlr.press/v269/qu25a.html), LoG 2025 \
*Eric Qu, Lige Zhang, Habib Debaya, Yue Wu, Dongmian Zou*

#### NeurIPS 2025

1. [HELM: Hyperbolic Large Language Models via Mixture-of-Curvature Experts](https://arxiv.org/abs/2505.24722), NeurIPS 2025 \
*Neil He, Rishabh Anand, Hiren Madhu, Ali Maatouk, Smita Krishnaswamy, Leandros Tassiulas, Menglin Yang, Rex Ying*

1. [Hyperbolic Fine-Tuning for Large Language Models](https://neurips.cc/virtual/2025/poster/117823), NeurIPS 2025 (Spotlight) \
*Menglin Yang, Ram Samarth B B, Aosong Feng, Bo Xiong, Jiahong Liu, Irwin King, Rex Ying*

1. [HyperET: Efficient Training in Hyperbolic Space for Multi-modal Large Language Models](https://neurips.cc/virtual/2025/poster/118372), NeurIPS 2025 (Oral) \
*Zelin Peng, Zhengqin Xu, Qingyang Liu, Xiaokang Yang, Wei Shen*

1. [Hyperbolic Dataset Distillation](https://arxiv.org/abs/2505.24623), [Code](https://github.com/Guang000/HDD), NeurIPS 2025 \
*Wenyuan Li, Guang Li, Keisuke Maeda, Takahiro Ogawa, Miki Haseyama*

1. [Geo-Sign: Hyperbolic Contrastive Regularisation for Geometrically Aware Sign Language Translation](https://arxiv.org/abs/2506.00129), [Code](https://github.com/ed-fish/geo-sign), NeurIPS 2025 \
*Edward Fish, Richard Bowden*

#### NeurIPS 2025 Workshop

1. [Hyperbolic Multimodal Representation Learning for Biological Taxonomies](https://arxiv.org/abs/2508.16744), NeurIPS 2025 Workshop on Imageomics \
*ZeMing Gong, Chuanqi Tang, Xiaoliang Huo, Nicholas Pellegrino, Austin T. Wang, Graham W. Taylor, Angel X. Chang, Scott C. Lowe, Joakim Bruslund Haurum*

1. [Hyperbolic Few-Shot Learning for Taxonomic Plant Classification](https://openreview.net/forum?id=7F9ObzcT7I), NeurIPS 2025 Workshop on Imageomics \
*Mithil Shah*

#### EMNLP 2025

1. [HyperKGR: Knowledge Graph Reasoning in Hyperbolic Space with Graph Neural Network Encoding Symbolic Path](https://aclanthology.org/2025.emnlp-main.1279/), EMNLP 2025 \
*Lihui Liu*

#### EMNLP Findings 2025

1. [Exploring Hyperbolic Hierarchical Structure for Multimodal Rumor Detection](https://aclanthology.org/2025.findings-emnlp.8/), Findings of EMNLP 2025 \
*Md Mahbubur Rahman, Shufeng Hao, Chongyang Shi, An Lao, Jinyan Liu*

1. [Human-Inspired Obfuscation for Model Unlearning: Local and Global Strategies with Hyperbolic Representations](https://aclanthology.org/2025.findings-emnlp.774/), Findings of EMNLP 2025 \
*Zekun Wang, Jingjie Zeng, Yingxu Li, Liang Yang, Hongfei Lin*

#### ICCV 2025

1. [Enhancing Partially Relevant Video Retrieval with Hyperbolic Learning](https://arxiv.org/pdf/2507.17402),  [Code](https://github.com/lijun2005/ICCV25-HLFormer), ICCV 2025, \
*Jun Li, Jinpeng Wang, Chaolei Tan, Niu Lian, Long Chen, Yaowei Wang, Min Zhang, Shu-Tao Xia, Bin Chen*

1. [HypDAE: Hyperbolic Diffusion Autoencoders for Hierarchical Few-shot Image Generation](https://arxiv.org/abs/2411.17784), ICCV 2025 \
*Lingxiao Li, Kaixuan Fan, Boqing Gong, Xiangyu Yue*

1. [Learning Visual Hierarchies in Hyperbolic Space for Image Retrieval](https://arxiv.org/abs/2411.17490), ICCV 2025 \
*Ziwei Wang, Sameera Ramasinghe, Chenchen Xu, Julien Monteil, Loris Bazzani, Thalaiyasingam Ajanthan*

1. [Riemannian-Geometric Fingerprints of Generative Models](https://openaccess.thecvf.com/content/ICCV2025/html/Song_Riemannian-Geometric_Fingerprints_of_Generative_Models_ICCV_2025_paper.html), ICCV 2025 \
*Hae Jin Song, Laurent Itti*

#### RecSys 2025

1. [Learning geometry-aware recommender systems with manifold regularization](https://recsys.acm.org/recsys25/accepted-contributions/), RecSys 2025 (LBR) \
*Zaira Zainulabidova, Julia Borisova, Alexander Hvatov*

1. [Leveraging Geometric Insights in Hyperbolic Triplet Loss for Improved Recommendations](https://recsys.acm.org/recsys25/accepted-contributions/), RecSys 2025 (LBR) \
*Viacheslav Yusupov, Maxim Rakhuba, Evgeny Frolov*

#### KDD 2025

1. [Understanding and Mitigating Hyperbolic Dimensional Collapse in Graph Contrastive Learning](https://dl.acm.org/doi/abs/10.1145/3690624.3709249), KDD 2025 \
*Yifei Zhang, Hao Zhu, Menglin Yang, Jiahong Liu, Rex Ying, Irwin King, Piotr Koniusz*

1. [Lorentzian Residual Neural Networks](https://dl.acm.org/doi/10.1145/3690624.3709292), KDD 2025 \
  *Neil He, Menglin Yang, Rex Ying*

1. [Hyperbolic Deep Learning for Foundation Models: A Survey](https://arxiv.org/abs/2507.17787), KDD 2025 \
  *Neil He, Hiren Madhu, Ngoc Bui, Menglin Yang, Rex Ying*

#### ACL Findings 2025

1. [Multi-Hop Reasoning for Question Answering with Hyperbolic Representations](https://aclanthology.org/2025.findings-acl.908/), Findings of ACL 2025 \
*Simon Welz, Lucie Flek, Akbar Karimi*

1. [Lifelong Model Editing with Graph-Based External Memory](https://aclanthology.org/2025.findings-acl.690/), Findings of ACL 2025 \
*Yash Kumar Atri, Ahmed Alaa, Thomas Hartvigsen*

#### ICML 2025

1. [Hyperbolic-PDE GNN: Spectral Graph Neural Networks in the Perspective of A System of Hyperbolic Partial Differential Equations](https://arxiv.org/abs/2505.23014), ICML 2025 \
*Juwei Yue, Haikuo Li, Jiawei Sheng, Xiaodong Li, Taoyu Su, Tingwen Liu, Li Guo*

1. [Sparse Spectral Training and Inference on Euclidean and Hyperbolic Neural Networks](https://arxiv.org/abs/2405.15481), ICML 2025 \
*Jialin Zhao, Yingtao Zhang, Xinghang Li, Huaping Liu, Carlo Cannistraci*

1. [Low-distortion and GPU-compatible Tree Embeddings in Hyperbolic Space](https://arxiv.org/abs/2502.17130), ICML 2025 \
*Max van Spengler, Pascal Mettes*

1. [Learning Along the Arrow of Time: Hyperbolic Geometry for Backward-Compatible Representation Learning](https://arxiv.org/abs/2506.05826), ICML 2025 \
*Ngoc Bui, Menglin Yang, Runjin Chen, Leonardo Neves, Mingxuan Ju, Zhitao Ying, Neil Shah, Tong Zhao*

1. [Hyperbolic Graph Transformer for Collaborative Filtering](https://arxiv.org/abs/2502.15693), ICML 2025 \
*Yang Xin, Xingrun Li, Heng Chang, Yang Jinze, Xihong Yang, Shengyu Tao, Maiko Shigeno, Ningkang Chang, Junfeng Wang, Dawei Yin, Erxue Min*

1. [Mixed-Curvature Decision Trees and Random Forests](https://proceedings.mlr.press/v267/chlenski25a.html), ICML 2025 \
*Philippe Chlenski, Quentin Chu, Raiyan R. Khan, Kaizhu Du, Antonio Khalil Moretti, Itsik Pe'er*

1. [A Mixed-Curvature based Pre-training Paradigm for Multi-Task Vehicle Routing Solver](https://openreview.net/forum?id=JsPyLqCgks), ICML 2025 \
*Suyu Liu, Zhiguang Cao, Shanshan Feng, Yew Soon Ong*

1. [Curvature-aware Graph Attention for PDEs on Manifolds](https://xiucheng.org/assets/pdfs/icml25-curv-gt.pdf), ICML 2025 \
*Yunfeng Liao, Jiawen Guan, Xiucheng Li*

#### SIGIR 2025

1. [VoRec: Enhancing Recommendation with Voronoi Diagram in Hyperbolic Space](https://sigir2025.dei.unipd.it/accepted-papers.html), SIGIR 2025 \
*Yong Chen, Li Li, Wei Peng, Songzhi Su*

1. [Large Language Models Enhanced Hyperbolic Space Recommender Systems](https://arxiv.org/abs/2504.05694), SIGIR 2025 \
*Wentao Cheng, Zhida Qin, Zexue Wu, Pengzhan Zhou, Tianyu Huang*

1. [Hyperbolic Multi-Criteria Rating Recommendation](https://sigir2025.dei.unipd.it/accepted-papers.html), SIGIR 2025 \
*Zhihao Guo, Ting Han, Peng Song, Chenjiao Feng, Kaixuan Yao, Jiye Liang*

#### CVPR 2025

1. [Hyperbolic Category Discovery](https://arxiv.org/abs/2504.06120), CVPR 2025 \
*Yuanpei Liu, Zhenqi He, Kai Han*

1. [Parameter-efficient Fine-tuning in Hyperspherical Space for Open-vocabulary Semantic Segmentation](https://arxiv.org/abs/2405.18840), CVPR 2025 \
*Zelin Peng, Zhengqin Xu, Zhilin Zeng, Changsong Wen, Yu Huang, Menglin Yang, Feilong Tang, Wei Shen*

1. [Hyperbolic Safety-Aware Vision-Language Models](https://arxiv.org/abs/2503.12127), CVPR 2025 \
*Tobia Poppi, Tejaswi Kasarla, Pascal Mettes, Lorenzo Baraldi, Rita Cucchiara*

1. [Hyperbolic Uncertainty-Aware Few-Shot Incremental Point Cloud Segmentation](https://cvpr.thecvf.com/virtual/2025/poster/34838), CVPR 2025 \
*Tanuj Sur, Samrat Mukherjee, Kaizer Rahaman, Subhasis Chaudhuri, Muhammad Haris Khan, Biplab Banerjee*

1. [Deep Change Monitoring: A Hyperbolic Representative Learning Framework and a Dataset for Long-term Fine-grained Tree Change Detection](https://arxiv.org/abs/2503.00643), CVPR 2025 \
*Yante Li, Hanwen Qi, Haoyu Chen, Liang Xinlian, Guoying Zhao*

#### AISTATS 2025

1. [Knowledge Graph Completion with Mixed Geometry Tensor Factorization](https://proceedings.mlr.press/v258/yusupov25a.html), AISTATS 2025 \
*Viacheslav Yusupov, Maxim Rakhuba, Evgeny Frolov*

1. [Hyperbolic Prototypical Entailment Cones for Image Classification](https://proceedings.mlr.press/v258/fonio25a.html), AISTATS 2025 \
*Samuele Fonio, Roberto Esposito, Marco Aldinucci*

1. [Hyperboloid GPLVM for Discovering Continuous Hierarchies via Nonparametric Estimation](https://proceedings.mlr.press/v258/watanabe25a.html), AISTATS 2025 \
*Koshi Watanabe, Keisuke Maeda, Takahiro Ogawa, Miki Haseyama*

1. [Variational Combinatorial Sequential Monte Carlo for Bayesian Phylogenetics in Hyperbolic Space](https://proceedings.mlr.press/v258/chen25f.html), AISTATS 2025 \
*Alex Chen, Philippe Chlenski, Kenneth Munyuza, Antonio Khalil Moretti, Christian A. Naesseth, Itsik Pe'er*

#### ICLR 2025

1. [Compositional Entailment Learning for Hyperbolic Vision-Language Models](https://openreview.net/forum?id=3i13Gev2hV), ICLR 2025 \
   Avik Pal, Max van Spengler, Guido Maria D'Amely di Melendugno, Alessandro Flaborea, Fabio Galasso, Pascal Mettes

1. [Hyperbolic Genome Embeddings](https://openreview.net/forum?id=NkGDNM8LB0), ICLR 2025 \
   Raiyan R. Khan, Philippe Chlenski, Itsik Pe'er

1. [Tree-Wasserstein Distance for High Dimensional Data with a Latent Feature Hierarchy](https://openreview.net/forum?id=nYjAzwor9R), ICLR 2025 \
   Ya-Wei Eileen Lin, Ronald R. Coifman, Gal Mishne, Ronen Talmon

1. [Gyrogroup Batch Normalization](https://openreview.net/forum?id=d1NWq4PjJW), ICLR 2025 \
   Ziheng Chen, Yue Song, Xiaojun Wu, Nicu Sebe

1. [Spectro-Riemannian Graph Neural Networks](https://openreview.net/forum?id=2MLvV7fvAz), ICLR 2025 \
   Karish Grover, Haiyang Yu, Xiang song, Qi Zhu, Han Xie, Vassilis N. Ioannidis, Christos Faloutsos

#### WSDM 2025

1. [Review-Based Hyperbolic Cross-Domain Recommendation](https://www.wsdm-conference.org/2025/accepted-papers/), WSDM 2025 \
*Yoonhyuk Choi, Jiho Choi, Taewook Ko*

#### COLING 2025

1. [Graph Representation Learning in Hyperbolic Space via Dual-Masked](https://aclanthology.org/2025.coling-main.43/), COLING 2025 \
*Rui Gong, Zuyun Jiang, Daren Zha*

1. [Partial Order-centered Hyperbolic Representation Learning for Few-shot Relation Extraction](https://aclanthology.org/2025.coling-main.101/), COLING 2025 \
*Biao Hu, Zhen Huang, Minghao Hu, Pinglv Yang, Peng Qiao, Yong Dou, Zhilin Wang*

1. [Jump To Hyperspace: Comparing Euclidean and Hyperbolic Loss Functions for Hierarchical Multi-Label Text Classification](https://aclanthology.org/2025.coling-main.287/), COLING 2025 \
*Jens Van Nooten, Walter Daelemans*

1. [HYDEN: Hyperbolic Density Representations for Medical Images and Reports](https://aclanthology.org/2025.coling-main.420/), COLING 2025 \
*Zhi Qiao, Linbin Han, Xiantong Zhen, Jiahong Gao, Zhen Qian*

### 2024

#### NeurIPS 2024

1. [Learning Structured Representations with Hyperbolic Embeddings](https://arxiv.org/abs/2412.01023), NeurIPS 2024 \
Aditya Sinha, Siqi Zeng, Makoto Yamada, Han Zhao

1. [Hyperbolic Embeddings of Supervised Models](https://openreview.net/pdf/462449e98af15b416d5418ce67b4921a32541c11.pdf), NeurIPS 2024, [Slides](https://users.cecs.anu.edu.au/~rnock/docs/neurips24-nansw-slides.pdf) \
Richard Nock, Ehsan Amid, Frank Nielsen, Alexander Soen, Manfred Warmuth

1. [Language Models as Hierarchy Encoders](https://arxiv.org/abs/2401.11374), NeurIPS 2024 \
Yuan He, Zhangdie Yuan, Jiaoyan Chen, Ian Horrocks

1. [Non-Euclidean Mixture Model for Social Network Embedding](https://arxiv.org/pdf/2411.04876), NeurIPS 2024 \
Roshni G. Iyer, Yewen Wang, Wei Wang, Yizhou Sun

#### KDD 2024

1. [Hypformer: Exploring Efficient Hyperbolic Transformer Fully in Hyperbolic Space](https://arxiv.org/abs/2407.01290), KDD 2024 \
Menglin Yang, Harshit Verma, Delvin Ce Zhang, Jiahong Liu, Irwin King, Rex Ying

1. [Predicting Long-term Dynamics of Complex Networks via Identifying Skeleton in Hyperbolic Space](https://arxiv.org/abs/2408.09845), KDD 2024 \
Ruikun Li, Huandong Wang, Jinghua Piao, Qingmin Liao, Yong Li

1. [Improving Robustness of Hyperbolic Neural Networks by Lipschitz Analysis](https://dl.acm.org/doi/pdf/10.1145/3637528.3671875), KDD 2024 \
Yuekang Li*, Yidan Mao*, Yifei Yang, Dongmian Zou

#### ICML 2024

1. [Hyperbolic Active Learning for Semantic Segmentation under Domain Shift](https://proceedings.mlr.press/v235/franco24a.html), ICML 2024 \
Luca Franco, Paolo Mandica, Konstantinos Kallidromitis, Devin Guillory, Yu-Teng Li, Trevor Darrell, Fabio Galasso

1. [Hyperbolic Geometric Latent Diffusion Model for Graph Generation](https://proceedings.mlr.press/v235/fu24c.html), ICML 2024 \
*Xingcheng Fu · Yisen Gao · Yuecen Wei · Qingyun Sun · Hao Peng · Jianxin Li · Xianxian Li*

1. [Bringing Motion Taxonomies to Continuous Domains via GPLVM on Hyperbolic manifolds](https://proceedings.mlr.press/v235/jaquier24a.html), ICML 2024 \
Noémie Jaquier, Leonel Rozo, Miguel González-Duque, Viacheslav Borovitskiy, Tamim Asfour

1. [Hyperbolic Optimizer as a Dynamical System](https://proceedings.mlr.press/v235/alvarado24a.html), ICML 2024 \
Nico Alvarado, Hans Lobel

#### SIGIR 2024

1. [MetaHKG: Meta Hyperbolic Learning for Few-shot Temporal Reasoning](https://dl.acm.org/doi/10.1145/3626772.3657711), SIGIR 2024 \
*Ruijie Wang, Yutong Zhang, Jinyang Li, Shengzhong Liu, Dachun Sun, Tianchen Wang, Tianshi Wang, Yizhuo Chen, Denizhan Kara, Tarek Abdelzaher*

#### CVPR 2024

1. [Rethinking Generalizable Face Anti-spoofing via Hierarchical Prototype-guided Distribution Refinement in Hyperbolic Space](https://openaccess.thecvf.com/content/CVPR2024/papers/Hu_Rethinking_Generalizable_Face_Anti-spoofing_via_Hierarchical_Prototype-guided_Distribution_Refinement_in_CVPR_2024_paper.pdf), CVPR 2024 \
Chengyang Hu, Ke-Yue Zhang, Taiping Yao, Shouhong Ding, Lizhuang Ma

1. [Improving Visual Recognition with Hyperbolical Visual Hierarchy Mapping](https://openaccess.thecvf.com/content/CVPR2024/html/Kwon_Improving_Visual_Recognition_with_Hyperbolical_Visual_Hierarchy_Mapping_CVPR_2024_paper.html), CVPR 2024 \
*Hyeongjun Kwon, Jinhyun Jang, Jin Kim, Kwonyoung Kim, Kwanghoon Sohn*

1. [Hyperbolic Learning with Synthetic Captions for Open-World Detection](https://arxiv.org/abs/2404.05016), CVPR 2024 \
Fanjie Kong, Yanbei Chen, Jiarui Cai, Davide Modolo

1. [Hyperbolic Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_Hyperbolic_Anomaly_Detection_CVPR_2024_paper.pdf), CVPR 2024 \
Huimin Li, Zhentao Chen, Yunhao Xu, Junlin Hu

1. [Accept the Modality Gap: An Exploration in the Hyperbolic Space](https://openaccess.thecvf.com/content/CVPR2024/papers/Ramasinghe_Accept_the_Modality_Gap_An_Exploration_in_the_Hyperbolic_Space_CVPR_2024_paper.pdf), CVPR 2024 \
Sameera Ramasinghe Violetta Shevchenko Gil Avraham Ajanthan Thalaiyasingam

1. [G^3-LQ: Marrying Hyperbolic Alignment with Explicit Semantic-Geometric Modeling for 3D Visual Grounding](https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_G3-LQ_Marrying_Hyperbolic_Alignment_with_Explicit_Semantic-Geometric_Modeling_for_3D_CVPR_2024_paper.pdf), CVPR 2024 \
Yuan Wang, Yali Li, Shengjin Wang

#### WWW 2024

1. [An Efficient Automatic Meta-Path Selection for Social Event Detection via Hyperbolic Space](https://dl.acm.org/doi/10.1145/3589334.3645526), WWW 2024 \
Zitai Qiu. Congbo Ma, Jia Wu. Jian Yang

#### ICDE 2024

1. [Logical Relation Modeling and Mining in Hyperbolic Space for Recommendation](https://www.cs.emory.edu/~jyang71/files/logirec.pdf), ICDE 2024 \
Yanchao Tan, Hang Lv, Zihao Zhou, Wenzhong Guo, Bo Xiong, Weiming Liu, Chaochao Chen, Shiping Wang, Carl Yang

#### ICLR 2024

1. [Leveraging Hyperbolic Embeddings for Coarse-to-Fine Robot Design](https://arxiv.org/abs/2311.00462), ICLR 2024 \
*Heng Dong, Junyu Zhang, Chongjie Zhang*

1. [Fully Hyperbolic Convolutional Neural Networks for Computer Vision](https://proceedings.iclr.cc/paper_files/paper/2024/hash/d0e83f2f6efb967577a7ec4239edefd5-Abstract-Conference.html), ICLR 2024 \
*Ahmad Bdeir, Kristian Schwethelm, Niels Landwehr*

1. [Fast Hyperboloid Decision Tree Algorithms](https://arxiv.org/abs/2310.13841), ICLR 2024 \
*Philippe Chlenski, Ethan Turok, Antonio Moretti, Itsik Pe'er*

1. [Shadow Cones: A Generalized Framework for Partial Order Embeddings](https://arxiv.org/abs/2305.15215), ICLR 2024 \
*Tao Yu, Toni J.B. Liu, Albert Tseng, Christopher De Sa*

## Citation

```bibtex
@misc{yang2026hyperbolic,
  title  = {{A Survey of Non-Euclidean Geometric Learning from Hyperbolic to Mixed-Curvature Spaces}},
  author = {Yang, Menglin and Liu, Zihao and Liu, Jiahong and Li, Jindong and
            Cao, Linxiao and Zhang, Buze and King, Irwin},
  year   = {2026},
  url    = {https://hyperboliclearning.github.io/survey/}
}
```
