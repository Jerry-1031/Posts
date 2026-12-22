---
title: "Pie Talk：为什么机器人有了自己的 ChatGPT？"
layout: event
series: pie-talk
episode: 3
cover: ./cover.webp
date: "2026-12-22"
start: "2026-12-22T20:00:00+08:00"
end: "2026-12-22T20:40:00+08:00"
duration: continuous
place: 上海科技大学信息学院 SIST 1A-200
slides: ./slides.md
video: https://public.garage.services.geekpie.club/pie-talk/2026-12-22-embodied-ai/recording.mp4
captions: ./subtitles.zh.vtt
summary: GeekPie Pie Talk 第三期技术分享，从「ChatGPT Moment」的定义出发，拆解机器人学习的 Task / Model / Data 三要素与规模差距，沿着一条“信念（Belief）演进”的主线串起 Diffusion Policy、VLA、World Action Model 与 Robot-Use Agent 四类模型，以及从规模化采集、精细标注、仿真制造到多任务复用的数据路线。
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

📄 **离线查看**：[下载 PDF 版 slides](./slides.pdf)（55 页，1.7 MB）

**Pie Talk EP.03** 于 2026 年 12 月 22 日举行，由谢思远主讲。

## 分享概览

ChatGPT 之前，翻译有 Google Translate，下棋有 AlphaGo，解积分有 Wolfram Alpha：一个模型只做一件事。2022 年之后，我们习惯了“把这个问题问问 GPT”。本次分享把这种转变定义为 **ChatGPT Moment：出现一个基础的通用模型，用一句话描述任务就能解决所有问题。**

机器人行业还没有走到这一步。今天，一台机器人在部署前几乎都要经过一次额外的后训练：工厂想部署一台拧螺丝的机器人，第一步不是拿到 API 直接用，而是先采集大量拧螺丝的数据做 fine-tune；换一个场景，success rate 就可能下降。（主讲人也调侃：就在写稿时，GPT-Ada 发布了，打的正是“无需后训练的通用基础模型”这一点。）

本次分享不讨论某一个具体模型，而是以 **belief（研究者相信什么）** 为线索，回答一个问题：**机器人科学家们是如何一步步逼近一个能够泛化的 general-purpose robot 的？**

### 1. 什么是机器人问题：从编程到学习

- **从一个最简单的例子开始**：在仿真环境里完成 pick and place（把方块放进盒子）。因为能直接读到物体的精确位姿，几行 hardcode 的程序就能完成，“就像把大象塞进冰箱一样简单”。
- **形式化定义**：机器人问题就是在给定看到的世界（Observation）、身体的状态（State）和任务目标（Language）的情况下，决定下一步的动作（Action）：从手写的 `a = f(o, s, l)` 走向用深度学习拟合分布 `a ~ p(a | o, s, l)`。
- **两种基本范式**：**Behavior Cloning** 采集大量人类示范（demonstration）做监督学习；**强化学习** 让 policy 在环境里执行动作、由环境给出 reward。二者训练出的都是一个 policy。
- **根本矛盾是泛化**：数据是有限的，机器人的任务几乎是无限的。从几千克的科研机械臂到重达 5 吨的工业臂，从产线到家庭，都是 pick and place，我们不可能把每一个都训练一遍。

![什么是机器人问题：给定 Observation、State 与 Language，决定下一步的 Action，program a = f(o, s, l)](./scene-robot-problem.webp)

### 2. ChatGPT Moment 与机器人的规模差距

- **复制 ChatGPT 的配方**：任何学习问题都可以拆成 **Task + Model + Data**。ChatGPT 是 next token prediction + Transformer（VLM）+ 图文数据；机器人对应地换成 **next action (chunk) prediction + VLA + image-text-action 数据**。形式上二者已经非常接近。
- **差距在规模**：以外界估算为例，GPT-6 Astra 可能在 **10T** 参数量级，训练数据超过 10T tokens、1B+ 图像；而作为 VLA 优秀 baseline 的 π0.5（Physical Intelligence，2025）只有约 **3B = 0.003T** 参数，最引以为傲的预训练数据约 **1 万小时**（0.01M hours）机器人数据。模型差了三个数量级，单看 video hours 也差了约两个数量级。
- **结论**：想要通用、可泛化的机器人模型，需要 **更好的模型 + 更大的数据集**（Generalization = Better Model + Larger Dataset）。后半场分别从 Model 与 Data 两条线展开。

![Robots vs. ChatGPT：模型参数量与预训练数据规模对比](./scene-gap.webp)

### 3. Model：从模仿，到推理

主讲人把各种模型统一放在同一个最小骨架上来看：**Encoder** 把输入翻译成机器能理解的 token，**Backbone** 处理信息，**Decoder** 生成动作。不同路线的区别只在于：**从什么样的预训练模型中继承了什么，又输出了什么**。

- **Belief 0：We can learn to act by imitation（DP）**
  最朴素的信念就是 behavior cloning 本身。以 **Diffusion Policy** 为例：一个从零训练的视觉编码器（ResNet-18）读取图像，与状态一起通过 FiLM 作为条件送入 Diffusion U-Net，从高斯噪声出发去噪 K 步，输出一段动作。它简单直接，能生成连续、多模态的动作；但 U-Net 随机初始化，**对世界没有任何先验理解**，泛化完全依赖示范数据的覆盖。
  由此引出一个问题：*动作需要模仿学习，但关于世界的知识，真的要从零开始积累吗？*

- **Belief 1：Understanding can be transferred to action（VLA）**
  既然已经有训练得很好的 VLM，就在 **VLM backbone**（如 PaliGemma-3B）之上再接一个 **action expert**（如 DiT 结构的 flow matching 模块，约 300M），它读取 VLM 的 token 或 KV cache 来生成动作。π0.5 正是这样做的。好处是利用 VLM 内部的表征获得更好的原生泛化：后训练让它抓苹果，它不至于明天就不认识梨了（semantic generalization）。

![VLA：在预训练 VLM backbone 上接 action expert](./scene-vla.webp)

- **Belief 2：We can learn to act by predicting the world（WAM）**
  “理解一个任务”和“完成一个任务”之间仍有距离。**World Action Model** 的输入不变，但在输出动作的同时还预测 **动作之后世界会如何变化**（未来观测 ô），从“理解世界”走向“知道动作的后果”。例如 NVIDIA 在 2026 年 3 月发布的 **DreamZero**，以 Wan 2.2 这样的 video diffusion 世界模型为中心，前后接上编码器与动作头做大规模训练。代价也很明显：训练和推理都要背着一个巨大的视频扩散模型。更根本的问题是：**知道世界会如何变化，并不意味着知道应该让世界如何变化。**

![World Action Model：联合预测未来画面与动作](./scene-wam.webp)

- **Belief 3：We can learn to act by reasoning about the world（RUA）**
  有了 agent 的助力，机器人领域在 2026 年 11 月迎来新热点 **Robot-Use Agent**：连 action expert 都砍掉，只保留一个会 thinking 的推理型 VLM，图像与以 JSON 表示的任务、状态一起输入，经过 chain-of-thought 后**以文本形式输出动作**（末端位姿增量 + 夹爪开合）。代表工作是 MIT 韩松老师团队的 **PEAR**：基于 Qwen 系列 27B 模型 fine-tune，在 RoboTwin、LIBERO、LIBERO-Plus 等常见 benchmark 上达到 98%–99% 的成功率；在真正未见过的场景中还能保持 30%–50% 的成功率，而 VLA 和 WAM 可能直接掉到 0%。代价是推理成本与延迟。

![Robot-Use Agent：推理型 VLM 以文本形式输出动作](./scene-rua.webp)

- **Take-away 1：我们试图从不同的基础模型中，继承不同形式的泛化能力。**
  DP 相信 **模仿**，VLA 相信 **理解**，WAM 相信 **预测**，RUA 相信 **推理**（这是研究假设的演进，不是严格的技术谱系）。理想中的机器人应当 *thinks like an agent, predicts like a world model, and acts as fast as a policy*：从最新的 Robot-Use Agent 结果看，前两点已经基本被解决，速度还需要工程上继续追赶。但架构只决定了模型 **如何计算**，这些能力究竟 **从哪里学来**？答案是数据：有好的数据就一定能训出好的模型；只有好的模型、没有好的数据，巧妇难为无米之炊。

![How our beliefs evolve：从模仿，到推理](./scene-model-beliefs.webp)

### 4. Data：从更多，到更可复用

和 Model 部分的分叉不同，Data 部分是一条 **递进的链**：每一个 belief 解决上一个 belief 留下的问题。

- **Belief 1：Generalization comes from diversity（Scaling）**
  第一性原理：模型只能学会它经历过的东西，最直接的办法就是让它什么都经历一遍。说得极端一点，ChatGPT 这样的大规模预训练就是“人类史上最大规模的 overfit”。机器人领域扩大数据分布的方式包括：
  - **真机遥操作**（如 Mobile ALOHA）：记录视频、语言指令和动作，得到 image-text-action 数据，最贴近部署分布但最贵；
  - **UMI**（Stanford，2024）：人手持夹爪采集，介于人和机器人之间，采集容易，但人手和机器人的运动方式不完全一致；
  - **人类第一视角 Ego 数据**（如 EgoVerse）：随着 world action model 火起来，最便宜、最多样，但没有机器人动作标签。

![三种扩大经验覆盖的数据来源：真机遥操、UMI、人类 Ego 数据](./scene-data-sources.webp)

  训练一个大规模模型时，可以把这些数据组织成一座 **数据金字塔**：塔尖是最稀少、最昂贵的真机数据，往下是人手数据、UMI 数据，再往下是海量的互联网视频，用来获得通用的基础能力。

![数据金字塔：从目标机器人数据到互联网视频](./scene-data-pyramid.webp)

- **Belief 2：Better conditions make behavior easier to learn（Data Quality）**
  数据变多之后，质量问题随之而来：有人用左手抓、有人用右手，有人快、有人慢，有人中途停顿。同一条指令对应多种合理行为（multimodality），比如绕过柱子可以从上面绕也可以从下面绕：模型可能 **mode averaging**，平均出一条穿过柱子的路径；也可能 **mode collapse**，只学会其中一种。
  解决办法是把隐藏变量 `z` 标注出来作为条件，从 `p(a | o, s, l)` 变成 `p(a | o, s, l, z)`：告诉模型“这次从上面绕”，指令就没有歧义了。类似的隐藏变量还有 **subgoal**（三个碗先拿哪一个）、**运动速度**、**控制器增益**（有的机器人跟踪很快，有的要 1 秒多才到位）。已有很多工作做大规模精细标注（如 RoboCOIN）；模型侧也可以做相应预测，例如 π0.5 的一大特色就是 **subtask prediction**。主讲人的个人经验是：subgoal 带来的提升非常明显，照着 π0.5 把 subgoal 做好，基本就能复现出相近的性能。

![标注意图 z：消除同一指令下多种行为的歧义](./scene-conditions.webp)

- **Belief 3：Experience can be manufactured（Simulation）**
  既要大规模、又要高质量，那谁来提供这些数据？总不能让一个人站在机器前采 100 万小时。随着 agent 能力变强，可以在 **仿真环境** 中大规模生成场景、轨迹和标注；仿真中还有 privileged information（例如能直接判断碗有没有叠好），标注成本大大降低。代表方向包括：场景生成（如 RoboCasa）、专家轨迹生成（如 NVIDIA 的 cuRobo 做运动规划）、以及对齐仿真与真机分布的 **Real-to-Sim-to-Real**。主讲人观察到，过去大量的数据标注工厂，现在正在转向 simulation-based 的数据生产。

![经验可以被制造：生成场景、专家轨迹与 Real2Sim2Real](./scene-simulation.webp)

- **Belief 4：Different experiences share underlying knowledge（Multi-task）**
  除了机器人数据，互联网上还有大量其他任务的数据：VQA、视觉 tracking、深度估计、物体检测（如 COCO）。知识是可以迁移的：判断手离物体多远，用得上深度估计的知识；分清要拿的是碗还是苹果，用得上物体检测的知识。把它们作为 **training-time objectives** 做 multi-task 训练，推理时只保留动作头。最新发布的 π1 除了动作生成，还加入了推理下一步 subgoal、视频预测（video expert）以及 value 预测等任务。“GPT 之所以能 work，很大程度上也是因为 multitasking。”

![Multi-task：共享 backbone，训练时加入辅助任务](./scene-multitask.webp)

- **Take-away 2：学习大规模、可迁移的能力。**
  更多（Diversity）→ 更明确（Clarity）→ 更廉价（Production）→ 更可复用（Reuse）。

![What makes experience valuable：从更多，到更可复用](./scene-data-beliefs.webp)

### 5. 总结与展望：智能可以被继承、制造与摊销

- **Generalization can be inherited**：泛化不是凭空而来的，可以继承 VLM 对互联网知识的认知、video model 对世界的预测能力、CoT 的推理能力。
- **Experience can be manufactured**：仿真产业非常发达，真机与仿真之间的 gap 只会越来越小。
- **Intelligence can be amortized**：像 PEAR 这样的 Robot-Use Agent，拿一个水杯也可能要“想”很久；可以把它采集出的轨迹用来训练后续模型，让执行更快、更可靠、更廉价。这也是 GPT Astra 这类模型如何降成本的问题。

![Part III Summary：Putting our beliefs together](./scene-summary.webp)

机器人行业是不是“被一脚踢飞了”？主讲人认为也不至于。在我们能理解的范围内，机器人正在进入一个巨大的 **飞轮**：模型产出大量轨迹，正确的拿来训练自己，错误的经人工修正后再用，形成 **model in the loop** 的迭代。人类能提供的经验是有限的，而我们期待机器人做的事情几乎是无限的，这一领域也很可能会迎来 RSI（递归自我改进）：

> *Intelligence begins with the experience of others, and grows through experiences of its own.*

### 6. 问答精选

- **有工作声称“解决了 JEPA”，万一更小的模型本质上才是对的呢？** 专用模型当然可以越做越小：把中间的语言模型删掉、换一个更小的 vision encoder，3B 的 VLM 可以压到 0.3B 甚至 0.003B，榜也能刷得更高（例如 Saining Xie 组的同学发过论文说“VLA 根本不用这么大”）。但越做越小不代表智能越来越好，也不意味着它就能解决机器人问题。
- **GPT-Ada 出来之后，还看好具身行业吗？万一 VLA、WAM 甚至 RUA 都是错的呢？** 架构不重要。VLA、world action model、robot use agent，乃至以后全新的架构，最终都需要非常好的数据，而数据里蕴含的 **know-how**（对机器人如何思考、如何训出更好模型的认知）是大厂未必知道、并且可以迁移到新架构上的。哪怕你“非常倒霉”，每次都在新范式出现前押错了路线，这些知识也不会白费。普遍悲观之下，做科研最重要的仍然是 know-how 和 belief。
- **能否把人类那种无监督、与世界实时交互的学习方式迁移到机器人上（RL）？** 首先，RL 比 behavior cloning 更昂贵，需要构建足够逼真的交互环境（能不能拿起、多重、摩擦多大）。更重要的是 **reward 很难定义**：一些真机打网球、打乒乓球的工作，reward 一项一项能列出半页，包含大量人工 teach 的、几乎不可复用的经验，与“学习可迁移知识”的逻辑相违背。至于现在 LLM 训练中的 RL，主讲人更倾向于称之为“伪 RL”：它并没有真的在与环境交互。
- **如何看待 GPT-Ada？** 相关技术报告很少，推测它更像是一个 Robot-Use Agent，因为 OpenAI 在 VLM 训练上经验丰富。但智能和打榜是两回事，最终还是要结果导向。

## 相关资源

- **录屏与字幕**：页面上方可观看本次分享的完整录屏（含问答），并开启中文字幕。
- **演示文稿**：页面上方可直接翻阅本次分享的在线 Slides（Slidev），也可 [下载 PDF 版](./slides.pdf)。
