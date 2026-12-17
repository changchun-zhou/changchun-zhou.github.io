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

I am currently a Postdoctoral Associate in the Department of Electrical and Computer Engineering at Duke University, with the Duke Center for Computational Evolutionary Intelligence ([DCEI](https://cei.pratt.duke.edu/)), supervised by [Prof. Yiran Chen](https://cei.pratt.duke.edu/people/yiran-chen) and [Prof. Hai "Helen" Li](https://cei.pratt.duke.edu/people/hai-helen-li). I received the Ph.D. degree of Microelectronics and Solid-State Electronics in the School of Integrated Circuits, Peking University, China, in Jan. 2024, supervised by [Prof. Hailong Jiao](https://www.ece.pku.edu.cn/info/1045/2719.htm) at [PKU-VLSI Lab](http://www.PKU-VLSI.com). I received the Bachelor degree of Microelectronics Science and Engineering from Sun Yat-sen University, Guangzhou, China, in Jul. 2018.
{: style="margin-bottom: 2em;"}

My research builds effective AI hardware by aligning algorithms and silicon in both directions: building the structure of AI workloads into chips, and letting bottlenecks measured on real silicon guide the next algorithms.

**12 tape-outs** (6 as project lead) · **3 first-author ISSCC chips** · **2 ISSCC 2027 Session Highlights** · **HPCA 2026 Best Paper Nomination** · **TPC: ISCA'27, HPCA'27, DAC'26**

**I am looking for students to work with me on research or engineering.** Feel free to email me.


<div style="margin:0.4em 0 1.2em 0;padding:7px 16px;border:1px solid #f3d0d0;border-left:4px solid #b31b1b;border-radius:6px;background:#fff5f5;color:#a61b1b;font-weight:600;font-size:.9em;">I am on the job market for tenure-track faculty positions starting in Fall 2027!</div>


# 🧭 Research {#research-tracks}

Three application domains — **Physical AI** (3D/4D point clouds and robotics), **Large Models** (LLMs and diffusion), and **Brain–Computer Interfaces**, plus an emerging line on **Verifiable AI** (zero-knowledge proofs) — share one cross-stack co-design loop, built on **chip agents** that carry designs from idea to measured silicon.

<img src="images/research_overview.jpg?v=20261129g" alt="Research overview: Physical AI, Large Models, Brain-Computer Interfaces, and Verifiable AI, linked by cross-stack co-design, on a chip-agent foundation" width="92%">


# 🍀 Chip Gallery {#chip-gallery}

<img src="images/chips_platform.jpg?v=20261129" alt="Chip Gallery and Test Platforms" width="92%">


# 📝 Selected Publications {#publications}



<div class='paper-box'><div class='paper-box-image'><div><div class="badge" style="background-color:#c8102e;">ISSCC 2027</div><img src='images/ISSCC2027_Fornax.jpg' alt="Fornax ISSCC 2027" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Fornax: A 16nm 16-Die Diffusion Processor with Fractal Recursion and Bit-Plane Folding for 8K Edge Image Generation](https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf)

**<u>C. Zhou</u>**, Z. Guo, Z. Xu, E. Dai, Y. Zhong, G. Zhou, J. Zhang, J. Ku, H. Li, and Y. Chen.

*IEEE International Solid-State Circuits Conference (**<font color=red>ISSCC</font>**) Dig. Tech. Papers, Paper 34.6 (Accepted)* <span style="display:inline-block;background-color:#c8102e;color:#fff;font-weight:bold;font-size:.8em;padding:1px 8px;border-radius:3px;">★ Highlight Paper</span>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge" style="background-color:#c8102e;">ISSCC 2027</div><img src='images/ISSCC2027_LYRA.jpg' alt="LYRA ISSCC 2027" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LYRA: A 3.5nJ/Point Streaming 4D Point-Cloud Transformer Processor with Spatial Registration and Incremental Inference](https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf)

**<u>C. Zhou</u>**\*, Y. Ma\*, W. Luo, X. Wang, Z. Li, Z. Guo, Y. Jiang, Z. Guo, Z. Gao, Y. Lin, H. He, A. Li, Y. Fu, S. Qiu, C. Zhang, Y. He, G. Li, Y. Yang, and H. Jiao. (**\*Equal Contribution**)

*IEEE International Solid-State Circuits Conference (**<font color=red>ISSCC</font>**) Dig. Tech. Papers, Paper 34.2 (Accepted)* <span style="display:inline-block;background-color:#c8102e;color:#fff;font-weight:bold;font-size:.8em;padding:1px 8px;border-radius:3px;">★ Highlight Paper</span>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/ICLR2027_PyraQuant.png' alt="PyraQuant ICLR 2027" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[PyraQuant: Spatial Mixed-Precision Quantization for High-Resolution Diffusion Models](https://openreview.net/forum?id=dpcP5dlK9P)

Z. Xu\*, K. Fang\*, H. Ye, Y. Fu, Y. Zhong, J. Ku, Z. Guo, J. Luo, **<u>C. Zhou</u>#**, H. Li, and Y. Chen. (**\*Equal Contribution, #Corresponding Author**)

*International Conference on Learning Representations (**ICLR**) (Accepted)*

<details>
<summary>Abstract</summary>
High-resolution diffusion generation remains expensive because denoising cost grows rapidly with image resolution. Progressive generation reduces this cost by first generating at a low resolution and then progressively increasing the resolution, while existing diffusion quantization methods mainly allocate precision across layers, channels, or denoising steps without exploiting the stage-wise and spatial structure of this process. We find that progressive refinement exhibits two forms of non-uniformity: quantization tolerance varies across resolution stages, and refinement changes differ across spatial regions. Based on these observations, we propose PyraQuant, a training-free precision allocation framework for quantized progressive diffusion models. PyraQuant keeps the base quantizer at the lowest resolution. At each subsequent resolution transition, it assigns each region a precision according to how much it changes, carrying these decisions to the next resolution. The lower-precision configuration is derived directly from the original quantized representation without additional calibration or model copies, and regions requiring limited refinement reuse cached predictions. Experiments show that on FLUX.1-schnell with the SVDQuant W4A4 base quantizer, PyraQuant reduces effective precision from 4.48 to 2.00 bits while maintaining comparable generation quality, and achieves a 1.81× end-to-end speedup on UltraHR-eval4K.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge" style="background-color:#c8102e;">ISSCC 2025</div><img src='images/ISSCC_Nebula.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Nebula: A 28-nm 109.8 TOPS/W 3D PNN Accelerator Featuring Adaptive Partition, Multi-Skipping, and Block-Wise Aggregation](https://ieeexplore.ieee.org/document/10904703)

**<u>C. Zhou</u>**, T. Huang, Y. Ma, Y. Fu, X. Song, S. Qiu, J. Sun, M. Liu, G. Li, Y. He, Y. Yang, and H. Jiao.

*IEEE International Solid-State Circuits Conference (**<font color=red>ISSCC</font>**) Dig. Tech. Papers*

<details>
<summary>Abstract</summary>
Three-dimensional (3D) point clouds are increasingly deployed across various emerging fields, such as autonomous driving, robots, drones, and virtual reality (VR) [1]–[6]. Point-based point-cloud neural networks (PNNs) [3]–[6] have demonstrated superior performance in point-cloud analysis, compared to both sparse 3D convolution-based networks [7], [8] and graph-based convolutional neural networks [9], [10]. Due to the high computational complexity, low parallelism, and frequent irregular external memory accesses, deploying PNNs in hardware is a great challenge. PNN hardware accelerators have been developed [11]–[20]. However, three key challenges remain unsolved in these accelerators, as illustrated in Fig. 23.4.1. 1) The inherent farthest point sampling (FPS) features serial computation and suffers from quadratic growth in inference latency with rising point counts. The existing uniform block-wise FPS techniques [13], [21] fail to achieve a well-balanced block segmentation, due to a typically non-uniform point distribution. 2) A large amount of redundant operations exist for both discarded points (DPs) and retained points (RPs) in FPS. These operations exist in the sampling operations of RPs ① as well as grouping ② convolution ③, and aggregation ④ for DPs, introducing unnecessary energy and latency costs. 3) The irregular memory accesses in the aggregation operation cause significant latency penalties. Channel-wise aggregation in [11] relieves irregularity, yet is unsuitable for large-scale point clouds, as the external memory access of features and the neighbor index table (NIT) is quadratically increased due to the iterative loading of features or the NIT.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">HPCA 2026</div><img src='images/HPCA2026_FractalCloud.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FractalCloud: A Fractal-Inspired Architecture for Efficient Large-Scale Point Cloud Processing](https://ieeexplore.ieee.org/document/11408589)

Y. Fu, **<u>C. Zhou</u>#**, H. Ye, B. Duan, Q. Huang, C. Wei, C. Guo#, H. Li, and Y. Chen. (**#Corresponding Author**)

*IEEE International Symposium on High-Performance Computer Architecture (**HPCA**)*

<details>
<summary>Abstract</summary>
Three-dimensional (3D) point clouds are increasingly used in applications such as autonomous driving, robotics, and virtual reality (VR). Point-based neural networks (PNNs) have demonstrated strong performance in point cloud analysis, originally targeting small-scale inputs. However, as PNNs evolve to process large-scale point clouds with hundreds of thousands of points, all-to-all computation and global memory access in point cloud processing introduce substantial overhead, causing O(n2) computational complexity and memory traffic where n is the number of points. Existing accelerators, primarily optimized for small-scale workloads, overlook this challenge and scale poorly due to inefficient partitioning and non-parallel architectures. To address these issues, we propose FractalCloud, a fractal-inspired hardware architecture for efficient large-scale 3D point cloud processing. FractalCloud introduces two key optimizations: (1) a co-designed Fractal method for shape-aware and hardware-friendly partitioning, and (2) block-parallel point operations that decompose and parallelize all point operations. A dedicated hardware design with on-chip fractal and flexible parallelism further enables fully parallel processing within limited memory resources. Implemented in 28 nm technology as a chip layout with a core area of 1.5 mm2, FractalCloud achieves 21.7× speedup and 27× energy reduction over state-of-the-art accelerators while maintaining network accuracy, demonstrating its scalability and efficiency for PNN inference.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">DAC 2026</div><img src='images/DAC2026_FlashFPS.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FlashFPS: Efficient Farthest Point Sampling for Large-Scale Point Clouds via Pruning and Caching](https://dl.acm.org/doi/10.1145/3770743.3803907)

Y. Fu, H. Ye, C. Guo#, J. Zhang, Q. Wang, Y. Lin, **<u>C. Zhou</u>#**, H. Li, and Y. Chen. (**#Corresponding Author**)

*IEEE/ACM Design Automation Conference (**DAC**)*

<details>
<summary>Abstract</summary>
Point-based Neural Networks (PNNs) have become a key approach for point cloud processing. However, a core operation in these models, Farthest Point Sampling (FPS), often introduces significant inference latency, especially for large-scale processing. Despite existing CUDA- and hardware-level optimizations, FPS remains a major bottleneck due to exhaustive computations across multiple network layers in PNNs, which hinders scalability.Through systematic analysis, we identify three substantial redundancies in FPS, including unnecessary full-cloud computations, redundant late-stage iterations, and predictable inter-layer outputs that make later FPS computations avoidable. To address these, we propose FlashFPS, a hardware-agnostic, plug-and-play framework for FPS acceleration, composed of FPS-Prune and FPS-Cache. FPS-Prune introduces candidate pruning and iteration pruning to reduce redundant computations in FPS while preserving sampling quality, and FPS-Cache eliminates layer-wise redundancy via cache-and-reuse. Integrated into existing CUDA libraries and state-of-the-art PNN accelerators, FlashFPS achieves 5.16× speedup over the standard CUDA baseline on GPU and 2.69× on PNN accelerators, with negligible accuracy loss, enabling efficient and scalable PNN inference.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/ICLR2026_IncVGGT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[IncVGGT: Incremental VGGT for Memory-Bounded Long-Range 3D Reconstruction](https://openreview.net/pdf?id=CezA1eLa1Y)

K. Fang, **<u>C. Zhou</u>#**, Y. Fu, H. Li, and Y. Chen. (**#Corresponding Author**)

*International Conference on Learning Representations (**ICLR**)*

<details>
<summary>Abstract</summary>
We present IncVGGT, a training-free incremental variant of VGGT that makes transformer-based 3D reconstruction feasible for long sequences in real-world applications. Vanilla VGGT relies on dense global attention, which causes memory to grow quadratically and requires excessive computation, making it impractical for long-sequence scenarios. Even evolved streaming variants, such as StreamVGGT, still suffer from rapidly growing cache and latency. IncVGGT addresses these challenges from two orthogonal directions: (1) register and fuse overlapping frames into composite views, reducing duplicate tokens, and (2) history-side pruning retains only the top-
k most relevant/maximum slots together with the most recent one, bounding cache growth. This incremental and memory-efficient design minimizes computation and memory occupation across arbitrarily long sequences. Compared to StreamVGGT, IncVGGT sustains arbitrarily long sequences with large efficiency gains (e.g., on 500-frame sequences, 58.5x fewer operators, 9x lower memory, 25.7x less energy, and 4.9x faster inference) while maintaining comparable accuracy. More importantly, unlike existing baselines that directly run out of memory beyond 300 (VGGT)–500 (StreamVGGT) frames, IncVGGT continues to operate smoothly even on 10k-frame inputs under an 80GB GPU, showing that our design truly scales to ultra-long sequences without hitting memory limits. These results highlight IncVGGT’s potential for deployment in resource-constrained edge devices for long-range 3D scenarios.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/ZKPU_arXiv2026.png' alt="ZKPU" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ZKPU: Zero-Knowledge Processing Unit for Heterogeneous Workloads](https://arxiv.org/abs/2610.27530)

J. Ku, **<u>C. Zhou</u>**, J. Wu, S. Jeon, C. Guo, Y. Fu, B. Duan, D. Jeon, J. Rajendran, Y. Chen, and H. Li.

*arXiv preprint arXiv:2610.27530*

<details>
<summary>Abstract</summary>
Zero-knowledge proofs (ZKPs) have become a fundamental building block for privacy-preserving computation, blockchain systems, and verifiable machine learning. Modern ZKP protocols span two distinct families: curve-based protocols, which rely on large finite-field arithmetic, and hash-based protocols, which operate over native 64-bit fields. Existing hardware accelerators are specialized for one protocol family because they are built on operand-scanning Montgomery multiplication, resulting in fixed-width datapaths, poor utilization across heterogeneous operand widths, and limited scalability. This paper presents ZKPU, a Zero-Knowledge Processing Unit for heterogeneous ZKP workloads. ZKPU introduces a new compute paradigm by co-designing finely integrated product scanning (FIPS) Montgomery multiplication with a reconfigurable Twin Systolic Fabric (TSF), enabling modular multiplication at arbitrary widths in 64-bit increments. Combined with a fine-grained Deque buffer, on-chip twiddle-factor generator, and memory-efficient MSM preprocessing strategy, ZKPU provides a unified architecture for both curve-based and hash-based protocols. Evaluation using Groth16 and Plonky2 shows that ZKPU achieves up to 144× speedup for NTT, 13.6× for MSM, and approximately 7.2× end-to-end application speedup over state-of-the-art accelerators, while being the first architecture to efficiently support both protocol families on a single reconfigurable hardware platform.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IOT Journal 2023</div><img src='images/IOTJ.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Sagitta: An Energy-Efficient Sparse 3D-CNN Accelerator for Real-Time 3D Understanding.](https://ieeexplore.ieee.org/abstract/document/10224248/)

**<u>C. Zhou</u>**, M. Liu, S. Qiu, X. Cao, Y. Fu, Y. He, and H. Jiao.

*IEEE Internet of Things Journal (**IOT Journal**)*


<details>
<summary>Abstract</summary>
Three-dimensional (3D) understanding or inference has received increasing attention, where 3D convolutional neural networks (3D-CNNs) have demonstrated superior performance compared to two-dimensional CNNs (2D-CNNs), since 3D-CNNs learn features from all three dimensions. However, 3D-CNNs suffer from intensive computation and data movement. In this paper, Sagitta, an energy-efficient low-latency on-chip 3D-CNN accelerator, is proposed for edge devices. Locality and small differential value dropout are leveraged to increase the sparsity of activations. A full-zero-skipping convolutional microarchitecture is proposed to fully utilize the sparsity of weights and activations. A hierarchical load-balancing scheme is also introduced to increase the hardware utilization. Specialized architecture and computation flow are proposed to enhance the effectiveness of the proposed techniques. Fabricated in a 55-nm CMOS technology, Sagitta achieves 3.8 TOPS/W for C3D at a latency of 0.1 s and 4.5 TOPS/W for 3D U-Net at a latency of 0.9 s at 100 MHz and 0.91 V supply voltage. Compared to the state-of-the-art 3D-CNN and 2D-CNN accelerators, Sagitta enhances the energy efficiency by up to 379.6× and 11×, respectively.

</details>

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCAS-I 2026</div><img src='images/TCAS-I-CVR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A CMOS Voltage Reference Featuring a Tandem Differential Structure With Two-Stage Stacked Diode-Connected MOSFETs Core](https://ieeexplore.ieee.org/document/11301867)

Q. Zhou, Y. Liu, K. Zeng, X. Zhu, **<u>C. Zhou</u>#** and Q. Hua#. (**#Corresponding Author**)

*IEEE Transactions on Circuits and Systems I: Regular Papers (**TCAS-I**)*

<details>
<summary>Abstract</summary>
In this paper, A CMOS voltage reference (CVR) with two-stage self-biased stacked diode connected MOS transistors (SDMTs) which actively compensates for process, voltage, and temperature (PVT) variations via a tandem differential structure (TDS) is proposed. The SDMTs core biased by new pseudo cascode current mirror guarantees better suppression against supply change and generates two reference voltages. The TDS, composed of two tandem NMOS transistors, serves as an output stage, differentially processing these voltages and compensating the final reference against PVT variations. Thus, the deviation of final reference voltage from PVT change is largely reduced. The proposed CVR is fabricated in a 0.18- μ m CMOS process occupying a total area of 0.0048 mm2 . Measurement results from 7 chips demonstrate that the design can achieve an average temperature coefficient of 67 ppm/° C from −40° C to 140° C without trimming networks. Line sensitivity and power supply rejection ratio are 0.009 %/V with a supply range of 1.3V to 2.5 V and -83 dB at 100 Hz. 1% settling time only takes 0.28ms. The average reference voltage is 294 mV.

</details>

</div>
</div>


# 📚 Full Publication List {#full-list}

**<u>C. Zhou</u>**: me; #: Corresponding Author; \*: Equal Contribution

**Lead-Author (First or Corresponding Author)**

**[1]** <span style="display:inline-block;background:#c8102e;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISSCC 2027</span> **<u>C. Zhou</u>**, Z. Guo, Z. Xu, E. Dai, Y. Zhong, G. Zhou, J. Zhang, J. Ku, H. Li, and Y. Chen; [Fornax: A 16nm 16-Die Diffusion Processor with Fractal Recursion and Bit-Plane Folding for 8K Edge Image Generation](https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf). In IEEE International Solid-State Circuits Conference (ISSCC) Dig. Tech. Papers, Paper 34.6, 2027. (Accepted) <span style="display:inline-block;background-color:#c8102e;color:#fff;font-weight:bold;font-size:.8em;padding:1px 8px;border-radius:3px;">★ Highlight Paper</span>
{: style="margin-bottom:0.8em;"}

**[2]** <span style="display:inline-block;background:#c8102e;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISSCC 2027</span> **<u>C. Zhou</u>**\*, Y. Ma\*, W. Luo, X. Wang, Z. Li, Z. Guo, Y. Jiang, Z. Guo, Z. Gao, Y. Lin, H. He, A. Li, Y. Fu, S. Qiu, C. Zhang, Y. He, G. Li, Y. Yang, and H. Jiao; [LYRA: A 3.5nJ/Point Streaming 4D Point-Cloud Transformer Processor with Spatial Registration and Incremental Inference](https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf). In IEEE International Solid-State Circuits Conference (ISSCC) Dig. Tech. Papers, Paper 34.2, 2027. (Accepted) <span style="display:inline-block;background-color:#c8102e;color:#fff;font-weight:bold;font-size:.8em;padding:1px 8px;border-radius:3px;">★ Highlight Paper</span>
{: style="margin-bottom:0.8em;"}

**[3]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ICLR 2027</span> Z. Xu\*, K. Fang\*, H. Ye, Y. Fu, Y. Zhong, J. Ku, Z. Guo, J. Luo, **<u>C. Zhou</u>#**, H. Li, and Y. Chen; [PyraQuant: Spatial Mixed-Precision Quantization for High-Resolution Diffusion Models](https://openreview.net/forum?id=dpcP5dlK9P). In International Conference on Learning Representations (ICLR), 2027. (Accepted)
{: style="margin-bottom:0.8em;"}

**[4]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">DAC 2026</span> Y. Fu, H. Ye, C. Guo#, J. Zhang, Q. Wang, Y. Lin, **<u>C. Zhou</u>#**, H. Li, and Y. Chen; [FlashFPS: Efficient Farthest Point Sampling for Large-Scale Point Clouds via Pruning and Caching](https://dl.acm.org/doi/10.1145/3770743.3803907). In IEEE/ACM Design Automation Conference (DAC), 2026.
{: style="margin-bottom:0.8em;"}

**[5]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ICLR 2026</span> K. Fang, **<u>C. Zhou</u>#**, Y. Fu, H. Li, and Y. Chen; [IncVGGT: Incremental VGGT for Memory-Bounded Long-Range 3D Reconstruction](https://openreview.net/pdf?id=CezA1eLa1Y). In International Conference on Learning Representations (ICLR), 2026.
{: style="margin-bottom:0.8em;"}

**[6]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISCAS 2026</span> X. Zheng, Z. Guo, and **<u>C. Zhou</u>#**; [A Unified Function Processor with Integer Arithmetic Based on Piecewise Chebyshev Polynomial Approximation](https://ieeexplore.ieee.org/document/11562344). In IEEE International Symposium on Circuits and Systems (ISCAS), 2026.
{: style="margin-bottom:0.8em;"}

**[7]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">TCAS-I 2026</span> Q. Zhou, Y. Liu, K. Zeng, X. Zhu, **<u>C. Zhou</u>#** and Q. Hua#; [A CMOS Voltage Reference Featuring a Tandem Differential Structure With Two-Stage Stacked Diode-Connected MOSFETs Core](https://ieeexplore.ieee.org/document/11301867). In IEEE Transactions on Circuits and Systems I: Regular Papers (TCAS-I), 2026.
{: style="margin-bottom:0.8em;"}

**[8]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">HPCA 2026</span> Y. Fu, **<u>C. Zhou</u>#**, H. Ye, B. Duan, Q. Huang, C. Wei, C. Guo#, H. Li, and Y. Chen; [FractalCloud: A Fractal-Inspired Architecture for Efficient Large-Scale Point Cloud Processing](https://ieeexplore.ieee.org/document/11408589). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2026.
{: style="margin-bottom:0.8em;"}

**[9]** <span style="display:inline-block;background:#c8102e;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISSCC 2025</span> **<u>C. Zhou</u>**, T. Huang, Y. Ma, Y. Fu, X. Song, S. Qiu, J. Sun, M. Liu, G. Li, Y. He, Y. Yang, and H. Jiao; [Nebula: A 28-nm 109.8 TOPS/W 3D PNN Accelerator Featuring Adaptive Partition, Multi-Skipping, and Block-Wise Aggregation](https://ieeexplore.ieee.org/document/10904703). In IEEE International Solid-State Circuits Conference (ISSCC) Dig. Tech. Papers, 2025.
{: style="margin-bottom:0.8em;"}

**[10]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">arXiv 2025</span> H. Yang, X. Zhao, Y. Liu, Z. Zou, K. Lyu, **<u>C. Zhou</u>#**, Y. Zhu, and J. Hao; [Automating Hardware Design and Verification from Architectural Papers via a Neural-Symbolic Graph Framework](https://arxiv.org/abs/2511.06067). arXiv preprint arXiv:2511.06067, 2025.
{: style="margin-bottom:0.8em;"}

**[11]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">TCAS-II 2024</span> **<u>C. Zhou</u>**\*, Y. Fu\*, Y. Ma, E. Han, Y. He, and H. Jiao; [Adjustable Multi-Stream Block-Wise Farthest Point Sampling Acceleration in Point Cloud Analysis](https://ieeexplore.ieee.org/document/10430381). In IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II), 2024.
{: style="margin-bottom:0.8em;"}

**[12]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ICCAD 2023</span> **<u>C. Zhou</u>**, Y. Fu, M. Liu, S. Qiu, G. Li, Y. He, and H. Jiao; [An Energy-Efficient 3D Point Cloud Neural Network Accelerator With Efficient Filter Pruning, MLP Fusion, and Dual-Stream Sampling](https://ieeexplore.ieee.org/document/10323704). In IEEE/ACM International Conference On Computer Aided Design (ICCAD), 2023.
{: style="margin-bottom:0.8em;"}

**[13]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">IOT Journal 2023</span> **<u>C. Zhou</u>**, M. Liu, S. Qiu, X. Cao, Y. Fu, Y. He, and H. Jiao; [Sagitta: An Energy-Efficient Sparse 3D-CNN Accelerator for Real-Time 3D Understanding](https://ieeexplore.ieee.org/abstract/document/10224248/). In IEEE Internet of Things Journal (IOT Journal), 2023.
{: style="margin-bottom:0.8em;"}

**[14]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">DAC 2021</span> **<u>C. Zhou</u>**, M. Liu, S. Qiu, Y. He, and H. Jiao; [An Energy-Efficient Low-Latency 3D-CNN Accelerator Leveraging Temporal Locality, Full Zero-Skipping, and Hierarchical Load Balance](https://ieeexplore.ieee.org/document/9586299). In IEEE/ACM Design Automation Conference (DAC), 2021.
{: style="margin-bottom:0.8em;"}


**Co-Author**

**[15]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISCA 2026</span> B. Duan, C. Guo, C. Wei, H. Shan, Y. Fu, X. Chen, Y. Xu, Z. Zhang, **<u>C. Zhou</u>**, H. Li, and Y. Chen; [EVA: Accelerating LLM Decoding via an Efficient Vector Quantization Architecture](https://ieeexplore.ieee.org/document/11617907). In ACM International Symposium on Computer Architecture (ISCA), 2026.
{: style="margin-bottom:0.8em;"}

**[16]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">HPCA 2026</span> B. F. Morris III, T. Molom-Ochir, **<u>C. Zhou</u>**, Y. Chen, A. Jones, and H. Li; [NP-CAM: Efficient and Scalable DNA Classification using a NoC-Partitioned CAM Architecture](https://ieeexplore.ieee.org/document/11408550). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2026.
{: style="margin-bottom:0.8em;"}

**[17]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">HPCA 2026</span> C. Wei, C. Guo, J. Zhang, H. Shan, Y. Xu, Z. Zhang, Y. Liu, Q. Wang, **<u>C. Zhou</u>**, H. Li, and Y. Chen; [Focus: A Streaming Concentration Architecture for Efficient Vision-Language Models](https://ieeexplore.ieee.org/document/11408525). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2026. <span style="display:inline-block;background-color:#c8102e;color:#fff;font-weight:bold;font-size:.8em;padding:1px 8px;border-radius:3px;">★ Best Paper Nomination</span>
{: style="margin-bottom:0.8em;"}

**[18]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">JSSC 2026</span> S. Qiu, X. Song, X. Song, **<u>C. Zhou</u>**, X. Song, J. Yang, W. Wang, Y. Yang, and H. Jiao; [PANDA: A Reconfigurable Seizure Prediction and Detection Neural Network Accelerator for Epilepsy Monitoring](https://ieeexplore.ieee.org/document/11570998/). In IEEE Journal of Solid-State Circuits (JSSC), 2026.
{: style="margin-bottom:0.8em;"}

**[19]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">arXiv 2026</span> J. Ku, **<u>C. Zhou</u>**, J. Wu, S. Jeon, C. Guo, Y. Fu, B. Duan, D. Jeon, J. Rajendran, Y. Chen, and H. Li; [ZKPU: Zero-Knowledge Processing Unit for Heterogeneous Workloads](https://arxiv.org/abs/2610.27530). arXiv preprint arXiv:2610.27530, 2026.
{: style="margin-bottom:0.8em;"}

**[20]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">arXiv 2026</span> Y. Fu, C. Guo, Z. Shao, B. Duan, C. Wei, H. Shan, T. Jiang, H. Ye, J. Ku, **<u>C. Zhou</u>**, H. Li, and Y. Chen; [Phantom: Temporal Caching for Diffusion Models](https://arxiv.org/abs/2611.06019). arXiv preprint arXiv:2611.06019, 2026.
{: style="margin-bottom:0.8em;"}

**[21]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">arXiv 2026</span> J. Ku, G. Zhou, J. Wu, J. Zhang, H. Shan, **<u>C. Zhou</u>**, J. Rajendran, Y. Chen, and H. Li; [SRE: Accelerating Zero-Knowledge Proofs via Scalar Redundancy Elimination in Multi-Scalar Multiplication](https://arxiv.org/abs/2610.27452). arXiv preprint arXiv:2610.27452, 2026.
{: style="margin-bottom:0.8em;"}

**[22]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISCA 2025</span> F. Cheng, C. Guo, C. Wei, J. Zhang, **<u>C. Zhou</u>**, E. Hanson, J. Zhang, X. Liu, H. Li, and Y. Chen; [Ecco: Improving Memory Bandwidth and Capacity for LLMs via Entropy-Aware Cache Compression](https://dl.acm.org/doi/10.1145/3695053.3731024). In ACM International Symposium on Computer Architecture (ISCA), 2025.
{: style="margin-bottom:0.8em;"}

**[23]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">TIM 2025</span> S. Qiu, W. Wang, **<u>C. Zhou</u>**, X. Song, J. Yang, and H. Jiao; [A Two-Stage Prediction + Detection Framework for Real-Time Epileptic Seizure Monitoring](https://ieeexplore.ieee.org/document/10950403/). In IEEE Transactions on Instrumentation and Measurement (TIM), 2025.
{: style="margin-bottom:0.8em;"}

**[24]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">Symp. VLSI 2025</span> S. Qiu, X. Song, X. Song, **<u>C. Zhou</u>**, X. Song, J. Yang, W. Wang, Y. Yang, and H. Jiao; [PANDA: A 3.178 TOPS/W Reconfigurable Seizure Prediction ANd Detection Neural Network Accelerator for Epilepsy Monitoring](https://ieeexplore.ieee.org/document/11075036/). In IEEE Symposium on VLSI Technology and Circuits (Symp. VLSI), 2025.
{: style="margin-bottom:0.8em;"}

**[25]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">TBioCAS 2025</span> C. Zhang, Z. Huang, **<u>C. Zhou</u>**, A. Qie, and X. Wang; [An Energy-Efficient Configurable 1-D CNN-Based Multi-Lead ECG Classification Coprocessor for Wearable Cardiac Monitoring Devices](https://ieeexplore.ieee.org/abstract/document/10844856). In IEEE Transactions on Biomedical Circuits and Systems (TBioCAS), 2025.
{: style="margin-bottom:0.8em;"}

**[26]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">BSPC 2025</span> C. Xie, S. Qiu, **<u>C. Zhou</u>**, X. Song, J. Yang, J. Huang, W. Wang, and H. Jiao; [Automatic epileptic seizure detection with an ultra lightweight 3D-CNN model](https://www.sciencedirect.com/science/article/pii/S1746809425007712). In Biomedical Signal Processing and Control (BSPC), 2025.
{: style="margin-bottom:0.8em;"}

**[27]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">ISCAS 2024</span> C. Zhang, Z. Huang, Q. Cheng, **<u>C. Zhou</u>**, and X. Wang; [An Energy-Efficient Configurable Coprocessor Based on 1-D CNN for ECG Anomaly Detection](https://ieeexplore.ieee.org/abstract/document/10557838). In IEEE International Symposium on Circuits and Systems (ISCAS), 2024.
{: style="margin-bottom:0.8em;"}

**[28]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">TCSVT 2024</span> Y. Fu, **<u>C. Zhou</u>**, T. Huang, E. Han, Y. He, and H. Jiao; [SoftAct: A High-Precision Softmax Architecture for Transformers with Nonlinear Functions Support](https://ieeexplore.ieee.org/document/10495359/). In IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), 2024.
{: style="margin-bottom:0.8em;"}

**[29]** <span style="display:inline-block;background:#3b6fc4;color:#fff;font-family:Menlo,Consolas,monospace;font-size:.82em;padding:0 9px;border-radius:999px;line-height:1.6;">TCSVT 2023</span> M. Liu, **<u>C. Zhou</u>**, S. Qiu, Y. He, and H. Jiao; [CNN Accelerator at the Edge with Adaptive Zero Skipping and Sparsity-Driven Data Flow](https://ieeexplore.ieee.org/abstract/document/10122694/). In IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), 2023.
{: style="margin-bottom:0.8em;"}


# 👥 Research Mentoring {#mentoring}

<div style="columns: 2 300px; column-gap: 2em;" markdown="1">

- **Zhenhua Xu** (Master) — Efficient ML
- **Yibo Huang** (Undergrad) — IC Design
- **Chongxiang Zhao** (Undergrad) — IC Design
- **Yuntian Liu** (Master) — Arch & IC Design
- **Fengqi Yu** (Master) — IC Design
- **[Ziyi Guo](https://elana-ehsan.github.io/)** (Ph.D.) — IC Design
- **[Yunyang Lu](https://wihxlyy.github.io/)** (Master) — Arch & IC Design
- **Yiming Zhou** (Master) — IC Design
- **[Zhouzhuo Guo](https://zhouzhuoguo.github.io/)** (Ph.D.) — IC Design
- **Keyu Fang** (Ph.D.) — Efficient ML
- **Vito Wang** (Undergrad) — IC Design
- **[Endong Dai](https://endong-dai.github.io/)** (Master) — IC Design
- **Tai Yu** (Ph.D.) — IC Design
- **Junzhao Huang** (Master) — Efficient ML
- **[Yueyang Zhong](https://and-landy.github.io/)** (Undergrad) — Systems
- **[Haotian Chen](https://chanchanman2.github.io/)** (Master) — IC Design
- **Binglin Cheng** (Master) — IC Design
- **Ziqian Gao** (Master) — Systems
- **Kaiwen Tang** (Master) — IC Design
- **Chengyuan Zhang** (Undergrad) — IC Design
- **Xudong Zhuang** (Ph.D.) — IC Design
- **Ryan Dong** (Undergrad) — Math & Algorithms
- **Gowtham Balajikannan** (Undergrad) — IC Design

</div>

# 📖 Education {#education}
- *2018.09 - 2024.01*, Doctor of Philosophy in Microelectronics and Solid-State Electronics, Peking University, Beijing, China. Thesis Title: Research on On-Chip Neural Network Accelerators for 3D Understanding.
- *2014.09 - 2018.06*, Bachelor of Engineering in Microelectronics Science and Engineering, Sun Yat-sen University, Guangzhou, China.


# 🎖 Honors and Awards {#honors}
- 11/2026 ISSCC 2027 Session Highlight, two papers (*LYRA* and *Fornax*)
- 02/2026 Best Paper Nomination, *IEEE HPCA 2026*
- 12/2023 Leo KoGuan Scholarship (1/157, ¥20,000), *Peking University*                                                      
- 12/2023 Exceptional Award for Academic Innovation, *Peking University*                                                                                                                  
- 12/2022 Award for Scientific Research, *Peking University*                                                                                                                                  
- 05/2021 Best Presentation Award, *IEEE CASS Shanghai and Shenzhen Joint Workshop (SSJW 2021)*

# 👔 Academic Service {#service}
- **Technical Program Committee:**
  - ACM/IEEE International Symposium on Computer Architecture (**ISCA**) 2027
  - IEEE International Symposium on High-Performance Computer Architecture (**HPCA**) 2027
  - Design Automation Conference (**DAC**) 2026
- **Conference Reviewer:**
  - IEEE/CVF Conference on Computer Vision and Pattern Recognition (**CVPR**) 2027
  - International Conference on Learning Representations (**ICLR**) 2027
  - IEEE International Symposium on Circuits and Systems (**ISCAS**) 2027
  - IEEE International Symposium on Circuits and Systems (**ISCAS**) 2026
- **Journal Reviewer:**
  - IEEE Transactions on Very Large Scale Integration Systems (**TVLSI**)
  - IEEE Transactions on Circuits and Systems I: Regular Papers (**TCAS-I**)
  - IEEE Journal on Emerging and Selected Topics in Circuits and Systems (**JETCAS**)
  - IEEE Internet of Things Journal (**IoT-J**)
  - IEEE Journal of Biomedical and Health Informatics (**JBHI**)

<div style="width:36%; margin:0 auto;">
<script type="text/javascript" id="mapmyvisitors" src="//mapmyvisitors.com/map.js?d=_BR7QekQGZnFn3itv4-ySG-lm-FuV_MoJjqvcMQ5LXo&cl=ffffff&w=a"></script>
</div>

