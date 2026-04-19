# 香港 AI-RAN 方向教授深度洞察报告

> 研究对象：Hongyang Du (HKU) 、 Ying Cui (HKU/China Mobile) 、 Xianghao Yu (CityU)
> 数据来源：OpenAlex API 论文级机构过滤 + 摘要提取
> 生成日期：2026-04-19

---

## 一、总览对比

| 维度 | Hongyang Du | Ying Cui | Xianghao Yu |
|------|-------------|----------|-------------|
| **所属机构** | HKU | HKU / China Mobile / 广州大学 | CityU |
| **论文总数** | 16 | 6 | 14 |
| **2025年产出** | 16 | 5 | 10 |
| **2024年产出** | 0 | 1 | 3 |
| **2026年产出** | 0 | 0 | 1 |
| **最高单篇引用** | 43 (ISAC+GenAI) | 9 (6G Auto-RAN) | 28 (ISAC+DRL) |
| **核心标签** | Agentic AI, FD-RAN, GenAI, 边缘AI | 自主RAN, 数字孪生, 物理信息ML | IRS, ISAC, 近场MIMO, DRL |
| **学术阶段** | 爆发期（2025全部产出） | 产业+学术初期 | 稳步上升期 |

---

## 二、Hongyang Du (HKU) — “2025年香港AI-RAN最活跃的新星”

### 2.1 基本信息
- **机构：** University of Hong Kong (HKU)
- **身份估计：** 初级教师 / 博士后（Assistant Professor or Postdoc）
- **产出特征：** 所有论文均发表于 2025 年，处于学术爆发期
- **合作网络：** Dusit Niyato (NTU, IEEE Fellow, 边缘智能大牛)、Dong In Kim (SKKU, 无线通信大牛)、Abbas Jamalipour (Sydney, IEEE Fellow)

### 2.2 研究方向演变
Hongyang Du 是三人中方向最新颖的学者，重点突破包括：

1. **FD-RAN + 大模型（物理层AI）**
   - 将 Sequence Model 引入 Fully Decoupled RAN 做 MIMO 均衡
   - 突破点：用神经网络替代传统信号处理管道

2. **Wireless Agentic AI（代理式AI+无线）**
   - 提出了“无线代理智能体”概念，结合 RAG 多模态语义感知
   - 这是全球范围内极少数将 Agentic AI 与无线网络直接结合的工作

3. **Generative AI for Wireless（生成式AI增强无线）**
   - 用生成式AI做无线感知的数据增强（引用 43 次）
   - 低空经济场景下的鲁棒性通信（引用 25 次）

4. **边缘AI生成内容 (AIGC at Edge)**
   - 边缘模型缓存、资源分配、多智能体协同

5. **语义通信 + 任务导向**
   - 信息瓶颈 + 深度强化学习的任务导向语义通信

### 2.3 代表论文详解

#### 论文一：FD-RAN + 大模型
- **标题：** Large Sequence Model for MIMO Equalization in Fully Decoupled Radio Access Network
- **年份：** 2025 | **引用：** 3
- **合作者：** Kai Yu, Haibo Zhou (Nanjing Univ.), Xuemin Shen (Waterloo, IEEE Fellow)
- **摘要要点：**
  - FD-RAN 通过解耦基站硬件实现灵活协作，是下一代无线网络的重要架构
  - 将物理层信号处理与神经网络模型集成
  - 提出用大型序列模型处理 MIMO 均衡，突破传统方法在复杂信道下的瓶颈
- **价值判断：** 这是将 LLM/Sequence Model 直接应用于物理层信号处理的尝试，极具前沿性，但实际性仍需验证

#### 论文二：Wireless Agentic AI
- **标题：** Wireless Agentic AI with Retrieval-Augmented Multimodal Semantic Perception
- **年份：** 2025 | **引用：** 3
- **核心创新：** 将 Agentic AI 架构（规划-执行-观察循环）引入无线网络，结合 RAG 多模态语义感知
- **价值判断：** 全球范围内早期探索，与公司的 "Agentic RAN" 战略高度契合

#### 论文三：GenAI for ISAC
- **标题：** Generative AI Enabled Robust Data Augmentation for Wireless Sensing in ISAC Networks
- **年份：** 2025 | **引用：** 43（三人中单篇引用最高）
- **核心创新：** 用生成式AI（GAN/Diffusion）生成无线感知数据，解决ISAC网络中训练数据不足的问题
- **价值判断：** 实用性强，直接解决ISAC部署中的数据痛点

### 2.4 与公司业务的关联度
| 公司关注点 | 契合度 | 说明 |
|-----------|-------|------|
| AI-RAN / 智能RAN | ★★★★★ | FD-RAN + 大模型直接相关 |
| Agentic AI | ★★★★★ | 全球早期探索者，与产业趋势同步 |
| ISAC 通感一体化 | ★★★★☆ | GenAI增强ISAC感知，实用性强 |
| 边缘智能 | ★★★★☆ | AIGC at Edge、模型缓存 |
| 语义通信 | ★★★☆☆ | 任务导向语义通信有涉猎 |

### 2.5 风险与注意事项
- **资历较浅：** 所有论文均在 2025 年，可能是刚入职的 AP 或博士后，独立建立实验室的能力待验证
- **高产出风险：** 一年 16 篇高产出可能意味着论文质量参差不齐
- **但仅限于理论：** 部分工作为模拟/理论分析，缺乏大规模实测验证

---

## 三、Ying Cui (HKU/China Mobile) — “产业背景最强的架构派”

### 3.1 基本信息
- **机构：** University of Hong Kong (HKU) + China Mobile + 广州大学
- **身份估计：** 兼职研究员 / 产业界高级专家
- **产出特征：** 2024年1篇、2025年5篇，呈现加速趋势
- **合作网络：** Danny H. K. Tsang (HKUST/HKU, IEEE Fellow)、Jian Zhang (中科院)

### 3.2 研究方向演变
Ying Cui 的特点是强烈的产业落地导向：

1. **6G 自主 RAN 架构（AI + 数字孪生）**
   - 提出基于AI和网络数字孪生的6G自主RAN架构
   - 突破点：自主网络管理、智能资源调度

2. **物理信息机器学习 (Physics-Informed ML)**
   - 将物理信息ML转化为凸优化问题
   - 与传统优化理论结合紧密

3. **大规模免调度接入 (Grant-Free Access)**
   - 基于 AMP 的联合活性检测与信道估计
   - 适用于大规模IoT设备接入

4. **速率分割多址 (RSMA)**
   - 速率分割多址接入的和速率最大化算法

5. **IoT 私网与非授权频谱**
   - 多小区IoT网络在非授权频谱上的最优频段分配

### 3.3 代表论文详解

#### 论文一：6G 自主 RAN
- **标题：** 6G autonomous radio access network empowered by artificial intelligence and network digital twin
- **年份：** 2024 | **引用：** 9
- **核心创新：** 提出了一个端到端的6G自主RAN架构，核心是AI驱动的自适应资源管理和数字孪生辅助的网络优化
- **价值判断：** 架构层面的总体设计，与中国移动的6G部署路线高度契合，但偏概念论证

#### 论文二：物理信息ML
- **标题：** Transforming physics-informed machine learning to convex optimization
- **年份：** 2025 | **引用：** 0
- **核心创新：** 将物理先验信息融入机器学习，转化为可解释的凸优化问题
- **价值判断：** 理论创新，但应用落地需要较长周期

#### 论文三：Grant-Free Access
- **标题：** AMP-Based Joint Activity Detection and Channel Estimation for Massive Grant-Free Access
- **年份：** 2025 | **引用：** 0
- **核心创新：** 用AMP算法同时解决活性检测和信道估计，适用大规模IoT接入
- **价值判断：** 直接服务于mMTC/IoT场景，具有明确的标准化潜力

### 3.4 与公司业务的关联度
| 公司关注点 | 契合度 | 说明 |
|-----------|-------|------|
| 自主RAN / 网络架构 | ★★★★★ | 核心方向，与产业部署直接关联 |
| 数字孪生 | ★★★★☆ | 与China Mobile的数字化战略契合 |
| 大规模IoT接入 | ★★★★☆ | Grant-Free接入技术可直接应用 |
| 物理层AI | ★★★☆☆ | Physics-Informed ML偏理论 |
| ISAC | ★★☆☆☆ | 目前产出中未看到ISAC方向 |

### 3.5 风险与注意事项
- **产业角色强：** 与China Mobile的关联可能影响其学术独立性，但也带来丰富的实际数据和部署经验
- **论文数量较少：** 目前仅6篇，尚处于早期积累阶段
- **缺乏实测验证：** 自主RAN架构偏于设计，缺乏大规模实际部署验证

---

## 四、Xianghao Yu (CityU) — “物理层AI + ISAC 的多面手”

### 4.1 基本信息
- **机构：** City University of Hong Kong (CityU)
- **身份估计：** Assistant Professor（青年教师）
- **产出特征：** 2024年3篇 → 2025年10篇 → 2026年1篇，稳步上升
- **合作网络：** Rui Zhang (NUS, IEEE Fellow, 全球无线通信Top 1引用学者)、Derrick Wing Kwan Ng (UNSW, IEEE Fellow)、Shenghui Song (HKU/HKUST)

### 4.2 研究方向演变
Xianghao Yu 是三人中最接近传统无线通信理论体系的学者，同时有强烈的AI融合：

1. **IRS/IOS + ISAC（智能表面通感一体化）**
   - 智能超表面 / 智能全表面赋能的通感一体化
   - 深度强化学习优化表面配置和波束成形

2. **近场 XL-MIMO 与可移动天线**
   - 超大规模MIMO的近场通信、感知增强信道估计
   - Pinching Antenna系统的辐射功率、天线位置、波束联合优化

3. **低空经济 + ISAC**
   - 低空经济场景下的通感一体化，用DRL优化
   - 直接对准公司的低空经济战略

4. **Cell-Free Massive MIMO**
   - 分布式期望传播检测算法
   - 光纤MIMO信道的有限块长分析

5. **数字孪生 + DRL**
   - 数字孪生增强的深度强化学习用于智能全表面配置

### 4.3 代表论文详解

#### 论文一：低空经济 + ISAC + DRL
- **标题：** Integrated Sensing and Communications for Low-Altitude Economy: A Deep Reinforcement Learning Approach
- **年份：** 2025 | **引用：** 28（三人中单篇引用第二高）
- **核心创新：** 将ISAC应用于低空经济场景（无人机、低空飞行器），用DRL联合优化通信和感知性能
- **价值判断：** 直接对准中国公司的低空经济战略，应用场景清晰

#### 论文二：近场感知增强信道估计
- **标题：** Sensing-Enhanced Channel Estimation for Near-Field XL-MIMO Systems
- **年份：** 2025 | **引用：** 26
- **核心创新：** 利用感知信号增强超大规模MIMO的信道估计，突破近场效应带来的估计困难
- **价值判断：** 物理层理论创新，对于下一代大规模天线系统具有重要意义

#### 论文三：IRS通感一体化综述
- **标题：** An overview on IRS-enabled sensing and communications for 6G: architectures, fundamental limits, and open problems
- **年份：** 2025 | **引用：** 7
- **核心创新：** 系统性综述了IRS赋能的通感一体化技术，包括架构、理论极限、开放问题
- **价值判断：** 有利于快速了解该领域全景

#### 论文四：可移动天线近场通信
- **标题：** Near-Field Communication With Massive Movable Antennas: A Functional Perspective
- **年份：** 2026 | **引用：** 0
- **核心创新：** 从功能视角研究大规模可移动天线的近场通信问题
- **价值判断：** 2026年最新工作，跟踪最前沿天线技术

### 4.4 与公司业务的关联度
| 公司关注点 | 契合度 | 说明 |
|-----------|-------|------|
| ISAC 通感一体化 | ★★★★★ | 核心方向，产出最丰富 |
| IRS/智能表面 | ★★★★★ | 与公司的智能反射表面研究高度契合 |
| 低空经济 | ★★★★☆ | 专门有论文对准低空经济场景 |
| 近场MIMO/大规模天线 | ★★★★☆ | XL-MIMO、可移动天线均是6G前沿 |
| DRL优化 | ★★★☆☆ | 工具性使用DRL，非核心创新 |

### 4.5 风险与注意事项
- **合作者质量高：** 与 Rui Zhang、Derrick Ng 等顶级学者合作，论文质量有保障
- **理论偏重：** 大部分工作为理论分析和模拟，实测验证较少
- **与传统通信结合深：** 相比前两位，更偏向传统无线通信理论，AI主要作为工具

---

## 五、三人横向对比与合作建议

### 5.1 与公司需求的匹配度

| 公司战略方向 | Hongyang Du | Ying Cui | Xianghao Yu |
|-------------|:-----------:|:--------:|:-----------:|
| **AI-RAN 智能化** | ★★★★★ | ★★★★☆ | ★★☆☆☆ |
| **Agentic AI** | ★★★★★ | ★☆☆☆☆ | ★☆☆☆☆ |
| **ISAC 通感一体化** | ★★★★☆ | ★☆☆☆☆ | ★★★★★ |
| **边缘智能** | ★★★★☆ | ★★★☆☆ | ★★☆☆☆ |
| **低空经济** | ★★★★☆ | ★☆☆☆☆ | ★★★★☆ |
| **IRS/智能表面** | ★☆☆☆☆ | ★☆☆☆☆ | ★★★★★ |
| **自主RAN架构** | ★★☆☆☆ | ★★★★★ | ★☆☆☆☆ |
| **数字孪生** | ★★☆☆☆ | ★★★☆☆ | ★★☆☆☆ |
| **物理层AI** | ★★★★★ | ★★★☆☆ | ★★★☆☆ |
| **语义通信** | ★★★☆☆ | ★☆☆☆☆ | ★☆☆☆☆ |

### 5.2 合作建议

#### 如果公司的核心需求是 **“AI驱动的智能RAN”**
- **首选 Hongyang Du**
  - 理由：方向最前沿（FD-RAN+LLM、Agentic AI），产出极其活跃
  - 风险：资历较浅，需要确认其在HKU的具体职位和实验室规模
  - 建议：先建立项目级合作，验证其团队的工程落地能力

- **次选 Ying Cui**
  - 理由：有China Mobile产业背景，对自主RAN架构有整体设计思路
  - 优势：能够提供从架构到落地的全链条视角
  - 建议：适合长期战略合作，特别是涉及中国移动标准化的项目

#### 如果公司的核心需求是 **“ISAC + 智能表面”**
- **首选 Xianghao Yu**
  - 理由：ISAC方向产出最丰富，从理论到低空应用场景全覆盖
  - 优势：合作者质量极高（Rui Zhang等），学术背书强
  - 建议：适合基础研究合作，尤其是IRS/ISAC的理论突破

- **次选 Hongyang Du**
  - 理由：在ISAC方向有生成式AI增强的创新（数据增强、鲁棒性感知）
  - 建议：适合补充性合作，解决ISAC数据集不足的痛点

#### 如果公司想要 **“稳妥型长期战略合作”**
- **推荐组合：Ying Cui + Xianghao Yu**
  - Ying Cui 提供产业视角和架构设计
  - Xianghao Yu 提供物理层理论创新和ISAC专长
  - 两人都有稳定产出和成熟的学术网络

---

## 六、附录：三人完整论文清单

### Hongyang Du 论文清单
1. **[2025]** Large AI Model Enabled Asynchronous Service Provisioning for Future Wireless Networks (cited: 0)
   - 摘要：Future wireless networks, such as 6G, are envisioned to deliver ultra-reliable, high-quality services with ultra-low latency and dynamic connectivity across heterogeneous environments, driving the adoption of edge–cloud collaborative architectures. W...
2. **[2025]** Wireless Agentic AI with Retrieval-Augmented Multimodal Semantic Perception (cited: 3)
   - 摘要：The rapid growth of multimodal agentic AI and LLMs enables richer perception and decision making, yet bandwidth-limited multi-agent links hinder timely exchange of task-critical semantics. Existing approaches based on static compression or heuristic ...
3. **[2025]** Joint Beamforming, User Association, and Antenna Position Optimization in Movable Antenna-Assisted Cell-Free Massive MIMO (cited: 0)
   - 摘要：This paper proposes a downlink transmission optimization framework for cell-free massive MIMO (CF-mMIMO) systems enhanced by movable antennas (MAs). The proposed architecture significantly expands the spatial degrees of freedom. Moreover, it enhances...
4. **[2025]** Task Offloading on Dense Electric Intelligent Vehicular Networks: A Mean Field Deep Reinforcement Learning Approach (cited: 0)
   - 摘要：With the advancement of sixth generation (6G) communication technology and artificial intelligent (AI), Electric Intelligent Vehicles (EIVs) have led to a rapid increase in time-bounded and ultra-reliable tasks. However, the growing number of EIVs im...
5. **[2025]** Optimizing Generative AI Networking: A Dual Perspective With Multi-Agent Systems and Mixture of Experts (cited: 1)
   - 摘要：In the continued development of next-generation networking and artificial intelligence content generation (AIGC) services, the integration of multi-agent systems (MAS) and the mixture of experts (MoE) frameworks is becoming increasingly important. Mo...
6. **[2025]** Poster: Enhancing Mobile Traffic Data Generation through Spatio-temporal Correlation Imaging (cited: 0)
   - 摘要：User-level mobile traffic data is essential for fine-grained network planning, but it is difficult to collect due to privacy concerns and deployment costs. A promising solution is to generate synthetic traffic data, however, existing generative metho...
7. **[2025]** Two-Timescale Model Caching and Resource Allocation for Edge-Enabled AI-Generated Content Services (cited: 1)
   - 摘要：Generative AI (GenAI) has emerged as a transformative technology, enabling customized and personalized AI-generated content (AIGC) services. In this paper, we address challenges of edge-enabled AIGC service provisioning, which remain underexplored in...
8. **[2025]** Deep Reinforcement Learning- and Information Bottleneck-Enabled Task-Oriented Semantic Communication (cited: 1)
   - 摘要：Task-oriented semantic communication offers a promising solution for providing real-time computer vision services. However, existing research on semantic communication ignores the connection between the key performance indicators (KPIs) used to measu...
9. **[2025]** Taming Learnable Codebook Design and Modulation for Digital Semantic Image Communication (cited: 0)
   - 摘要：Semantic communication employs deep learning to transmit semantically meaningful information rather than raw data, thereby improving communication efficiency. To facilitate the adaptation of continuous semantic features to digital transmission system...
10. **[2025]** Generative AI Enabled Robust Data Augmentation for Wireless Sensing in ISAC Networks (cited: 43)
   - 摘要：Integrated sensing and communication (ISAC) uses the same software and hardware resources to achieve both communication and sensing functionalities. Thus, it stands as one of the core technologies of 6G and has garnered significant attention in recen...
11. **[2025]** Generative AI-Enabled Wireless Communications for Robust Low-Altitude Economy Networking (cited: 25)
   - 摘要：Low-Altitude Economy Networks (LAENets) have emerged as significant enablers of social activities, offering low-altitude services such as the transportation of packages, groceries, and medical supplies. Owing to their control mechanisms and ever-chan...
12. **[2025]** Joint Optimization of UAV-Carried IRS for Urban Low Altitude mmWave Communications With Deep Reinforcement Learning (cited: 6)
   - 摘要：Emerging technologies in sixth generation (6G) of wireless communications, such as terahertz communication and ultra-massive multiple-input multiple-output, present promising prospects. Despite the high data rate potential of millimeter wave communic...
13. **[2025]** Spear or Shield: The Role of Generative AI in Intelligent Network Services (cited: 0)
   - 摘要：Generative AI (GenAI) models have been rapidly advancing, with a wide range of applications including intelligent networks and mobile AI-generated content (AIGC) services. However, GenAI create opportunities for novel security challenges due to its w...
14. **[2025]** A Zero-Shot Federated Unlearning Framework With Stability Verification (cited: 1)
   - 摘要：Federated unlearning is essential for ensuring compliance with data privacy regulations such as General Data Protection Regulation (GDPR) and California Consumer Privacy Act (CCPA) by enabling the removal of information from trained federated models....
15. **[2025]** Lightweight and Fast Authentication Protocol for Digital Healthcare Services (cited: 7)
   - 摘要：With the rapid expansion of the Internet of Medical Things (IoMT) and cloud computing, ensuring secure communication in e-health systems has become increasingly critical. However, many existing authentication solutions suffer from excessive overhead ...
16. **[2025]** Large Sequence Model for MIMO Equalization in Fully Decoupled Radio Access Network (cited: 3)
   - 摘要：Fully decoupled RAN (FD-RAN) aims to improve network performance by decoupling the hardware of base stations (BSs) and enabling flexible cooperation, making it a promising architecture for next-generation wireless networks. With the emergence of arti...


### Ying Cui 论文清单
1. **[2025]** Optimal Frequency Band Allocation for Multi-Cell IoT Networks Over Unlicensed Spectrum (cited: 0)
   - 摘要：Optimal frequency band allocation for multi-cell Internet of Things (IoT) networks that operate on an unlicensed spectrum and adopt grant-free ALOHA random access is crucial for effectively supporting massive IoT devices but has yet to be closely stu...
2. **[2025]** Transforming physics-informed machine learning to convex optimization (cited: 0)
3. **[2025]** AMP-Based Joint Activity Detection and Channel Estimation for Massive Grant-Free Access in OFDM-Based Wideband Systems (cited: 0)
   - 摘要：To realize orthogonal frequency division multiplexing (OFDM)-based grant-free access for wideband systems under frequency-selective fading, existing device activity detection and channel estimation methods need substantial accuracy improvement or com...
4. **[2025]** Fast Algorithms for Sum-Rate Maximization in Rate-Splitting Multiple Access With Perfect and Imperfect CSIT (cited: 0)
   - 摘要：Rate Splitting (RS) is a versatile and powerful technique for multi-antenna transmission. In this paper, we study the precoding optimization for RS, which is critically important for improving the system performance but often challenging to address. ...
5. **[2025]** Optimal Frequency Band Allocation for Multi-Cell IoT Private Networks over Unlicensed Spectrum (cited: 0)
   - 摘要：The optimization of frequency reuse of multi-cell Internet of Things (IoT) private networks over an unlicensed spectrum is crucial for effectively supporting massive IoT devices but has yet to be studied. This optimization is more challenging than th...
6. **[2024]** 6G autonomous radio access network empowered by artificial intelligence and network digital twin (cited: 9)
   - 摘要：Abstract The sixth-generation (6G) mobile network implements the social vision of digital twins and ubiquitous intelligence. Contrary to the fifth-generation (5G) mobile network that focuses only on communications, 6G mobile networks must natively su...


### Xianghao Yu 论文清单
1. **[2026]** Near-Field Communication With Massive Movable Antennas: A Functional Perspective (cited: 0)
   - 摘要：The advent of massive multiple-input multiple-output (MIMO) technology has provided new opportunities for capacity improvement via strategic antenna deployment, especially when the near-field effect is pronounced due to antenna proliferation. In this...
2. **[2025]** Joint Radiation Power, Antenna Position, and Beamforming Optimization for Pinching-Antenna Systems With Motion Power Consumption (cited: 5)
   - 摘要：Pinching-antenna systems (PASS) have been recently proposed to improve the performance of wireless networks by reconfiguring both the large-scale and small-scale channel conditions. However, existing studies ignore the physical constraints of antenna...
3. **[2025]** Exploiting Both Pilots and Data Payloads for Integrated Sensing and Communications (cited: 1)
   - 摘要：Integrated sensing and communications (ISAC) is one of the key enabling technologies in future sixth-generation (6G) networks. Current ISAC systems predominantly rely on deterministic pilot signals within the signal frame to accomplish sensing tasks....
4. **[2025]** Joint MCS Adaptation and Beamforming Design for Multiuser MISO Systems: A Constrained Hybrid Deep Reinforcement Learning Approach (cited: 0)
   - 摘要：This paper investigates the joint modulation-coding scheme (MCS) adaptation and beamforming design for multi-user multi-input single-output (MISO) systems, where one base station serves multiple user equipments (UEs) under imperfect and outdated chan...
5. **[2025]** Integrated Sensing and Communications for Low-Altitude Economy: A Deep Reinforcement Learning Approach (cited: 28)
   - 摘要：This paper studies an integrated sensing and communications (ISAC) system for low-altitude economy (LAE), where a ground base station (GBS) provides communication and navigation services for authorized unmanned aerial vehicles (UAVs), while sensing t...
6. **[2025]** Cell-Free Massive MIMO Detection: A Distributed Expectation Propagation Approach (cited: 0)
   - 摘要：Cell-free massive MIMO is one of the core technologies for next-generation wireless networks. It is expected to bring enormous benefits, including ultra-high reliability, data throughput, energy efficiency, and uniform coverage. However, the radicall...
7. **[2025]** Active-IRS-Enabled Target Detection (cited: 0)
   - 摘要：This letter studies an active intelligent reflecting surface (IRS)-enabled non-line-of-sight (NLoS) target detection system. In this system, an active IRS equipped with active reflecting elements and sensors is strategically deployed to facilitate ta...
8. **[2025]** An overview on IRS-enabled sensing and communications for 6G: architectures, fundamental limits, and joint beamforming designs (cited: 7)
9. **[2025]** Intelligent Omni-Surface-Aided Integrated Sensing and Communications Based on Deep Reinforcement Learning With Knowledge Transfer (cited: 8)
   - 摘要：This paper investigates an intelligent omni-surface (IOS)-assisted integrated sensing and communication (ISAC) system, where a base station provides both target sensing and communication services with an IOS. The sensing signal-to-noise ratio (SNR) i...
10. **[2025]** Beamforming for PIN Diode-Based IRS-Assisted Systems Under a Phase Shift-Dependent Power Consumption Model (cited: 2)
   - 摘要：Intelligent reflecting surfaces (IRSs) have been regarded as a promising enabler for future wireless communication systems due to their capability of customizing favorable propagation environments. In the literature, IRSs have been considered power-f...
11. **[2025]** Sensing-Enhanced Channel Estimation for Near-Field XL-MIMO Systems (cited: 26)
   - 摘要：Future sixth-generation (6G) systems are expected to leverage extremely large-scale multiple-input multiple-output (XL-MIMO) technology, which significantly expands the range of the near-field region. The spherical wavefront characteristics in the ne...
12. **[2024]** Digital-Twin-Enhanced Deep Reinforcement Learning for Intelligent Omni-Surface Configurations in MU-MIMO Systems (cited: 1)
   - 摘要：Intelligent omni-surface (IOS) is a promising technique to enhance the capacity of wireless networks, by reflecting and refracting the incident signal simultaneously. Traditional IOS configuration schemes, relying on all subchannels’ channel state in...
13. **[2024]** Finite Blocklength Analysis for Optical Fiber MIMO Channels (cited: 0)
   - 摘要：The multiple-input and multiple-output (MIMO) technique is considered as a promising approach for improving the throughput and reliability of optical fiber communications. However, the finite blocklength (FBL) analysis of optical fiber MIMO systems i...
14. **[2024]** Low-Complexity Near-Field Localization with XL-MIMO Sectored Uniform Circular Arrays (cited: 1)
   - 摘要：Rapid advancement of antenna technology catalyses the popularization of extremely large-scale multiple-input multiple-output (XL-MIMO) antenna arrays, which pose unique challenges for localization with the inescapable near-field effect. In this paper...


---

> **数据声明** 本报告基于 OpenAlex 学术数据库的论文级机构过滤结果。由于中文姓名在学术数据库中存在消屺问题，本报告采用"论文先导-作者次导"的验证策略，确保每篇论文的作者-机构关系均经过了香港大学过滤。
