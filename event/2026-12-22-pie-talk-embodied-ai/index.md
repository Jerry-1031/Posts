---
title: "Pie Talk：为什么机器人有了自己的 ChatGPT？"
layout: event
series: pie-talk
episode: 4
cover: ./cover.webp
date: "2026-12-22"
start: "2026-12-22T20:00:00+08:00"
end: "2026-12-22T20:40:00+08:00"
duration: continuous
place: 上海科技大学信息学院 SIST 1A-200
slides: ./slides.md
video: https://public.garage.services.geekpie.club/pie-talk/2026-12-22-embodied-ai/recording.mp4
captions: ./subtitles.zh.vtt
summary: GeekPie Pie Talk 第四期技术分享，由谢思远（@SimonXie2004）主讲，从「ChatGPT Moment」出发拆解机器人学习的 Task / Model / Data 与规模差距，并沿着研究者信念演进梳理 Diffusion Policy、VLA、WAM、RUA 与仿真/多任务数据路线。
guest:
  - SimonXie2004/谢思远 · 主讲
  - ShanghaitechGeekPie/主办
tags:
  - Pie Talk
  - Robotics
  - Embodied AI
  - VLA
  - World Model
  - Robot Learning
draft: false
---

**Pie Talk EP.04** 于 2026 年 12 月 22 日在上海科技大学信息学院 **SIST 1A-200** 举行，由 **谢思远**（[@SimonXie2004](https://github.com/SimonXie2004)）主讲（可[下载 PDF 版课件](./slides.pdf)，55 页 / 1.7 MB）。

## 分享概览

2022 年之前，翻译找 Google Translate、下棋用 AlphaGo、解积分靠 Wolfram Alpha，几乎是一个模型只做一件事；ChatGPT 之后，人们习惯把各种问题直接交给同一个通用基座模型。本次分享将这一节点称为 **ChatGPT Moment**：单一通用模型用自然语言指令解决跨任务需求。

回到具身智能与机器人控制，目前大多数落地场景依然依赖逐任务采集数据做后训练——例如厂里部署拧螺丝机器人，换个桌面或光照，成功率就可能明显下滑（恰巧就在本次分享写稿前，`skydive / GPT-Ada` 发布并主打“无需后训练”，也直接成了演讲封面副题的一段小插曲）。本次分享不逐一深抠某篇论文细节，而是以研究者 **Belief（相信什么有效）** 为主线，串起 **Model** 与 **Data** 两条技术演进路线。

### 1. 从编程到学习：机器人问题的形式化

- **仿真入门例子**：如 MIT 6.4210 课上的桌面方块抓取（Pick and Place），由于仿真环境直接给出物体精确位姿，十几行硬编码就能完成；但在真实开放场景下，硬编码无法迁移到新物体或新动作。
- **形式化定义**：给定当前图像观测 `o`、本体关节/夹爪状态 `s` 与任务语言描述 `l`，决策下一步动作 `a`；从手写规则 `a = f(o, s, l)` 转向用神经网络拟合条件分布 `a ~ p(a | o, s, l)`。
- **两种基础训练范式**：**模仿学习（Behavior Cloning）** 通过采集人类示范轨迹做有监督拟合；**强化学习（RL）** 让策略在环境中试错交互并接收奖励信号优化，二者最终产出同一个策略网络 `π_θ`。
- **核心矛盾**：采集到的数据集永远有限，而跨构型机械臂（从桌面小臂到重达数吨的工业臂）与真实物理场景的组合近乎无限，必须解决 **泛化（Generalization）** 问题。

![什么是机器人问题：给定 Observation、State 与 Language，决定下一步的 Action](./scene-robot-problem.webp)

### 2. 机器人离自己的“ChatGPT Moment”还有多远？

把任何学习系统拆解为 **Task + Model + Data**：ChatGPT 是 Next Token Prediction + VLM + 海量图文对，机器人则对应为 `Next Action (Chunk) Prediction + VLA + Image-Text-Action 三元组`。形式上二者已高度一致，真正的差距在于量级：以估算在 **10T** 参数与百万小时音视频上预训练的前沿大模型对比，代表性 VLA 基线 **π0.5**（Physical Intelligence，2025）仅约 **3B（0.003T）** 参数、预训练机器人数据约 **1 万小时**，模型与数据分别差出两到三个数量级，因此通用化必然同时依赖 **更好的模型** 与 **更大的数据集**。

![Robots vs. ChatGPT：模型参数量与预训练数据规模对比](./scene-gap.webp)

### 3. Model 路线：从模仿、理解到预测与推理

将各类架构放在统一的 `Encoder → Backbone → Decoder` 骨架下对比，不同路线的分歧本质在于 **从哪类预训练模型继承先验能力**：

- **Belief 0 · 模仿（DP / Diffusion Policy）**：从零训练视觉编码器并用 Diffusion U-Net 迭代去噪生成连续动作分布，简单直接，但随机初始化的 U-Net 对日常物理世界缺少先验认识，泛化受限于示范覆盖面。
- **Belief 1 · 理解迁移到动作（VLA）**：以互联网图文预训练好的 VLM（如 PaliGemma-3B）作骨干、后接轻量级 Action Expert（如 300M 流匹配模块，典型代表 **π0.5**），利用 VLM 语义表征实现跨物体泛化——后训练教过抓苹果，见到梨时依然认识。

![VLA：在预训练 VLM Backbone 上接 Action Expert](./scene-vla.webp)

- **Belief 2 · 预测世界（WAM / World Action Model）**：如 NVIDIA 发布的 **DreamZero**，基于 Wan 2.2 等视频扩散世界模型，在输出动作的同时联合预测执行动作后的未来画面 `ô`，把“静态看懂画面”推向“理解动作引发的物理后果”，但训练与推理需背负沉重的视频生成开销，且知道世界怎么变并不直接等价于知道该如何规划。

![World Action Model：联合预测未来画面与动作](./scene-wam.webp)

- **Belief 3 · 推理与规划（RUA / Robot-Use Agent）**：随推理模型与 Agent 兴起，索性拿掉独立的 Action Expert，直接让带思维链（CoT）的推理型 VLM 读取图像、任务提示与 JSON 状态，经长推理后以文本形式输出末端位姿增量 `Δpose` 与夹爪控制。MIT 韩松团队提出的 **PEAR**（基于 Qwen 27B 微调）在 RoboTwin、LIBERO 等基准取得 98%–99% 成功率，在完全未见过的新场景里仍能保持 30%–50% 成功率（同期普通 VLA / WAM 常跌至 0%），代价则是较高的思考延迟与推理成本。

![Robot-Use Agent：推理型 VLM 以文本形式输出动作](./scene-rua.webp)

- **小结**：理想中的通用机器人应当 **像 Agent 一样思考、像世界模型一样预测、像底层策略一样敏捷执行**。但架构只决定了“如何计算”，能力本身最终还得回到数据中去学。

![Model 演进脉络：从模仿到推理](./scene-model-beliefs.webp)

### 4. Data 路线：从扩大覆盖到可制造、可复用

与模型分叉不同，数据路线的四个 Belief 呈递进关系，每一步都在解决上一步暴露出的瓶颈：

- **Scaling（扩大覆盖面）**：依托真机遥操作（如 Mobile ALOHA）、手持夹爪采集（**UMI**）及低成本人类第一视角视频（如 EgoVerse），自上而下搭成 **数据金字塔**（例如 Motus 的多层配比），把稀缺高价值的真机轨迹与海量互联网视频结合起来。

![三种扩大经验覆盖的数据来源：真机遥操、UMI 与人类 Ego 数据](./scene-data-sources.webp)

![数据金字塔：从目标真机轨迹到底层互联网视频](./scene-data-pyramid.webp)

- **Data Quality（用条件变量消除歧义）**：采得多之后常会混杂左/右手习惯、快慢节奏及绕行方向差异；同一句指令下存在多种合理路径（Multimodality），直接拟合易发生 **Mode Averaging**（比如左右两条路平均成直撞障碍物）或 **Mode Collapse**。通过标注隐变量 `z`——包括从哪侧绕行、当前 **Subgoal**（如先拿哪个碗）、运动速度或控制器增益，把分布改为 `p(a | o, s, l, z)`，配合模型侧显式预测 **Subtask**（如 π0.5），能明显提升控制稳定性与复现效果。

![标注意图变量 z：消除同一指令下多峰行为的歧义](./scene-conditions.webp)

- **Simulation（在仿真里批量制造经验）**：当规模需求推向十万甚至百万小时量级，单纯靠人工站在机械臂前遥操已不现实。借助 Agent 能力与物理引擎，可以自动生成丰富场景（RoboCasa）、用运动规划器（cuRobo）批量生成无碰撞轨迹，并利用仿真中的特权状态信息低成本完成自动标注，再结合 Real-to-Sim-to-Real 缩小与真机的分布差。

![Simulation：生成场景、专家轨迹与 Real2Sim2Real 路线](./scene-simulation.webp)

- **Multi-task（跨任务知识复用）**：互联网上大量 VQA、目标检测（COCO）、深度估计与视觉跟踪任务本身就在教模型“手与杯子有多远”“桌面谁是苹果”。把它们当作训练期辅助目标与动作预测共同训练、推理时只保留动作头（如 **π1** 进一步引入 Subgoal 推理、视频预测与 Value 估计），能显著增强泛化。

![Multi-task：共享 Backbone 并加入辅助训练目标](./scene-multitask.webp)

![Data 演进脉络：从更多、更明确到可制造、可复用](./scene-data-beliefs.webp)

### 5. 总结与问答要点

演讲末尾将 Model 与 Data 合为三条判断：**泛化能力可以继承**（VLM / 视频模型 / 推理链）、**训练经验可以制造**（Agent + 物理仿真）、**智能成本可以摊销**（把 PEAR 类大模型“想很久”摸索出的成功轨迹蒸馏进轻量级策略模型）。长远来看，当策略能产出轨迹并经修正回流训练形成 `model-in-the-loop` 飞轮，机器人的经验积累将逐步走向自我生长。

![Part III 总结：继承泛化、制造经验与摊销智能](./scene-summary.webp)

- **更小的专用模型能替代大基座吗？**：比如把 3B VLM 裁剪到 0.3B 甚至 0.003B 可以在固定榜单上刷出很高分数，但参数缩减刷榜并不等同于开放场景下的通用智能。
- **如果现行 VLA / WAM / RUA 架构全被下一代模型推翻，现在的工作会白做吗？**：真正不可替代的壁垒往往沉淀在数据采集、清洗与配比里的 **know-how**，这部分认知可以顺畅迁移给未来任何新架构。
- **能否像生物一样通过无监督交互（真实环境 RL）学动作？**：真实或高保真物理仿真下的强化学习在搭建成本、物体质量/摩擦拟合以及 `reward` 设计上依然很昂贵——不少真机打球工作的奖励函数要靠半页人工特例拼出来，反而难迁移；而如今大模型训练中常用的部分轨迹级优化算法，距离真正连续交互的环境 RL 仍有区别。
