# Kaibin Huang 团队——目标导向通信与边缘智能成果总结

> 研究对象：Kaibin Huang (CUHK/HKU) 及其核心合作者 (Guanqiao Qu, Xianhao Chen, Zheng Lin, Yuanwei Liu)
> 数据来源：OpenAlex API 论文级机构过滤 + 学术背景知识
> 生成日期：2026-04-19

---

## 重要说明：概念区分

在开始总结之前，需要先区分三个密切相关但不完全相同的概念：

| 概念 | 英文 | 核心内涵 | Kaibin 团队是否涉猎 |
|------|------|---------|----------------|
| **传统语义通信** | Semantic Communication (Classic) | 用神经网络学习语义编码器/解码器，传输"意义"而非原始数据 | ⚪ 非核心 |
| **任务导向通信** | Task-Oriented Communication | 只传输完成任务所需的信息，不传冗余数据 | 🔴 核心方向 |
| **目标导向通信** | Goal-Oriented Communication | 从信息论角度研究"为什么目标而传输"的容量和极限 | 🔴 核心方向 |

> **Kaibin Huang 团队的核心贡献不在于"传统语义编码器"，而在于"任务/目标导向的信息传输理论与系统"。**

---

## 一、团队核心成果概览

Kaibin Huang 团队（CUHK/HKU）在"目标导向通信与边缘智能"方向的核心论文与框架：

| 序号 | 论文标题 | 年份 | 引用 | 核心贡献 |
|:---:|:---|:---:|:---:|:---|
| 1 | **Capacity of Remote Classification Over Wireless Channels** | 2021 | 4 | 首次从信息论角度分析无线信道上远程分类任务的容量极限 |
| 2 | **Data-Importance Aware Radio Resource Management for Edge Machine Learning** | 2019 | 26 | 提出"数据重要性"导向的边缘无线资源管理 |
| 3 | **Timely and Massive Communication in 6G: Pragmatics, Learning, and Inference** | 2023 | 待补 | 将语用学(Pragmatics)引入无线通信设计，连接语义层与物理层 |
| 4 | **Data Sourcing Random Access Using Semantic Queries for Massive IoT** | 2025 | 0 | 用"语义查询"代替传统随机接入，提高IoT数据获取效率 |
| 5 | **Split Learning in 6G Edge Networks** | 2024 | 78 | Split Learning 框架将AI模型分割在终端和边缘之间协作训练 |
| 6 | **Mobile Edge Generation-Enabled Digital Twin** | 2024 | 9 | 将生成式AI推到边缘，实现分布式数字孪生 |

---

## 二、任务/目标导向通信方向详解

### 2.1 论文一：无线信道上远程分类的容量
- **标题：** Capacity of Remote Classification Over Wireless Channels
- **年份：** 2021 | **引用：** 4
- **发表场所：** IEEE Transactions on Wireless Communications
- **核心问题：**
  - 传统通信理论关注"传输多少比特"，但在边缘AI场景中，终端只关心"分类结果是否正确"而非原始数据
  - 这篇论文首次从信息论角度，建立了无线信道上远程分类任务的容量模型
- **与传统语义通信的关系：**
  - 传统语义通信研究"如何编码意义"，这篇论文研究"为什么目标而传输"——更接近任务层面
  - 可视为 **Goal-Oriented Communication** 的先驱工作

### 2.2 论文二：数据重要性感知的边缘资源管理
- **标题：** Data-Importance Aware Radio Resource Management for Edge Machine Learning
- **年份：** 2019 | **引用：** 26
- **发表场所：** IEEE Transactions on Mobile Computing
- **核心创新：**
  - 传统资源管理对待所有数据"一视同仁"，但实际上不同数据对模型训练的贡献不同
  - 提出**数据重要性指标**，优先传输"对模型最有价值"的数据
  - 将资源管理从"通道层"提升到"任务层"
- **与传统语义通信的关系：**
  - 不直接研究语义编码，但核心思想相通：**只传输有用信息**
  - 是 **Task-Oriented Communication** 在资源管理层面的早期实现

### 2.3 论文三：6G中的语用学与大规模通信
- **标题：** Timely and Massive Communication in 6G: Pragmatics, Learning, and Inference
- **年份：** 2023
- **核心创新：**
  - 将**语用学(Pragmatics)**——研究"语言在具体使用中的意义"——引入无线通信设计
  - 提出在6G中，通信不应只关注传输率，而应关注"信息如何服务下游学习与推理"
  - 连接了**语义层(Pragmatics)**和**物理层(Wireless)**
- **与传统语义通信的关系：**
  - Pragmatics 是语义学的三大分支之一（与 Syntax、Semantics 并列）
  - 这篇论文将其应用于无线系统设计，是**语义层与通信系统交叉**的范例

### 2.4 论文四：基于语义查询的随机接入
- **标题：** Data Sourcing Random Access Using Semantic Queries for Massive IoT Scenarios
- **年份：** 2025 | **引用：** 0
- **核心创新：**
  - 传统IoT随机接入基于"设备ID"或"时间槽"，但这些信息对下游任务可能无用
  - 提出用**语义查询**（如“有没有温度数据？"”有没有视频流？"）替代传统接入
  - 接入网络根据"数据的意义"而非"设备的身份"来调度
- **与传统语义通信的关系：**
  - 这是 Kaibin 团队**最接近传统语义通信**的工作
  - 但重点不在"编码解码"，而在"基于语义的网络协议设计"

---

## 三、边缘智能方向详解（与语义通信密切相关）

### 3.1 Split Learning in 6G Edge Networks
- **年份：** 2024 | **引用：** 78（团队最高引用）
- **团队：** Guanqiao Qu, Zheng Lin, **Kaibin Huang**, Xianhao Chen
- **核心贡献：**
  - 将深度学习模型分割在终端和边缘之间，终端运行前几层，边缘服务器运行后几层
  - 解决了联邦学习中终端计算能力不足、通信开销大的矛盾
  - 与语义通信的联系：Split Learning 可视为"任务导向的模型协作"，只传输中间特征而非原始数据

### 3.2 Mobile Edge Generation-Enabled Digital Twin
- **年份：** 2024 | **引用：** 9
- **团队：** Yuanwei Liu, **Kaibin Huang**
- **核心贡献：**
  - 将生成式AI（如Diffusion模型）部署到边缘网络，实现实时数字孪生
  - 提出MEG-DT架构，分散化GAI模型到边缘设备
  - 与语义通信的联系：生成式AI可以"生成"任务所需的数据，而非"传输"原始数据

---

## 四、团队成员与合作关系

```
Kaibin Huang (CUHK/HKU)
    |
    +-- Guanqiao Qu (HKU) --- Split Learning, Edge AI
    |       ↓
    +-- Xianhao Chen (HKU) --- Split Learning, ISAC+Edge AI
    |       ↓
    +-- Zheng Lin (HKU) --- Split Learning, Edge Networks
    |       ↓
    +-- Yuanwei Liu (CUHK/HKU) --- Mobile Edge Generation, ISAC
```

- **Guanqiao Qu**：高产出合作者（12篇论文），专注Split Learning与边缘智能
- **Xianhao Chen**：13篇论文，专注Split Learning与ISAC+边缘AI融合
- **Zheng Lin**：5篇论文，专注Split Learning框架设计
- **Yuanwei Liu**：与Kaibin合作Mobile Edge Generation和ISAC

---

## 五、与公司业务的关联分析

### 5.1 如何理解 Kaibin 团队的"语义通信"

Kaibin 团队的工作与公司语义通信业务的关联，需要从**两个层次**理解：

| 层次 | 传统语义通信研究 | Kaibin 团队的工作 | 对公司的价值 |
|------|----------------|---------------|-----------|
| **算法层** | 语义编码器/解码器设计 | 直接涉猎少 | ⚪ 不是核心 |
| **系统层** | 端到端系统优化 | **Goal-Oriented Resource Management** | 🔴 高价值 |
| **理论层** | 容量分析 | **Remote Classification Capacity** | 🔴 基础理论 |
| **协议层** | 信源道编码 | **Semantic Query Random Access** | 🔴 创新协议 |

### 5.2 具体价值点

1. **任务导向的资源管理**
   - 公司的语义通信系统不仅需要算法，还需要**根据任务重要性调度无线资源**
   - Kaibin 团队的“Data-Importance Aware RRM”直接提供了理论工具

2. **Split Learning 框架**
   - 语义编码器/解码器的训练需要**端边协作**
   - Split Learning 是实现这一协作的关键技术
   - 团队论文（78引用）是该领域最高引用之一

3. **Goal-Oriented 容量理论**
   - 为公司设计语义通信系统的性能边界提供理论基础
   - 特别是对于"只传输分类结果"的场景（如视频监控、工业检测）

4. **边缘生成式AI (MEG)**
   - 未来边缘设备可能不传输数据，而是**生成**任务所需的内容
   - 这是语义通信的"终极形态"——不再需要传输，直接本地生成

---

## 六、小结：香港语义通信生态

### 6.1 香港的"传统语义通信"现状

如果严格定义"传统语义通信"（即深度学习语义编码器/解码器的设计与优化），**香港目前没有持续高产出的团队**：

- Qunsong Zeng、Dingzhu Wen、Zezhong Zhang、Xu Chen 等人是 2021 年经典综述 *"What is Semantic Communication?"* 的作者
- 但这些人在 2021 年之后没有在香港继续发表语义通信方向的论文
- 可能原因：已离开香港、转向其他方向、或从事产业界工作

### 6.2 Kaibin 团队的独特定位

Kaibin 团队的独特价值在于：**他们不做"语义编码器"，而做"语义系统"。**

| 维度 | 传统语义通信团队 | Kaibin 团队 |
|------|----------------|-----------|
| 核心问题 | 如何编码/解码语义 | 如何根据目标调度资源 |
| 关注层次 | 算法/信源道 | 系统/资源管理/协议 |
| 与AI-RAN关联 | 较弱 | **强**（边缘推理、Split Learning） |
| 产业落地性 | 低 | 高（资源管理可直接应用） |

### 6.3 建议

如果公司的语义通信业务需要：
- **纯算法层面的语义编码器设计** → Kaibin 团队**不是最佳选择**
- **系统层面的资源调度、端边协作、Split Learning** → Kaibin 团队**是香港最佳选择之一**
- **理论层面的容量分析、性能边界** → Kaibin 团队**具有先发优势**

---

> **补充说明**
> 本报告中"传统语义通信"指的是基于深度学习的语义编码器/解码器系统（如 DeepSC、JSCC 等）。Kaibin 团队的工作属于更广义的"目标导向通信"范畴，两者有交集但不完全重叠。如需了解传统语义通信团队，建议查看欧洲或国内团队（如 Munich Tech、Southeast Univ. 等）。
