# 香港/大湾区语义通信系统教授汇总

> 搜索标准：真正做语义通信编解码器/系统原型，且能"通信侧感知业务特征"
> 数据来源：OpenAlex API + 论文级机构过滤
> 生成日期：2026-04-19

---

## 重要发现

香港本地做"传统语义通信编解码器"的教授**极少**。经过论文级筛查，真正符合以下标准的教授仅有以下几位：

| 排名 | 教授 | 所在机构 | 核心方向 | 论文数 | 最高单篇引用 | 业务感知能力 |
|:---:|:---|:---|:---|:---:|:---:|:---:|
| 1 | **Hongyang Du** | HKU / 广东工业大学 | **任务导向语义通信 + 个性化显著性** | 2 | 148 | ★★★★★ |
| 2 | **Khaled B. Letaief** | HKU / HKUST | **深度语义通信系统 + Vision Transformer** | 3 | 224 | ★★★★☆ |
| 3 | **Kaibin Huang** | CUHK / HKU | **数字深度联合信源信道编码 (D²-JSCC)** | 1 | 24 | ★★★☆☆ |
| 4 | **Kaiming Shen** | CUHK (Shenzhen) | **语义安全通信** | 1 | 5 | ★★☆☆☆ |
| 5 | **Chuan Huang** | CUHK (Shenzhen) | **深度JSCC + 语义通信** | 1 | 24 | ★★☆☆☆ |
| 6 | **Dongshan Ye** | 中山大学 (广州) | **轻量级生成式JSCC** | 1 | 9 | ★★☆☆☆ |

---

## 一、Hongyang Du (HKU) — “任务导向语义通信的首选”

### 1.1 为什么他最匹配你的需求？

用户提出的需求是"编解码器 + 语义通信系统 + 通信侧感知业务特征"。**Hongyang Du 是唯一一位三个条件都满足的学者。**

### 1.2 代表论文详解

#### 论文一：Personalized Saliency in Task-Oriented Semantic Communications
- **年份：** 2022 | **引用：** 148（香港相关论文中引用最高）
- **发表场所：** IEEE Transactions on Communications
- **合作者：** Jiawen Kang (广东工业大学), Dusit Niyato (NTU, IEEE Fellow), Zehui Xiong (SUTD)
- **核心创新：**
  - 提出了 **"个性化显著性(Personalized Saliency)"** 概念
  - 传统语义通信对所有用户传输相同的语义特征，但不同用户的任务不同
  - 该论文让**通信系统根据每个用户的具体任务来选择传输哪些语义信息**
  - 以UAV图像感知驱动的智慧医疗为业务场景
- **与你需求的关联：**
  - ✅ 编解码器设计（深度学习驱动的语义编解码）
  - ✅ 任务导向（Task-Oriented）
  - ✅ **通信侧感知业务特征（个性化显著性 = 感知不同业务的不同需求）**

#### 论文二：Generative AI-Driven Semantic Communication Networks
- **年份：** 2024 | **引用：** 111
- **发表场所：** IEEE Communications Surveys & Tutorials
- **合作者：** Dusit Niyato (NTU), Muhammad Ali Imran (Glasgow)
- **核心内容：**
  - 系统性综述了**生成式AI驱动的语义通信网络**
  - 提出了架构、关键技术、应用场景
  - 涵盖了AIGC服务如何通过语义通信网络实现

### 1.3 与你的业务需求对应

| 你的需求 | Hongyang Du 的能力 | 证据 |
|---------|------------------|------|
| 编解码器设计 | ★★★★★ | 深度学习驱动的语义编解码器 |
| 任务导向/业务感知 | ★★★★★ | **Personalized Saliency**是核心创新 |
| 系统原型 | ★★★★☆ | 有UAV+智慧医疗的具体场景验证 |
| 产出活跃度 | ★★★★★ | 2022年至今持续高产出 |

---

## 二、Khaled B. Letaief (HKU/HKUST) — “语义通信系统的资深大牛”

### 2.1 为什么推荐？

虽然Khaled Letaief不是语义通信的"专家"，但他是香港高校中**与国内顶级语义通信团队（清华、上交）合作最深**的学者，而且有真正的系统级论文。

### 2.2 代表论文详解

#### 论文一：Task-Unaware Transmitter + Dynamic Data
- **年份：** 2022 | **引用：** 224
- **发表场所：** IEEE Journal on Selected Areas in Communications (JSAC)
- **合作者：** 上海交通大学 (Meixia Tao团队) + 华为加拿大
- **核心创新：**
  - 传统语义通信需要发送端和接收端共享背景知识，但实际中这很难做到
  - 该论文提出了 **"任务无关发送端(Task-Unaware Transmitter)"** 架构
  - 发送端**不需要知道接收端的具体任务**，只需传输通用语义特征
  - 接收端根据自己的动态任务选择性地使用语义信息
- **与你需求的关联：**
  - ✅ 这是一种**反向思考**：如果能设计"任务无关发送端"，那么也能设计"任务有关发送端"（即你需要的业务感知）
  - ✅ 高引用（JSAC顶刊）证明学术质量

#### 论文二：Robust Image Semantic Communication with Multi-Scale Vision Transformer
- **年份：** 2025 | **引用：** 23
- **发表场所：** IEEE Transactions on Wireless Communications
- **合作者：** 清华大学 (Zhijin Qin团队)
- **核心创新：**
  - 使用**多尺度Vision Transformer**实现图像语义通信系统
  - 采用对抗训练提高鲁棒性
  - 针对图像语义损伤问题进行优化

#### 论文三：Deep Conditional Generative Semantic Communication
- **年份：** 2024 | **引用：** 4
- **发表场所：** IEEE Wireless Communications Letters
- **合作者：** 清华大学 + 华为
- **核心创新：**
  - 将**条件生成模型**引入语义通信
  - 发送端传输条件信息，接收端基于条件生成语义内容

### 2.3 与你的业务需求对应

| 你的需求 | Khaled Letaief 的能力 | 证据 |
|---------|---------------------|------|
| 编解码器设计 | ★★★★☆ | ViT驱动的图像语义编码器 |
| 任务导向/业务感知 | ★★★☆☆ | Task-Unaware反向论证了对任务层的理解 |
| 合作资源 | ★★★★★ | 与清华、上交、华为的深度合作 |
| 学术质量 | ★★★★★ | IEEE Fellow, 顶刊JSAC/TWC |

---

## 三、Kaibin Huang / Chuan Huang (CUHK/HKU/Shenzhen) — “深度JSCC方向”

### 3.1 D²-JSCC: Digital Deep Joint Source-Channel Coding
- **年份：** 2025 | **引用：** 24
- **作者：** Jianhao Huang, Kai Yuan, **Kaibin Huang** (CUHK/HKU), **Chuan Huang** (CUHK Shenzhen)
- **发表场所：** IEEE Transactions on Wireless Communications
- **核心创新：**
  - 传统深度JSCC是**模拟(analog)**的，实际部署困难
  - D²-JSCC是**数字(digital)**的深度联合信源信道编码
  - 结合了传统数字通信的可靠性和深度学习的性能优势
  - 针对语义通信场景进行了优化
- **与你需求的关联：**
  - ✅ 真正的编解码器设计（深度联合信源信道编码）
  - ⚪ 业务感知能力较弱（更偏向信道编码而非任务导向）

---

## 四、大湾区其他候选（推荐度较低）

### 4.1 Kaiming Shen (CUHK Shenzhen)
- **方向：** 语义安全通信 (Semantic-Secure Communication)
- **论文：** [2023] Deep Learning Enabled Semantic-Secure Communication with Shuffling
- **评价：** 方向较小众，与"业务感知"关系不大

### 4.2 Dongshan Ye / Xijun Wang / Xiang Chen (中山大学)
- **方向：** 轻量级生成式JSCC
- **论文：** [2023] Lightweight Generative Joint Source-Channel Coding for Semantic Image Transmission
- **评价：** 在广州，距香港较近，但不在香港本地

---

## 五、横向对比与建议

### 5.1 三位核心候选人对比

| 维度 | Hongyang Du | Khaled Letaief | Kaibin/Chuan Huang |
|------|-------------|----------------|-------------------|
| **所在地** | HKU | HKU/HKUST | CUHK/HKU + CUHK(SZ) |
| **编解码器级设计** | ★★★★★ | ★★★★☆ | ★★★★★ |
| **任务导向/业务感知** | ★★★★★ | ★★★☆☆ | ★★☆☆☆ |
| **系统原型/实测** | ★★★☆☆ | ★★★☆☆ | ★★☆☆☆ |
| **学术质量** | ★★★☆☆ | ★★★★★ | ★★★☆☆ |
| **产出活跃度** | ★★★★★ | ★★★☆☆ | ★★☆☆☆ |
| **产业合作资源** | ★★★☆☆ | ★★★★★ | ★★★☆☆ |

### 5.2 根据你的具体需求的建议

#### 如果你的核心需求是 **"通信侧感知业务特征"**
- **唯一推荐：Hongyang Du**
  - 理由：他的"Personalized Saliency"就是"通信侧感知业务特征"的直接实现
  - 他让通信系统根据每个用户的任务来决定传输什么、不传什么
  - 这是全球范围内早期探索者之一

#### 如果你的核心需求是 **"稳妥、高质量的系统合作"**
- **推荐组合：Hongyang Du + Khaled Letaief**
  - Hongyang Du 提供任务导向的前沿算法和业务感知能力
  - Khaled Letaief 提供顶级学术背书、与清华/上交/华为的合作网络
  - 两人在HKU有可能已经有交集

#### 如果你的核心需求是 **"可落地的编解码器原型"**
- **推荐组合：Kaibin Huang + Chuan Huang (CUHK Shenzhen)**
  - D²-JSCC 是**数字化**的深度联合信源信道编码，比模拟JSCC更容易部署
  - Chuan Huang在CUHK Shenzhen，有实验室资源

---

## 六、重要补充

### 6.1 香港本地的语义通信"真空现象"

香港本地做传统语义通信（如DeepSC、JSCC、语义编码器/解码器）的教授非常少，原因包括：
1. 香港无线通信研究偏重"系统/网络层"，较少做"信源道编码"层面
2. 传统语义通信的领军人物在欧洲（如Wolfgang Kellerer、Petar Popovski）和国内（如清华、北邮、西电）
3. 香港的优势是"应用层面"和"系统层面"，而非"算法层面"

### 6.2 如何利用香港优势

如果公司的业务需求是"语义通信系统"，香港教授的最佳价值不是"算法原创"，而是：
1. **应用场景验证**：香港有丰富的智慧城市、智慧医疗、低空经济等实际场景
2. **系统级优化**：将语义通信与网络架构、资源管理、边缘计算结合
3. **大湾区协同**：香港教授与深圳、广州团队的合作非常便利

---

> **总结**
> 如果你的最核心需求是"通信侧感知业务特征"，香港唯一真正匹配的教授是 **Hongyang Du**。他的"Personalized Saliency in Task-Oriented Semantic Communications"就是为这个需求而生的。建议优先联系他，同时可以将 Khaled Letaief 作为战略合作伙伴（补充系统级能力和产业资源）。
