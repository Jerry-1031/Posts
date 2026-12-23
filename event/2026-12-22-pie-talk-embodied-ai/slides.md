---
theme: default
title: 为什么机器人有了自己的 ChatGPT？
info: |
  Pie Talk · 2026-12-22 · 谢思远
  From VLA, WAM to RUA — How Our Beliefs Evolve.
author: 谢思远 · GeekPie Association
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: IBM Plex Sans, PingFang SC, Noto Sans CJK SC
  mono: IBM Plex Mono, Noto Sans Mono CJK SC
  provider: none
colorSchema: light
class: navy
---

<img src="./assets/cover-dragon.webp" class="absolute" style="left:45%;top:21%;width:34%;z-index:0" />
<div class="relative" style="z-index:1">
<div class="tag" style="background:#3a2a35;color:#f0a58d">PIE TALK</div>
<div style="font-size:3.85rem;font-weight:700;line-height:1.18">为什么机器人<br/><span style="color:#5d6380;text-decoration:line-through;text-decoration-thickness:6px">还没有</span> 有了自己的 ChatGPT？</div>
<div style="margin-top:1.4rem;font-size:0.85rem;color:#b7bcd0">From VLA, WAM to RUA — How Our Beliefs Evolve</div>
</div>

<!--
时间差不多，我们可以开始今天的 Pie Talk 了，想要拍屏幕的同学也可以拍一下。

在今天开始之前先叠个甲：就在我做 PPT 的时候，GPT-Ada 发布了，我只能连夜修改 PPT，变成了大家现在看到的样子。虽说感觉机器人行业被“一脚踢飞”了，不过没关系，今天我们还是来聊一聊这背后的 know-how——机器人是如何一步步走到今天这个程度的。

先稍微统计一下：今天来听分享的同学有多少是 CS 专业的？可以举手示意一下吗？那有多少同学是具体做机器人相关方向的？好的，我心里大概有数了。

今天的安排大概是这样：前 10 分钟先带大家过一遍“机器人问题（the robotics problem）”究竟在解决什么；后面的时间会稍微深入一些，结合更多 CS 视角，从 **模型（Model）** 和 **数据（Data）** 两条线来看机器人是怎么走向泛化的。那我们正式开始。
-->

---
class: part
---

<div class="part-pill">Part I</div>
<div class="part-title">Robots,<br/>from Programming to Learning</div>
<div class="part-quote">“For the things we have to learn before we can do them, we learn by doing them.”</div>
<div class="part-cite">— Aristotle, Nicomachean Ethics</div>


<!--
先用大约前 10 分钟，帮大家建立对机器人基本问题的直觉。
-->

---

<div class="kicker">01 / robots: from programming to learning</div>

# Intro：如何让机器人拿起一个方块？

<div class="grid grid-cols-[1.05fr_1fr] gap-6 items-center mt-4">
<div class="figure"><img src="./assets/mit-pick-place.webp" style="max-height:17rem" /><div class="cap">MIT 6.4210 — Basic Pick and Place</div></div>

```python
def pnp_block_policy(obs, state, language):
    # reach & grasp block
    p1 = obs.get_pose("block")
    state.move_to(p1 + [0, 0, 0.1])
    state.close_gripper()
    # move & release block
    p2 = sim.get_pose("container_2")
    state.move_to(p2 + [0, 0, 0.1])
    state.open_gripper()
```

</div>

<!--
我们从一个最简单的机器人问题看起。这是电脑里搭建的物理模拟环境，通常叫仿真环境，里面的任务是 pick and place——把左边的方块抓起来放进右边的盒子里，就像很多课程作业里的经典例子。

它的实现非常直接：在仿真环境里可以直接拿到物体的精确位姿，只要控制机械臂夹爪移动到物体上方、闭合夹爪，再移到盒子上方松开就行了，几乎就像“把大象放进冰箱”一样简单。
-->

---

<div class="kicker">01 / robots: from programming to learning</div>

# 什么是机器人问题？

<div class="lead">给定看到的世界、身体的状态和任务目标，决定下一步的动作。</div>

<div class="mono" style="font-size:2.6rem;margin-top:3.2rem">program a = <span class="hot">f</span>(o, s, l)</div>

<div class="grid grid-cols-4 gap-8 mt-3 text-[0.72rem]">
<div><div class="mono" style="font-size:0.68rem"><b class="accent text-base">O</b>bservation</div><div class="font-bold mt-1">看到了什么？</div><div class="muted text-[0.6rem] mt-1 leading-relaxed">比如仿真环境给出的方块位姿<br/>一般情况是，只有看到的画面。</div></div>
<div><div class="mono" style="font-size:0.68rem"><b class="accent text-base">S</b>tate</div><div class="font-bold mt-1">身体处于什么状态？</div><div class="muted text-[0.6rem] mt-1">比如机器人的关节角 &amp; 夹爪开合</div></div>
<div><div class="mono" style="font-size:0.68rem"><b class="accent text-base">L</b>anguage</div><div class="font-bold mt-1">任务是什么？</div></div>
<div><div class="mono accent" style="font-size:0.68rem;padding-top:0.25rem">Action</div><div class="font-bold mt-1">实际输出的动作。</div></div>
</div>

<!--
从这个小例子里就能抽象出机器人的基本问题：在已知当前看到的画面（Observation）和本体状态（State）的前提下，给定一个任务目标（Language），决定下一步要执行的动作（Action）。

写成形式化表达，就是一个函数 `a = f(o, s, l)`——输入观测、状态和语言指令，输出对应动作。这是一个非常直接（straightforward）的定义。
-->

---

<div class="kicker">01 / robots: from programming to learning</div>

# 什么是<span style="text-decoration:line-through;color:var(--subtle)">机器人问题</span> 21 世纪的机器人问题？

<div class="mono" style="font-size:2.25rem;margin-top:7.4rem;color:var(--subtle);opacity:0.75;text-decoration:line-through;text-decoration-thickness:1.5px">program a = f(o, s, l)</div>

<div class="mono" style="font-size:3.3rem;margin-top:0rem;line-height:1.2">learn a ~ <span class="hot">p</span>(a | o, s, l)</div>

<!--
不过作为 21 世纪的学生，大家很快就能反应过来：真要解决问题肯定要上深度学习，而不能靠硬编码。原因很简单，硬编码并不算智能——今天我为机械臂硬编码了一套 pick and place 程序，明天让它去拧一颗螺丝，它就完全不会做了。

所以我们真正要做的，是用深度学习去拟合这个条件分布 `a ~ p(a | o, s, l)`：给定当前的视觉观测、本体状态和语言指令，预测接下来应该采取什么动作。
-->

---

<div class="kicker">01 / robots: from programming to learning</div>

# 如何“深度学习”它？

<svg viewBox="0 0 900 260" class="diagram" style="margin-top:1.6rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<text class="t-mono" x="70" y="80" text-anchor="middle" style="font-size:11px;fill:#3b5bfd;font-weight:400">train</text>
<text class="t-mono" x="70" y="222" text-anchor="middle" style="font-size:11px;fill:#3b5bfd;font-weight:400">inference</text>
<text x="260" y="26" text-anchor="middle" style="font-size:12.5px;fill:#14161f;font-weight:400"><tspan style='font-weight:700;fill:#14161f'>Behavior Cloning</tspan>：模仿示范</text>
<text x="640" y="26" text-anchor="middle" style="font-size:12.5px;fill:#14161f;font-weight:400"><tspan style='font-weight:700;fill:#14161f'>Reinforcement Learning</tspan>：试错</text>
<rect x="140" y="58" width="120" height="40" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="200.0" y="82.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#14161f">人类示范</text>
<rect x="330" y="58" width="120" height="40" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="390.0" y="82.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">Policy π<tspan baseline-shift='sub' style='font-size:9px'>θ</tspan></text>
<polyline points="260,78 326,78" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<line x1="510" y1="40" x2="510" y2="110" stroke="#dfe1e6"/>
<rect x="560" y="58" width="120" height="40" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="620.0" y="82.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">Policy π<tspan baseline-shift='sub' style='font-size:9px'>θ</tspan></text>
<rect x="770" y="58" width="110" height="40" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="825.0" y="82.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#14161f">环境 Env</text>
<polyline points="680,70 766,70" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="770,88 684,88" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text class="t-mono" x="725" y="62" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">action</text>
<text class="t-mono" x="725" y="104" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">reward</text>
<polyline points="390,98 390,135 620,135 620,98" fill="none" stroke="#3a3f4b" stroke-width="1.2"/>
<polyline points="505,135 505,196" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text x="515" y="170" text-anchor="start" style="font-size:10px;fill:#6b7180;font-weight:400">训练好的 policy</text>
<rect x="445" y="200" width="120" height="42" rx="6" fill="#3b5bfd" stroke="#3b5bfd" stroke-width="1.3"/>
<text x="505.0" y="225.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#ffffff">Policy π<tspan baseline-shift='sub' style='font-size:9px'>θ</tspan></text>
<polyline points="565,221 766,221" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text class="t-mono" x="665" y="213" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">action</text>
<rect x="770" y="200" width="110" height="42" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="825.0" y="225.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#14161f">环境 Env</text>
</svg>

<!--
目前机器人领域主要采用两种学习范式。第一种是 **Behavior Cloning（模仿学习）** ：先通过人工采集大量示范数据（demonstration），告诉机器人在什么状态下该怎么动——相当于把人类成功完成任务的画面与动作输入模型去拟合，训出策略网络（policy）。

第二种更复杂一些，叫 **Reinforcement Learning（强化学习）** ：让策略网络直接在环境里输出动作，环境依据场景变化给出打分（reward）反馈给模型，帮助它区分动作是好还是不好。无论采用哪种方式，训练完后我们都会得到一个 policy，把它部署到实际环境里就能持续输出 action。
-->

---

<div class="kicker">01 / robots: from programming to learning</div>

<div class="grid grid-cols-[0.9fr_1.4fr] gap-6 h-full items-center" style="margin-top:-1rem">
<div>
<div class="mono muted text-[0.62rem] mb-2">“深度学习”的根本问题</div>
<div style="font-size:1.8rem;font-weight:700;line-height:1.45">数据是<span class="hot">有限</span>的，<br/>机器人的任务是<span class="hot">无限</span>的。</div>
<div class="muted text-[0.62rem] mt-12">都是 pick and place，我真的需要把每个都训练一遍么？→</div>
</div>
<div class="grid grid-cols-3 gap-2" style="grid-template-rows:7.4rem 7.4rem">
<img src="./assets/task-kuka-bowls.webp" class="col-span-2 w-full h-full object-cover rounded" />
<img src="./assets/task-bin-picking.webp" class="w-full h-full object-cover rounded" />
<img src="./assets/task-lab-arm.webp" class="w-full h-full object-cover rounded" />
<img src="./assets/task-factory.webp" class="w-full h-full object-cover rounded" />
<img src="./assets/task-franka-blocks.webp" class="w-full h-full object-cover rounded" />
</div>
</div>

<!--
但问题很快就会暴露出来：深度学习最核心的挑战在于**泛化性**——我们能采集到的数据是有限的，而机器人面临的任务几乎是无限的。

你看市面上有重达 5 吨的工业机械臂，也有偏科研或家用的小型机械臂；场景更是从工厂产线跨越到家庭桌面。即便名字都叫 pick and place，我们也显然不可能为每一种硬件和每一个场景单独采一遍数据去训练。
-->

---
class: navy
---

<div class="kicker">01 / robots: from programming to learning</div>
<div class="muted" style="font-size:0.9rem;color:#b7bcd0">We need</div>
<div style="font-size:3rem;font-weight:700">Generalization</div>

<!--
因此，今天所有讨论绕不开的核心问题只有一个：泛化性（Generalization）。
-->

---
class: part
---

<div class="part-pill">Part II</div>
<div class="part-title">The ChatGPT Moment</div>
<div class="part-quote">“The future is already here — it’s just not evenly distributed.”</div>
<div class="part-cite">— William Gibson</div>
<img src="./assets/part2-dragon.webp" class="absolute" style="right:3rem;bottom:0;height:92%" />

<!--
说到泛化性，大家最容易想到的现成范例毫无疑问就是 ChatGPT（Claude 在这里就先不讨论了，总觉得它画风不太一样）。接下来我们先从 GPT 的视角看一看，大模型到底是怎么跨过泛化这道门槛的。
-->

---

<div class="kicker">02 / the chatgpt moment</div>

# ChatGPT 改变了什么？

<div class="grid grid-cols-2 gap-8 mt-8">
<div>
<div class="text-[0.6rem] muted mb-4">Before 2022: One model, One task.</div>
<div class="flex items-center gap-0 mb-3"><div class="box" style="width:7.5rem">Translation</div><div class="conn ink"></div><div class="flex items-center" style="width:8.5rem"><img src="./assets/logo-google-translate.webp" style="height:2.3rem" /></div></div>
<div class="flex items-center gap-0 mb-3"><div class="box" style="width:7.5rem">Play Go</div><div class="conn ink"></div><div class="flex items-center" style="width:8.5rem"><img src="./assets/logo-alphago.webp" style="height:1.9rem" /></div></div>
<div class="flex items-center gap-0 mb-3"><div class="box" style="width:7.5rem">Math</div><div class="conn ink"></div><div class="flex items-center" style="width:8.5rem"><img src="./assets/logo-wolframalpha.webp" style="height:1.5rem" /></div></div>
</div>
<div style="border-left:1px solid var(--hairline);padding-left:2rem">
<div class="text-[0.6rem] muted mb-4">After 2022: One model, ALL tasks</div>
<div class="flex items-center">
<div class="flex flex-col gap-3 flex-1">
<div class="flex items-center"><div class="box">“这段话怎么翻译？”</div><div class="conn"></div></div>
<div class="flex items-center"><div class="box">“这步棋该怎么下？”</div><div class="conn"></div></div>
<div class="flex items-center"><div class="box">“这个积分怎么积？”</div><div class="conn"></div></div>
</div>
<img src="./assets/logo-chatgpt.webp" style="height:6.5rem;margin-left:0.2rem" />
</div>
</div>
</div>

<div class="text-[0.75rem] mt-12"><b>ChatGPT Moment</b>：基础的通用模型，解决所有问题。</div>

<!--
ChatGPT 到底改变了什么？首先，它把原本割裂的任务全部统一了。

以前做不同的事情要找不同的专用模型：翻译用 Google Translate，下围棋用 AlphaGo，算微积分用 Wolfram Alpha（不知道现在还有多少同学记得 Wolfram Alpha，现在大家多半直接丢给 GPT 甚至豆包去算了）。2022 年之后，大家形成了统一心智：不管什么问题，直接问同一个基础通用模型就行。我们把这种转变称为 **ChatGPT Moment**——出现一个通用基础模型，解决一类乃至所有问题。那么机器人行业现在走到这一步了吗？
-->

---

<div class="kicker">02 / the chatgpt moment</div>

# 机器人有自己的 ChatGPT 了吗？

<div class="grid grid-cols-2 gap-8 mt-6">
<div>
<div class="text-[0.6rem] muted mb-4">Today: Base model + post-training, one task each.</div>
<div class="flex items-center mb-3"><div class="box" style="width:7rem">拧螺丝</div><div class="conn ink" style="min-width:4.5rem"><span class="absolute muted" style="font-size:0.5rem;top:-1rem;left:1rem">后训练</span></div><div class="box" style="width:7rem">工业机器人</div></div>
<div class="flex items-center mb-3"><div class="box" style="width:7rem">分拣包裹</div><div class="conn ink" style="min-width:4.5rem"><span class="absolute muted" style="font-size:0.5rem;top:-1rem;left:1rem">后训练</span></div><div class="box" style="width:7rem">物流机器人</div></div>
<div class="flex items-center mb-3"><div class="box" style="width:7rem">叠衣服</div><div class="conn ink" style="min-width:4.5rem"><span class="absolute muted" style="font-size:0.5rem;top:-1rem;left:1rem">后训练</span></div><div class="box" style="width:7rem">家务机器人</div></div>
</div>
<div style="border-left:1px solid var(--hairline);padding-left:2rem">
<div class="text-[0.6rem] muted mb-4">Missing: One model, ALL tasks, no post-training.</div>
<div class="flex items-center">
<div class="flex flex-col gap-3 flex-1">
<div class="flex items-center"><div class="box">“拧好这颗螺丝”</div><div class="conn red"></div></div>
<div class="flex items-center"><div class="box">“分拣这些包裹”</div><div class="conn red"></div></div>
<div class="flex items-center"><div class="box">“把衣服叠好”</div><div class="conn red"></div></div>
</div>
<div style="width:9rem;height:7.5rem;border:1.3px dashed var(--orange-line);border-radius:6px;overflow:hidden;margin-left:0.2rem"><img src="./assets/dragon-glass.webp" style="height:100%;max-width:none;margin-left:-0.5rem" /></div>
</div>
</div>
</div>

<div class="text-[0.72rem] mt-10 leading-relaxed"><b>机器人</b>：每个任务要单独采数据、后训练<br/><span style="padding-left:3.6rem">缺少一个无需后训练、直接解决所有任务的通用模型。</span><br/><span class="muted">另：在我写稿的时候，skydive / gpt-ada 发布了</span></div>

<!--
还没有。今天的现状是，绝大多数机器人在部署前都要再走一遍额外的**后训练**流程。

比如我是一家工厂的老板，想部署一台拧螺丝的机器人。我并不能像调用大模型 API 一样拿来即用，而是要先采集大量拧螺丝的示范数据做 fine-tune，之后才能上线。而且换到另一套背景或工况，成功率（success rate）往往还是会掉。可以说之前业界一直缺少真正无需后训练的通用模型——当然就在这几天写稿时，skydive / GPT-Ada 突然发布了，主打的就是“无需后训练”这一点，我也只能连夜把这页加进来了。
-->

---

<div class="kicker">02 / the chatgpt moment</div>

# 我们能在机器人上，复制 ChatGPT 吗？

<div class="text-[0.7rem] muted">Any learning problem = <b style="color:var(--ink)">Task</b> + <b style="color:var(--ink)">Model</b> + <b style="color:var(--ink)">Data</b></div>

<table class="grid-table mt-8">
<thead><tr><th style="width:16%"></th><th>Task</th><th>Model</th><th>Data</th></tr></thead>
<tbody>
<tr><td class="mono text-[0.55rem]">CHATGPT</td><td><b>Next token prediction</b><div class="mono muted text-[0.6rem]">p(x<sub>t+1</sub> | x<sub>≤t</sub>)</div></td><td><b>Transformer (VLM)</b></td><td><b>Image-text pairs</b></td></tr>
<tr v-click><td class="mono text-[0.55rem] accent">ROBOTS</td><td><b class="accent">Next action (chunk) prediction</b><div class="mono muted text-[0.6rem]">p(a<sub>t:t+H</sub> | o, s, l)</div></td><td><b class="accent">Transformer (VLA, ...)</b></td><td><b class="accent">Image-text-action triplets</b></td></tr>
</tbody>
</table>

<!--
那我们能不能在机器人上复制出 ChatGPT 的配方呢？几乎所有机器学习问题都可以拆成三件事：**Task + Model + Data**。

ChatGPT 的做法大家已经很熟了：任务是 next token prediction，模型是能读图读文的 VLM（Transformer），训练数据则是海量图文对（image-text pairs）与纯文本。放到机器人上其实非常对应：任务换成 next action（chunk）prediction——给定图像观测、本体状态与语言指令预测接下来的动作序列；模型在 VLM 基础上接一个动作生成模块（例如常见的 VLA）；数据则对应补上动作标签，变成 image-text-action 三元组。形式上已经非常接近，那为什么机器人的 ChatGPT 迟迟没有大规模落地？看看两边的规模差距就明白了。
-->

---

<div class="kicker">02 / the chatgpt moment</div>

# 那么，机器人距离 ChatGPT 有多远？

<table class="grid-table big" style="margin-top:4rem">
<thead><tr><th style="width:20%"></th><th style="width:38%">Model (Parameters)</th><th>Data (Pretraining Scale)</th></tr></thead>
<tbody>
<tr><td class="font-bold" style="font-size:0.85rem">GPT-6 Astra</td><td v-click="1">≈ 10T<div>(MoE, Loop Transformer? ...)</div></td><td v-click="2" style="line-height:1.45">≈ 10T+ Tokens<br/>≈ 1B+ Images<br/>≈ 1M+ Video (Hours)<br/>≈ 1M+ Audio (Hours)</td></tr>
<tr class="accent"><td class="font-bold" style="font-size:0.85rem">π<sub>0.5</sub></td><td v-click="1">≈ 0.003T (Plain VLA)</td><td v-click="2">≈ 0.01M+ Video (Hours)</td></tr>
</tbody>
</table>

<!--
先看模型规模。以 GPT-6 Astra 为例，外界估算它的参数量大约在 10T 量级（具体用了 MoE、Loop Transformer 还是其他结构外界并不清楚）。而作为 VLA 代表基准之一的 π0.5（Physical Intelligence，2025）只有约 3B 参数，换算成 T 就是 0.003T，直接差了三四个数量级。

数据规模也一样：GPT 的预训练动辄用到 10T 以上 tokens、1B+ 图片以及百万小时级别的音视频；而 π0.5 最引以为傲的预训练机器人数据大约是 1 万小时（0.01M hours），单比视频小时数也差了两三个数量级。差距这么大，结论其实很直白——
-->

---
class: navy
---

<div class="kicker">02 / the chatgpt moment</div>
<div style="font-size:0.95rem;color:#b7bcd0">Generalization =</div>
<div style="font-size:2.5rem;font-weight:700">Better Model + Larger Dataset.</div>

<!--
想要真正泛化的通用机器人，就必须同时有 **更好的模型（Better Model）** 和 **更大的数据集（Larger Dataset）**。这也直接引出了今天后半场的核心话题。
-->

---
class: part
---

<div class="part-pill">Part III</div>
<div class="part-title">In Search of Generalization</div>
<div class="part-quote"><i>What do we believe will lead us to general-purpose robots?</i></div>



<!--
到了这里，机器人本身的问题定义基本就介绍完了。接下来我们要从研究者 **Belief（相信什么）** 的角度，串一串大家是如何一步步探索通用机器人的——做科研很多时候就是先相信一条路线能 work，如果它真的 work 就继续往前推，如果碰壁了，就据此更新自己的信念。
-->

---
class: chapter
---

<div class="kicker">03 / in search of generalization: model</div>
<div class="part-pill">Chapter 1 · Model</div>
<div class="part-title">Can we exhibit intelligence?</div>
<div class="part-quote">“If I have seen further it is by standing on the shoulders of giants.”</div>
<div class="part-cite">— Isaac Newton</div>


<!--
我们先拆第一个子模块 **Model**：模型结构究竟如何才能承载并呈现出我们需要的智能？
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Architecture</div>

# 从一个 minimal model 开始…

<svg viewBox="0 0 900 190" class="diagram" style="margin-top:1.4rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<g><rect x="20" y="30" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="51.0" text-anchor="middle" style="font-size:15px;fill:#14161f">o</text></g>
<g><rect x="20" y="95" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="116.0" text-anchor="middle" style="font-size:15px;fill:#14161f">l</text></g>
<g><rect x="20" y="160" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="181.0" text-anchor="middle" style="font-size:15px;fill:#14161f">s</text></g>
<polyline points="84,46 186,100" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="84,111 186,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="84,176 186,122" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="190" y="76" width="150" height="70" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="265.0" y="107.1" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#1f7a52">Somewhat</text>
<text x="265.0" y="123.9" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#1f7a52">Encoder</text>
<rect x="400" y="76" width="150" height="70" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="475.0" y="115.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">Backbone</text>
<rect x="610" y="76" width="150" height="70" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="685.0" y="107.1" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#c8452a">Somewhat</text>
<text x="685.0" y="123.9" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#c8452a">Decoder</text>
<polyline points="340,111 396,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="550,111 606,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="760,111 812,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<g><rect x="816" y="95" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="848.0" y="116.0" text-anchor="middle" style="font-size:15px;fill:#14161f">a</text></g>
<text x="265" y="168" text-anchor="middle" style="font-size:11px;fill:#6b7180;font-weight:400">理解输入</text>
<text x="475" y="168" text-anchor="middle" style="font-size:11px;fill:#6b7180;font-weight:400">处理信息</text>
<text x="685" y="168" text-anchor="middle" style="font-size:11px;fill:#6b7180;font-weight:400">生成动作</text>
</svg>

<div class="mono text-center muted" style="font-size:1.1rem;margin-top:1.4rem">a ~ p<sub>θ</sub>(a | o, s, l)</div>

<!--
现在主流模型本质上大多绕不开 encoder-decoder 或 decoder-only 的结构。为了方便对比，我们把它拆成一个极简的三段式骨架：前面是 Encoder，负责把画面、语言和状态翻译成机器能读的 token；中间是 Backbone，负责信息处理；后面接 Decoder，把表征输出成最终结果（当然在很多实现里 Backbone 和 Decoder 是耦合在一起的）。我们要解决的核心分布依然是 `a ~ p(a | o, s, l)`。先从最朴素的第一个 Belief 看起。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Diffusion Policy</div>

# Belief 0: We can learn to act by imitation.

<svg viewBox="0 0 900 255" class="diagram" style="margin-top:0.8rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<g><rect x="20" y="30" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="51.0" text-anchor="middle" style="font-size:15px;fill:#14161f">o</text></g>
<g opacity="0.45"><rect x="20" y="95" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="116.0" text-anchor="middle" style="font-size:15px;fill:#14161f">l</text></g>
<g><rect x="20" y="160" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="181.0" text-anchor="middle" style="font-size:15px;fill:#14161f">s</text></g>
<rect x="160" y="18" width="150" height="56" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="235.0" y="42.1" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#1f7a52">Visual Encoder</text>
<text x="235.0" y="58.9" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#1f7a52">ResNet-18</text>
<polyline points="84,46 156,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="310,46 350,46 350,112" fill="none" stroke="#3a3f4b" stroke-width="1.2"/>
<polyline points="84,176 350,176 350,124" fill="none" stroke="#3a3f4b" stroke-width="1.2"/>
<rect x="338" y="104" width="24" height="28" rx="3" fill="#fff" stroke="#6b7ff5" stroke-dasharray="3 2"/>
<text x="372" y="96" text-anchor="start" style="font-size:9.5px;fill:#3b5bfd;font-weight:400">Concat + FiLM</text>
<polyline points="362,118 436,118" fill="none" stroke="#3b5bfd" stroke-width="1.2" stroke-dasharray="4 3" marker-end="url(#arr-blue)"/>
<rect x="440" y="86" width="170" height="64" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="525.0" y="114.1" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">Diffusion U-Net</text>
<text x="525.0" y="130.9" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">Temporal Denoising</text>
<polyline points="500,86 500,62 560,62" fill="none" stroke="#3a3f4b" stroke-width="1"/>
<polyline points="560,62 560,82" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text x="530" y="54" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">Denoise × K</text>
<rect x="660" y="96" width="84" height="44" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="702.0" y="122.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#c8452a">Conv1D</text>
<polyline points="610,118 656,118" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="744,118 796,118" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<g><rect x="800" y="102" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="832.0" y="123.0" text-anchor="middle" style="font-size:15px;fill:#14161f">a</text></g>
<rect x="477" y="196" width="96" height="32" rx="4" fill="#fff" stroke="#c9ccd4"/><rect x="485" y="203" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="495" y="203" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="505" y="203" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="515" y="203" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="525" y="203" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="535" y="203" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="545" y="203" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="555" y="203" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="485" y="214" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="495" y="214" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="505" y="214" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="515" y="214" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="525" y="214" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="535" y="214" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="545" y="214" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="555" y="214" width="8" height="8" rx="1" fill="#c9ccd4"/><text x="525" y="242" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">Gaussian Noise</text>
<polyline points="525,196 525,154" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
</svg>

<!--
**Belief 0** 其实就是 Behavior Cloning 本身：相信单靠**模仿（Imitation）** 就能学会行动。早期比较典型的架构是加上扩散模型——前面用视觉编码器提特征，结合本体状态做条件注入，中间用一个 Diffusion U-Net 迭代去噪 K 步，最后输出一段连续动作。整条链路非常直观。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Diffusion Policy</div>

# Belief 0: We can learn to act by imitation.

<div class="figure"><img src="./assets/fig-diffusion-policy.webp" style="max-height:17rem" /><div class="cap">Diffusion Policy, 2024</div></div>

<!--
Diffusion Policy（2024）就是这么做的，核心思路非常简单：用扩散模型来生成动作序列。但方案足够简单，局限也会很快出现。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div class="statement-text">动作需要模仿学习，<br/>但关于世界的知识不必从零开始积累。</div>

<!--
动作确实需要通过示范来模仿，但对这个世界本身的认知，真的要每次从零开始学吗？像上面这种随机初始化的 U-Net，事先对物理世界、日常物体没有任何先验理解。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">VLA</div>

# Belief 1: Understanding can be transferred to action.

<svg viewBox="0 0 900 250" class="diagram" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<g><rect x="20" y="30" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="51.0" text-anchor="middle" style="font-size:15px;fill:#14161f">o</text></g>
<g><rect x="20" y="95" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="116.0" text-anchor="middle" style="font-size:15px;fill:#14161f">l</text></g>
<g><rect x="20" y="160" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="181.0" text-anchor="middle" style="font-size:15px;fill:#14161f">s</text></g>
<rect x="120" y="23" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="42.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Visual Encoder</text>
<text x="195.0" y="57.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Image Tokens</text>
<polyline points="84,46 116,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="120" y="88" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="107.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Text Encoder</text>
<text x="195.0" y="122.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Text Tokens</text>
<polyline points="84,111 116,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="120" y="153" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="172.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">State Encoder</text>
<text x="195.0" y="187.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">State Tokens</text>
<polyline points="84,176 116,176" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text x="410" y="12" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">Pretrained on Internet Image-Text</text>
<rect x="325" y="20" width="170" height="150" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="410.0" y="95.4" text-anchor="middle" style="font-size:1px;font-weight:400;fill:#2b44d6"></text>
<text x="410" y="42" text-anchor="middle" style="font-size:13px;fill:#2b44d6;font-weight:700">VLM Backbone</text>
<text x="410" y="57" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">PaliGemma-3B</text>
<rect x="340" y="70" width="140" height="28" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="410.0" y="88.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#14161f">Multimodal Context</text>
<polyline points="410,98 410,113" fill="none" stroke="#3b5bfd" stroke-width="1.2" marker-end="url(#arr-blue)"/>
<rect x="340" y="116" width="140" height="28" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="410.0" y="134.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#14161f">Transformer Layers</text>
<polyline points="270,46 321,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="270,111 321,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="270,176 520,176 520,130" fill="none" stroke="#3a3f4b" stroke-width="1.2"/>
<polyline points="520,130 556,130" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="560" y="30" width="160" height="120" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="640.0" y="90.4" text-anchor="middle" style="font-size:1px;font-weight:400;fill:#c8452a"></text>
<text x="640" y="52" text-anchor="middle" style="font-size:13px;fill:#c8452a;font-weight:700">Action Expert</text>
<text x="640" y="67" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">Flow Matching · 300M</text>
<rect x="575" y="78" width="130" height="26" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="640.0" y="95.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#14161f">Denoise × K</text>
<polyline points="495,70 556,70" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text class="t-mono" x="525" y="62" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">KV</text>
<rect x="592" y="190" width="96" height="32" rx="4" fill="#fff" stroke="#c9ccd4"/><rect x="600" y="197" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="610" y="197" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="620" y="197" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="630" y="197" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="640" y="197" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="650" y="197" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="660" y="197" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="670" y="197" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="600" y="208" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="610" y="208" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="620" y="208" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="630" y="208" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="640" y="208" width="8" height="8" rx="1" fill="#c9ccd4"/><rect x="650" y="208" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="660" y="208" width="8" height="8" rx="1" fill="#3a3f4b"/><rect x="670" y="208" width="8" height="8" rx="1" fill="#c9ccd4"/><text x="640" y="236" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">Gaussian Noise</text>
<polyline points="640,190 640,154" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="720,90 776,90" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<g><rect x="780" y="74" width="90" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="825.0" y="95.0" text-anchor="middle" style="font-size:15px;fill:#14161f">a<tspan baseline-shift="sub" style="font-size:10px">t:t+H</tspan></text></g>
</svg>

<div class="seek" style="margin-top:0.3rem"><span><b>Gain</b>利用 VLM 原本的能力，可以认识陌生物体，理解不同指令</span></div>

<!--
于是大家自然想到，互联网上已经把多模态大模型（VLM）训得足够好了，**VLA** 便随之兴起：直接以预训练好的 VLM（比如 PaliGemma-3B）作为 Backbone，保留它对视觉和语言的理解，再在后面接一个轻量级的 Action Expert（例如 300M 参数的流匹配模块），通过读取 VLM 的 token 或 KV cache 来去噪生成动作。

这背后的信念就是 **理解能够迁移到行动（Understanding can be transferred to action）**：只要模型借用了 VLM 的语义表征，哪怕后训练只教它抓过苹果，明天见到梨也不至于完全不认识。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">VLA</div>

# Belief 1: Understanding can be transferred to action.

<div class="figure"><img src="./assets/fig-pi05.webp" style="max-height:17.5rem" /><div class="cap">π<sub>0.5</sub>, 2025</div></div>

<!--
前面提到的 π0.5 就是这种设计。图上面还画了一些其他辅助任务可以先忽略，右边这块负责动作输出的正是基于 PaliGemma 接出来的 Action Expert。（顺带一提，就在做讲稿前几天 π1 也刚刚发布，最近具身领域发新工作的节奏确实太快了。）

但再往下想一步：机器人“看懂了世界”，离“顺利完成任务”之间还有没有鸿沟？人们发现还是有的，于是又演进到了下一个模型路线。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">World Action Model</div>

# Belief 2: We can learn to act by predicting the world.

<svg viewBox="0 0 900 205" class="diagram" style="margin-top:0.6rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<g><rect x="20" y="30" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="51.0" text-anchor="middle" style="font-size:15px;fill:#14161f">o</text></g>
<g><rect x="20" y="95" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="116.0" text-anchor="middle" style="font-size:15px;fill:#14161f">l</text></g>
<g><rect x="20" y="160" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="181.0" text-anchor="middle" style="font-size:15px;fill:#14161f">s</text></g>
<rect x="120" y="23" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="42.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Visual Encoder</text>
<text x="195.0" y="57.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Video Latents</text>
<polyline points="84,46 116,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="120" y="88" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="107.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Text Encoder</text>
<text x="195.0" y="122.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Text Tokens</text>
<polyline points="84,111 116,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="120" y="153" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="172.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">State Encoder</text>
<text x="195.0" y="187.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">State Tokens</text>
<polyline points="84,176 116,176" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text x="410" y="12" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">Pretrained on Internet Videos</text>
<rect x="325" y="20" width="170" height="165" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="410.0" y="102.9" text-anchor="middle" style="font-size:1px;font-weight:400;fill:#2b44d6"></text>
<text x="410" y="42" text-anchor="middle" style="font-size:13px;fill:#2b44d6;font-weight:700">World Model</text>
<text x="410" y="57" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">Wan 2.2, 5-14B</text>
<rect x="338" y="68" width="144" height="34" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="410.0" y="81.8" text-anchor="middle" style="font-size:10px;font-weight:400;fill:#14161f">Spatio-temporal</text>
<text x="410.0" y="95.3" text-anchor="middle" style="font-size:10px;font-weight:400;fill:#14161f">Attention</text>
<polyline points="410,102 410,115" fill="none" stroke="#3b5bfd" stroke-width="1.2" marker-end="url(#arr-blue)"/>
<rect x="338" y="118" width="144" height="40" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="410.0" y="134.7" text-anchor="middle" style="font-size:10.5px;font-weight:400;fill:#14161f">Joint Denoising</text>
<text x="410.0" y="148.9" text-anchor="middle" style="font-size:9.5px;font-weight:400;fill:#14161f">video + action tokens</text>
<text x="410" y="176" text-anchor="middle" style="font-size:9px;fill:#6b7180;font-weight:400">Denoise × K</text>
<polyline points="270,46 321,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="270,111 321,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="270,176 321,176" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="570" y="22" width="150" height="46" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="645.0" y="41.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#c8452a">VAE Decoder</text>
<text x="645.0" y="56.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#c8452a">Future Frames</text>
<rect x="570" y="150" width="150" height="46" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="645.0" y="169.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#c8452a">Action Head</text>
<text x="645.0" y="184.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#c8452a">Action Chunk</text>
<polyline points="495,45 566,45" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="495,173 566,173" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="645,68 645,146" fill="none" stroke="#3a3f4b" stroke-width="1.2" stroke-dasharray="4 3" marker-end="url(#arr)"/>
<text x="655" y="112" text-anchor="start" style="font-size:10px;fill:#6b7180;font-weight:400">预测辅助决策</text>
<polyline points="720,45 776,45" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="720,173 776,173" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<g><rect x="780" y="29" width="90" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="825.0" y="50.0" text-anchor="middle" style="font-size:15px;fill:#14161f">ô</text></g>
<g><rect x="780" y="157" width="90" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="825.0" y="178.0" text-anchor="middle" style="font-size:15px;fill:#14161f">a<tspan baseline-shift="sub" style="font-size:10px">t:t+H</tspan></text></g>
</svg>

<div class="seek"><span><b>Gain</b>Further Generalization</span><span><b>Pay</b>Training Cost &amp; Inference Latency</span></div>

<!--
这就是 **World Action Model（WAM）**，对应的信念是 **通过预测世界的变化来学会行动（We can learn to act by predicting the world）**。

对比 VLA 可以看到，输入依旧是 `o`、`l`、`s`，但在输出动作的同时，它多了一项输出 `ô`——去预测执行这个动作之后，下一帧物理世界会变成什么样。从“静态理解画面”走向“预测动作的物理后果”，是今年非常重要的一个转变。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">World Action Model</div>

# Belief 2: We can learn to act by predicting the world.

<div class="figure"><img src="./assets/fig-dreamzero.webp" style="max-height:17rem" /><div class="cap">DreamZero, 2026</div></div>

<!--
与之对应的是 NVIDIA 今年 3 月发布的 **DreamZero**。做法也很直观：以 Wan 2.2 这样的视频扩散模型（World Model）为主干，前后接上对应编码器与动作头做联合去噪训练，同时预测未来画面与动作序列。

但这样的系统往往非常沉重——无论训练还是推理，都要背着一个巨大的视频扩散模型；而且还有一层更根本的问题：
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div class="statement-text">知道世界会如何变化，<br/>并不意味着知道应该让世界如何变化。</div>

<!--
知道世界在动作之后会怎么变，并不等于知道**应该**让世界往哪边变。真正完成复杂任务还需要目标拆解与规划（planning）。于是随着今年 Agent 与推理模型能力的起飞，11 月前后领域里又迅速掀起了新热点。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Robot-Use Agent</div>

# Belief 3: We can learn to act by reasoning about the world.

<svg viewBox="0 0 900 215" class="diagram" style="margin-top:0.6rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<g><rect x="20" y="30" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="51.0" text-anchor="middle" style="font-size:15px;fill:#14161f">o</text></g>
<g><rect x="20" y="95" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="116.0" text-anchor="middle" style="font-size:15px;fill:#14161f">l</text></g>
<g><rect x="20" y="160" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="52.0" y="181.0" text-anchor="middle" style="font-size:15px;fill:#14161f">s</text></g>
<rect x="120" y="23" width="150" height="46" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="42.4" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Vision Encoder</text>
<text x="195.0" y="57.9" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Image Tokens</text>
<polyline points="84,46 116,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="120" y="88" width="150" height="112" rx="6" fill="#e3f5ec" stroke="#4fae7f" stroke-width="1.3"/>
<text x="195.0" y="132.6" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Tokenizer</text>
<text x="195.0" y="148.1" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">Task + Robot Prompt</text>
<text x="195.0" y="163.7" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#1f7a52">State JSON</text>
<polyline points="84,111 116,111" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="84,176 116,176" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<text x="410" y="12" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">Pretrained · Robot-use RL</text>
<rect x="325" y="20" width="170" height="180" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="410.0" y="110.4" text-anchor="middle" style="font-size:1px;font-weight:400;fill:#2b44d6"></text>
<text x="410" y="42" text-anchor="middle" style="font-size:13px;fill:#2b44d6;font-weight:700">Reasoning VLM</text>
<text x="410" y="57" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">Qwen3.8-27B</text>
<rect x="340" y="68" width="140" height="28" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="410.0" y="86.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#14161f">Multimodal Context</text>
<polyline points="410,96 410,110" fill="none" stroke="#3b5bfd" stroke-width="1.2" marker-end="url(#arr-blue)"/>
<rect x="340" y="113" width="140" height="28" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="410.0" y="131.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#14161f">Chain-of-Thought</text>
<rect x="352" y="154" width="12" height="12" rx="2" fill="#fff" stroke="#3b5bfd"/>
<rect x="369" y="154" width="12" height="12" rx="2" fill="#fff" stroke="#3b5bfd"/>
<rect x="386" y="154" width="12" height="12" rx="2" fill="#fff" stroke="#3b5bfd"/>
<rect x="403" y="154" width="12" height="12" rx="2" fill="#fff" stroke="#3b5bfd"/>
<rect x="420" y="154" width="12" height="12" rx="2" fill="#3b5bfd" stroke="#3b5bfd"/>
<rect x="437" y="154" width="12" height="12" rx="2" fill="#3b5bfd" stroke="#3b5bfd"/>
<rect x="454" y="154" width="12" height="12" rx="2" fill="#3b5bfd" stroke="#3b5bfd"/>
<text x="410" y="186" text-anchor="middle" style="font-size:9.5px;fill:#6b7180;font-weight:400">Autoregressive Generation</text>
<polyline points="270,46 321,46" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="270,144 321,144" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="560" y="80" width="150" height="58" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="635.0" y="105.2" text-anchor="middle" style="font-size:12px;font-weight:400;fill:#c8452a">Action JSON</text>
<text x="635.0" y="121.4" text-anchor="middle" style="font-size:12px;font-weight:400;fill:#c8452a">Δ pose + Gripper</text>
<polyline points="495,109 556,109" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="710,109 776,109" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<g><rect x="780" y="93" width="64" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="812.0" y="114.0" text-anchor="middle" style="font-size:15px;fill:#14161f">a</text></g>
</svg>

<div class="seek"><span><b>Seek</b>Task Generalization &amp; Adaptability</span><span><b>Pay</b>Inference Cost &amp; Latency</span></div>

<!--
也就是 **Robot-Use Agent（RUA）**。它的做法干脆反过来：直接把 Action Expert 也砍掉，只保留一个具备长思维链（Chain-of-Thought）能力的推理型 VLM。图像连同 JSON 格式的状态和任务提示词一起送进模型，先经过推理规划，再直接以文本（比如末端位姿增量 `Δpose` 和夹爪状态）输出动作。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Robot-Use Agent</div>

# Belief 3: We can learn to act by reasoning about the world.

<div class="figure"><img src="./assets/fig-pear.webp" style="max-height:17rem" /><div class="cap">PEAR, 2026</div></div>

<!--
代表工作之一是 MIT 韩松老师团队最近发布的 **PEAR**（这篇论文出来后没一两周，什么 PEAR-Go、Fast-RUA 就跟着全冒出来了，现在加了 Agent 大家迭代速度确实惊人）。

它最突出的优势就是泛化能力：用千问（Qwen）27B 底座做微调，在 RoboTwin、LIBERO、LIBERO-Plus 等常规评测集上能刷到 98%–99% 的成功率；更重要的是放到完全未见过的新场景（unseen scene）里，还能维持 30%–50% 的成功率，而普通 VLA 和 WAM 在这种测试下往往直接跌回 0%。
-->

---

<div class="kicker">03 / in search of generalization: model</div>

# How our beliefs evolve：从模仿，到推理

<div class="mt-5">
<div class="belief-row"><span class="no">Belief 0</span><span class="name">DP</span><span class="kw">Imitation — 模仿</span><span class="desc">学习如何行动。</span></div>
<div class="belief-row"><span class="no">Belief 1</span><span class="name">VLA</span><span class="kw">Understanding — 理解</span><span class="desc">利用已有知识认识世界。</span></div>
<div class="belief-row"><span class="no">Belief 2</span><span class="name">WAM</span><span class="kw">Prediction — 预测</span><span class="desc">理解世界如何随行动而变化。</span></div>
<div class="belief-row"><span class="no">Belief 3</span><span class="name">RUA</span><span class="kw">Reasoning — 推理</span><span class="desc">根据目标与知识，推理应当采取怎样的行动。</span></div>
</div>

<!--
把这四步串起来回头看就很清楚了：最早的 **DP** 相信模仿；**VLA** 相信把 VLM 对世界的视觉语义理解迁移给动作；今年 3 月热起来的 **WAM** 希望机器人能预测动作之后的物理演化；到了 11 月的 **RUA**，则开始直接把推理与规划放进决策闭环里。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div><div class="tag">Take-away 1</div></div>
<div class="statement-text">我们试图从不同的基础模型中，<br/>继承不同形式的泛化能力。</div>

<!--
概括起来就是一件事：我们在尝试从不同的预训练基础模型中，继承不同维度的泛化能力。
-->

---
class: navy
---

<div class="kicker">03 / in search of generalization: model</div>
<div style="font-size:1.75rem;font-weight:700;line-height:1.5">We want a robot that<br/>thinks like an <span style="color:#ff8a5c">agent</span>,<br/>predicts like a <span style="color:#ff8a5c">world model</span>,<br/>and acts as fast as a <span style="color:#ff8a5c">policy</span>.</div>

<!--
用一句话总结理想状态：我们想要一个 **像 Agent 一样思考、像世界模型一样预测、同时动作执行又像底层策略一样快** 的机器人。从最新 RUA 的表现来看，思考和预测这两环已经初步打通了；至于执行延迟怎么压下来，更多还有待工程与模型蒸馏继续追赶。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div class="statement-text">架构决定了模型如何计算，<br/>但这些能力究竟从哪里学来？</div>

<!--
不过话说回来，模型架构只决定了“怎么计算”，这些泛化能力究竟**从哪里学来**？答案已经很明显了——
-->

---
class: navy
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization</div>
<div class="text-center" style="font-size:4.2rem;font-weight:700">Data</div>

<!--
就是 **Data（数据）**。深度学习里很多时候可以说，只要有足够好的数据，就一定能训出好模型；但如果只有漂亮的架构、没有好数据，那就是巧妇难为无米之炊。下面我们进入下半场。
-->

---
class: chapter
---

<div class="kicker">03 / in search of generalization: data</div>
<div class="part-pill">Chapter 2 · Data</div>
<div class="part-title">Can we turn experience<br/>into intelligence?</div>
<div class="part-quote">“A collection of facts is no more a science than a heap of stones is a house.”</div>
<div class="part-cite">— Henri Poincaré</div>


<!--
这一章要回答的问题是：怎样的数据，才真正能把经验转化成机器人的智能？
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Scaling</div>

# Belief 1: Generalization comes from diversity.

<div class="grid grid-cols-[1.1fr_1fr] items-center">
<div class="lead">第一性原理：既然模型只能学习它经历过的东西，<br/>最直接的办法就是让它经历更多。</div>
<div class="flex justify-center">
<div style="width:15rem;height:15rem;border-radius:50%;background:#e6eafe;display:flex;flex-direction:column;align-items:center;justify-content:flex-start;padding-top:0.9rem">
<div class="text-[0.55rem] accent">大规模互联网视频</div>
<div style="width:10rem;height:10rem;border-radius:50%;background:#c2cbfd;margin-top:0.6rem;display:flex;flex-direction:column;align-items:center;padding-top:0.8rem">
<div class="text-[0.55rem] accent">UMI / 其他数据</div>
<div style="width:5rem;height:5rem;border-radius:50%;background:var(--blue);margin-top:0.6rem;color:#fff;display:flex;align-items:center;justify-content:center;font-size:0.72rem">操作数据</div>
</div></div></div>
</div>

<div class="seek" style="margin-top:0"><span><b>Seek</b>大规模真机采集，扩大训练分布的覆盖</span></div>

<!--
先看数据侧最基础的信念：**Generalization comes from diversity（多样性带来泛化）**。按照第一性原理，模型只能学会它见过或经历过的分布；想让它泛化，最直接的做法就是把见过的经验覆盖面撑大。甚至说得极端一点，ChatGPT 这类大模型的预训练，本质上也可以看作人类史上规模最大的一次“广义过拟合”。所以第一步，业界都在拼命扩大机器人的数据采集范围。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Scaling</div>

# Belief 1: Generalization comes from diversity.

<div class="grid grid-cols-3 gap-4 mt-6 items-end">
<div class="figure"><img src="./assets/data-mobile-aloha.webp" style="max-height:12rem" /><div class="cap">Robot Teleop<span>e.g. Mobile ALOHA, 2024</span></div></div>
<div class="figure"><img src="./assets/data-umi.webp" style="max-height:12rem" /><div class="cap">UMI, 2024</div></div>
<div class="figure"><img src="./assets/data-egoverse.webp" style="max-height:12rem" /><div class="cap">Human Ego Data<span>e.g. EgoVerse, 2026</span></div></div>
</div>

<!--
目前主流用到三类数据源：最左边是**真机遥操作**（如 Mobile ALOHA），人类直接操作机械臂并同步记录画面、语言与动作，数据最贴近部署但成本最高；最右边是随着世界模型兴起的**第一视角人类 Ego 数据**（如 EgoVerse），便宜且量大，里面包含丰富手部操作，但缺少机器人关节动作标签；居中折中的则是 Stanford 2024 年提出的 **UMI**，让人手握着与真机同款的夹爪去采，既有类似抓握交互，采集门槛又低很多——尽管人手与机械臂的运动学约束并不完全一致，但大家的思路都是用更低成本尽量撑大经验覆盖。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Scaling</div>

# Belief 1: Generalization comes from diversity.

<div class="flex items-center gap-6">
<img src="./assets/fig-motus-pyramid.webp" style="max-height:18rem" />
<div class="cap font-bold text-[0.72rem]">Motus, 2025</div>
</div>

<!--
真正落地训练大规模模型时，通常会按稀缺度与贴合度把它们搭成一座**数据金字塔**（如 Motus）：塔尖是最昂贵也最精准的目标真机遥操数据，往下依次是各类人手、UMI 数据，底座则用海量的互联网公开视频来兜住通用的视觉与世界规律。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div class="statement-text">What about mixed data quality?</div>
<div class="lead mt-4">有的人用左手抓，有的人用右手<br/>有的人快，有的人慢<br/>有的人会停顿，有的人不会<br/>…</div>

<!--
但把数据量拉大之后，新的麻烦很快出现——**数据质量参差不齐**：不同采集员有的习惯用左手、有的习惯用右手，有人动作快、有人动作慢，甚至中途还会停顿一下。如果把这些混在一起直接喂给模型，往往反倒训不好。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Data Quality</div>

# 同一个指令，许多种合理的行为，如何利用这些数据？

<div class="grid grid-cols-3 gap-6 mt-10 text-[0.68rem]">
<div><svg viewBox="0 0 240 140" class="diagram" style="max-width:15rem;margin:0 auto"><circle cx="120" cy="70" r="22" fill="#e4e6ec"/><path d="M20,70 Q120,-10 220,70" fill="none" stroke="#3b5bfd" stroke-width="2"/><path d="M20,70 Q120,150 220,70" fill="none" stroke="#3b5bfd" stroke-width="2"/><circle cx="20" cy="70" r="4.5" fill="#14161f"/><circle cx="220" cy="70" r="4.5" fill="#fff" stroke="#14161f" stroke-width="1.5"/></svg><div class="font-bold mt-4">Multimodality</div><div class="muted text-[0.6rem]">多种合理的行为</div></div>
<div><svg viewBox="0 0 240 140" class="diagram" style="max-width:15rem;margin:0 auto"><circle cx="120" cy="70" r="22" fill="#e4e6ec"/><path d="M20,70 Q120,-10 220,70" fill="none" stroke="#c9ccd4" stroke-width="1.4" stroke-dasharray="3 4"/><path d="M20,70 Q120,150 220,70" fill="none" stroke="#c9ccd4" stroke-width="1.4" stroke-dasharray="3 4"/><line x1="20" y1="70" x2="220" y2="70" stroke="#14161f" stroke-width="1.6" stroke-dasharray="5 4"/><circle cx="20" cy="70" r="4.5" fill="#14161f"/><circle cx="220" cy="70" r="4.5" fill="#fff" stroke="#14161f" stroke-width="1.5"/></svg><div class="font-bold mt-4">Mode Averaging</div><div class="muted text-[0.6rem]">平均出一个不合理的动作</div></div>
<div><svg viewBox="0 0 240 140" class="diagram" style="max-width:15rem;margin:0 auto"><circle cx="120" cy="70" r="22" fill="#e4e6ec"/><path d="M20,70 Q120,-10 220,70" fill="none" stroke="#3b5bfd" stroke-width="2"/><path d="M20,70 Q120,150 220,70" fill="none" stroke="#c9ccd4" stroke-width="1.4" stroke-dasharray="3 4"/><circle cx="20" cy="70" r="4.5" fill="#14161f"/><circle cx="220" cy="70" r="4.5" fill="#fff" stroke="#14161f" stroke-width="1.5"/></svg><div class="font-bold mt-4">Mode Collapse</div><div class="muted text-[0.6rem]">只剩下一种行为</div></div>
</div>

<!--
这里存在一个在机器人领域很典型的问题：同一句指令对应很多种同样合理的做法。比如要绕过桌上的一根柱子去拿物体，你可以从上面绕，也可以从下面绕。如果不加以区分，模型要么发生 **Mode Averaging**——把两条好路径平均出一条直接穿柱子撞上去的错误轨迹；要么干脆 **Mode Collapse**，只死记住其中一种走法。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Data Quality</div>

# Belief 2: Better conditions make behavior easier to learn.

<div class="grid grid-cols-2 mt-8 text-center">
<div style="border-right:1px solid var(--hairline)"><svg viewBox="0 0 240 140" class="diagram" style="max-width:15rem;margin:0 auto"><circle cx="120" cy="70" r="22" fill="#e4e6ec"/><text x="120" y="76" text-anchor="middle" style="font-size:16px;fill:#e4572e;font-weight:700">?</text><path d="M20,70 Q120,-10 220,70" fill="none" stroke="#3b5bfd" stroke-width="2"/><path d="M20,70 Q120,150 220,70" fill="none" stroke="#3b5bfd" stroke-width="2"/><circle cx="20" cy="70" r="4.5" fill="#14161f"/><circle cx="220" cy="70" r="4.5" fill="#fff" stroke="#14161f" stroke-width="1.5"/></svg><div class="font-bold text-[0.75rem] mt-4">无标注，学哪个？</div><div class="mono muted text-[0.75rem]">p(a | o, s, l)</div></div>
<div><svg viewBox="0 0 240 140" class="diagram" style="max-width:15rem;margin:0 auto"><circle cx="120" cy="70" r="22" fill="#e4e6ec"/><path d="M20,70 Q120,-10 220,70" fill="none" stroke="#3b5bfd" stroke-width="2"/><path d="M20,70 Q120,150 220,70" fill="none" stroke="#c9ccd4" stroke-width="1.4" stroke-dasharray="3 4"/><circle cx="20" cy="70" r="4.5" fill="#14161f"/><circle cx="220" cy="70" r="4.5" fill="#fff" stroke="#14161f" stroke-width="1.5"/><rect x="85" y="16" width="70" height="18" rx="4" fill="#e9ecfe" stroke="#6b7ff5"/><text x="120" y="29" text-anchor="middle" style="font-size:9.5px;fill:#2b44d6">z = 从上方绕</text></svg><div class="font-bold text-[0.75rem] mt-4 accent">标注 z：意图明确，没有歧义</div><div class="mono muted text-[0.75rem]">p(a | o, s, l, <b class="accent">z</b>)</div></div>
</div>

<div class="seek"><span><b>Seek</b>Reliability &amp; Controllability</span></div>

<!--
这就引出了第二个信念：**Better conditions make behavior easier to learn（把条件讲清楚，行为才更好学）**。只要额外标出意图标签 `z`（例如明确告诉模型“这次从上方绕”），条件概率 `p(a | o, s, l, z)` 里的歧义就消失了。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Data Quality</div>

# Belief 2: Better conditions make behavior easier to learn.

<div class="grid grid-cols-3 gap-5 mt-6">
<div style="background:#fff;border:1.3px solid var(--hairline);border-radius:6px;padding:0.8rem 1rem"><div class="font-bold text-[0.8rem] mb-2">Subgoal</div><svg viewBox="0 0 200 90" class="diagram"><defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs><line x1="22" y1="8" x2="22" y2="38" stroke="#3b5bfd" stroke-width="1.5" marker-end="url(#arr-blue)"/><text x="60" y="26" style="font-size:13px;fill:#e4572e;font-weight:700">先拿哪个？</text><ellipse cx="25" cy="55" rx="20" ry="10" fill="#e9ecfe" stroke="#3b5bfd" stroke-width="1.5"/><ellipse cx="78" cy="55" rx="20" ry="10" fill="none" stroke="#9aa0ab" stroke-width="1.3"/><ellipse cx="131" cy="55" rx="20" ry="10" fill="none" stroke="#9aa0ab" stroke-width="1.3"/><line x1="0" y1="70" x2="200" y2="70" stroke="#dfe1e6" stroke-width="3"/></svg><div class="mono text-[0.62rem] mt-2 accent">z = 当前子任务</div></div>
<div style="background:#fff;border:1.3px solid var(--hairline);border-radius:6px;padding:0.8rem 1rem"><div class="font-bold text-[0.8rem] mb-2">Motion Speed</div><svg viewBox="0 0 200 90" class="diagram"><line x1="14" y1="22" x2="179" y2="22" stroke="#3b5bfd"/><circle cx="14" cy="22" r="3.5" fill="#3b5bfd"/><circle cx="47" cy="22" r="3.5" fill="#3b5bfd"/><circle cx="80" cy="22" r="3.5" fill="#3b5bfd"/><circle cx="113" cy="22" r="3.5" fill="#3b5bfd"/><circle cx="146" cy="22" r="3.5" fill="#3b5bfd"/><circle cx="179" cy="22" r="3.5" fill="#3b5bfd"/><line x1="14" y1="62" x2="185" y2="62" stroke="#9aa0ab" stroke-dasharray="2 2"/><circle cx="14.0" cy="62" r="3" fill="#9aa0ab"/><circle cx="26.2" cy="62" r="3" fill="#9aa0ab"/><circle cx="38.4" cy="62" r="3" fill="#9aa0ab"/><circle cx="50.599999999999994" cy="62" r="3" fill="#9aa0ab"/><circle cx="62.8" cy="62" r="3" fill="#9aa0ab"/><circle cx="75.0" cy="62" r="3" fill="#9aa0ab"/><circle cx="87.19999999999999" cy="62" r="3" fill="#9aa0ab"/><circle cx="99.39999999999999" cy="62" r="3" fill="#9aa0ab"/><circle cx="111.6" cy="62" r="3" fill="#9aa0ab"/><circle cx="123.8" cy="62" r="3" fill="#9aa0ab"/><circle cx="136.0" cy="62" r="3" fill="#9aa0ab"/><circle cx="148.2" cy="62" r="3" fill="#9aa0ab"/><circle cx="160.39999999999998" cy="62" r="3" fill="#9aa0ab"/><circle cx="172.6" cy="62" r="3" fill="#9aa0ab"/><circle cx="184.79999999999998" cy="62" r="3" fill="#9aa0ab"/><text x="10" y="12" style="font-size:9px;fill:#3b5bfd">快</text><text x="10" y="80" style="font-size:9px;fill:#6b7180">慢</text></svg><div class="mono text-[0.62rem] mt-2 accent">z = 速度 v</div></div>
<div style="background:#fff;border:1.3px solid var(--hairline);border-radius:6px;padding:0.8rem 1rem"><div class="font-bold text-[0.8rem] mb-2">Controller Gains</div><svg viewBox="0 0 200 90" class="diagram"><line x1="10" y1="5" x2="10" y2="80" stroke="#14161f"/><line x1="10" y1="80" x2="195" y2="80" stroke="#14161f"/><polyline points="14,80 14,14 195,14" fill="none" stroke="#14161f" stroke-dasharray="3 3"/><path d="M14,80 C20,30 40,16 195,15" fill="none" stroke="#3b5bfd" stroke-width="1.8"/><path d="M14,80 C70,70 110,22 195,20" fill="none" stroke="#9aa0ab" stroke-width="1.6"/><text x="58" y="10" style="font-size:9px;fill:#3b5bfd">跟得紧</text><text x="140" y="48" style="font-size:9px;fill:#6b7180">跟得慢</text></svg><div class="mono text-[0.62rem] mt-2 accent">z = (k<sub>p</sub>, k<sub>d</sub>)</div></div>
</div>

<div class="text-[0.72rem] mt-6">把这些隐藏的变量标注出来，作为条件 <b class="accent mono">z</b>，同一份数据就不再有歧义。</div>

<!--
类似可以作为隐变量 `z` 标出来的条件还有很多：比如 **Subgoal（当前子任务）**——桌上三个碗先拿哪一个；**Motion Speed（运动速度）**；还有不同机器人的 **Controller Gains（控制器增益）**——有的执行机构指令发出去立刻到位，有的会慢半拍才跟上。把这些隐含变量标注出来，能显著提高行为的可控性与训练质量。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Data Quality</div>

# Belief 2: Better conditions make behavior easier to learn.

<div class="grid grid-cols-2 gap-6 mt-6 items-end">
<div class="figure"><img src="./assets/fig-robocoin.webp" style="max-height:12rem" /><div class="cap">Fine-grained Annotation (RoboCOIN, 2025)</div></div>
<div class="figure"><img src="./assets/fig-pi05-subtask.webp" style="max-height:12rem" /><div class="cap">Subtask Prediction (π<sub>0.5</sub>, 2025)</div></div>
</div>

<!--
现在不少工作已经开始专门做大规模精细标注（比如 RoboCOIN）；模型侧也会显式配合去学这些中间条件——例如前面提到的 π0.5 有一项很关键的设计就是 **subtask prediction**，不仅让它输出底层动作，还要同步预测当前处于哪个子目标。从个人实际复现与训练的经验来看，subgoal 带来的收益非常明显，照着 π0.5 把 subgoal 做扎实，基本就能还原出接近论文的性能。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div class="statement-text">谁来为海量数据提供这些条件？</div>
<div class="lead mt-3">条件越具体，动作越容易生成；但系统对条件的依赖也越强。</div>

<!--
问题又接踵而至：我们既想要海量数据，又想要高质量的精细标注，谁来生产这些数据呢？哪怕只对齐 GPT 一部分视频规模，也不可能雇人站在机械臂前面硬采 100 万小时。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Simulation</div>

# Belief 3: Experience can be manufactured.

<svg viewBox="0 0 860 165" class="diagram" style="margin-top:2.6rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<rect x="20" y="40" width="160" height="60" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="100.0" y="66.1" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">Agent</text>
<text x="100.0" y="82.9" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#2b44d6">生成场景 / 轨迹 / 标注</text>
<rect x="250" y="40" width="150" height="60" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="325.0" y="66.1" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#14161f">Simulator</text>
<text x="325.0" y="82.9" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#14161f">物理模拟</text>
<rect x="470" y="40" width="150" height="60" rx="6" fill="#ffffff" stroke="#c9ccd4" stroke-width="1.3"/>
<text x="545.0" y="74.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#14161f">Dataset</text>
<rect x="690" y="40" width="150" height="60" rx="6" fill="#3b5bfd" stroke="#3b5bfd" stroke-width="1.3"/>
<text x="765.0" y="74.5" text-anchor="middle" style="font-size:12.5px;font-weight:400;fill:#ffffff">Policy</text>
<polyline points="180,70 246,70" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="400,70 466,70" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="620,70 686,70" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<polyline points="765,100 765,135 100,135 100,104" fill="none" stroke="#3a3f4b" stroke-width="1.2" stroke-dasharray="4 3" marker-end="url(#arr)"/>
<text x="432" y="152" text-anchor="middle" style="font-size:10px;fill:#6b7180;font-weight:400">迭代缩小 Sim2Real Gap</text>
</svg>

<div class="seek" style="margin-top:2rem"><span><b>Seek</b>Scalability &amp; Training Efficiency</span></div>

<!--
这就带来了第三个信念：**Experience can be manufactured（经验是可以被人工制造的）**。既然现在 Agent 的能力已经很强，完全可以在物理仿真器里让 Agent 批量生成场景、操作轨迹与条件标注；而且在仿真环境里天然拥有“上帝视角（privileged information）”——比如可以直接读出碗到底有没有叠整齐，这使得数据采集与标注的成本大幅下降。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Simulation</div>

# Belief 3: Experience can be manufactured.

<div class="grid grid-cols-3 gap-4 mt-8 items-end">
<div class="figure"><img src="./assets/sim-robocasa.webp" style="max-height:9rem" /><div class="cap">Generated Scenes<span>e.g. RoboCasa, 2024</span></div></div>
<div class="figure"><img src="./assets/sim-curobo.webp" style="max-height:9rem" /><div class="cap">Expert Trajectories<span>e.g. cuRobo</span></div></div>
<div class="figure"><img src="./assets/sim-r2s2r.webp" style="max-height:9rem" /><div class="cap">Real2Sim2Real<span>e.g. Inspatio-R2S2R, 2026</span></div></div>
</div>

<!--
沿着这个思路衍生出很多实际工程路线：比如用 RoboCasa 这类方案批量生成多样化室内场景；用 NVIDIA 的 cuRobo 等运动规划库自动化产出无碰撞专家轨迹；同时也有大量 **Real-to-Sim-to-Real** 工作致力于对齐仿真与真机的视觉及物理分布，缩小迁移落差。过去很多靠人力堆砌的数据标注工厂，现在也正在快速转向基于仿真的自动化数据生产。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div class="statement-text">除了机器人数据，能否利用其他数据？</div>

<!--
再进一步追问：除了专门采的机器人轨迹，互联网上现成的海量非机器人数据，能不能也拿来帮机器人变强？
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Multi-task</div>

# Belief 4: Different experiences share underlying knowledge.

<svg viewBox="0 0 880 250" class="diagram" style="margin-top:0.4rem" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3a3f4b"/></marker>
<marker id="arr-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#3b5bfd"/></marker>
<marker id="arr-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#e8775a"/></marker>
</defs>
<g><rect x="20" y="125" width="90" height="32" rx="16.0" fill="#fff" stroke="#c9ccd4" stroke-width="1.3"/><text class="t-mono" x="65.0" y="146.0" text-anchor="middle" style="font-size:15px;fill:#14161f">o, s, l</text></g>
<polyline points="110,141 166,141" fill="none" stroke="#3a3f4b" stroke-width="1.2" marker-end="url(#arr)"/>
<rect x="170" y="70" width="210" height="140" rx="6" fill="#e9ecfe" stroke="#6b7ff5" stroke-width="1.3"/>
<text x="275.0" y="144.7" text-anchor="middle" style="font-size:13px;font-weight:400;fill:#2b44d6">Shared Backbone</text>
<rect x="520" y="14" width="170" height="30" rx="6" fill="#ffffff" stroke="#aab0bb" stroke-width="1.3" stroke-dasharray="4 3"/>
<text x="605.0" y="33.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#6b7180">Object Detection</text>
<polyline points="380,140 516,29" fill="none" stroke="#9aa0ab" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>
<rect x="520" y="60" width="170" height="30" rx="6" fill="#ffffff" stroke="#aab0bb" stroke-width="1.3" stroke-dasharray="4 3"/>
<text x="605.0" y="79.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#6b7180">Depth Estimation</text>
<polyline points="380,140 516,75" fill="none" stroke="#9aa0ab" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>
<rect x="520" y="106" width="170" height="30" rx="6" fill="#ffffff" stroke="#aab0bb" stroke-width="1.3" stroke-dasharray="4 3"/>
<text x="605.0" y="125.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#6b7180">Tracking</text>
<polyline points="380,140 516,121" fill="none" stroke="#9aa0ab" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>
<rect x="520" y="152" width="170" height="30" rx="6" fill="#ffffff" stroke="#aab0bb" stroke-width="1.3" stroke-dasharray="4 3"/>
<text x="605.0" y="171.0" text-anchor="middle" style="font-size:11px;font-weight:400;fill:#6b7180">VQA</text>
<polyline points="380,140 516,167" fill="none" stroke="#9aa0ab" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>
<rect x="520" y="212" width="170" height="32" rx="6" fill="#fdebe5" stroke="#e8775a" stroke-width="1.3"/>
<text x="605.0" y="232.1" text-anchor="middle" style="font-size:11.5px;font-weight:400;fill:#c8452a">Action Prediction</text>
<polyline points="380,145 516,228" fill="none" stroke="#3b5bfd" stroke-width="1.8" marker-end="url(#arr-blue)"/>
<line x1="712" y1="14" x2="712" y2="182" stroke="#c9ccd4"/>
<text x="724" y="102" text-anchor="start" style="font-size:10px;fill:#6b7180;font-weight:400">Training time objectives</text>
<text x="724" y="232" text-anchor="start" style="font-size:10px;fill:#6b7180;font-weight:400">Inference</text>
</svg>

<div class="seek" style="margin-top:0.4rem"><span><b>Seek</b>Generalization, Reliability &amp; Efficiency</span></div>

<!--
当然可以。互联网上有大批现成的多模态任务数据集：比如视觉问答（VQA）、目标跟踪（Tracking）、深度估计、物体检测（COCO 等）。这些知识在机器人决策时全用得上——判断手离水杯还有多远靠深度估计，分辨桌上哪个是苹果靠物体检测。把它们作为训练期的辅助目标（training-time objectives）和动作预测一起联合多任务训练，推理时只保留动作头，对泛化很有帮助。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Multi-task</div>

# Belief 4: Different experiences share underlying knowledge.

<div class="figure"><img src="./assets/fig-pi1.webp" style="max-height:17rem" /><div class="cap">π<sub>1</sub>, 2026</div></div>

<!--
这里可以看一眼刚刚发布的 **π1**（可以视为 π0.5 的后续演进）。除了基础的动作预测，它把多任务训练往深里又推了一步：同时让模型去推理下一个 subgoal、加入 video expert 预测未来画面，甚至引入了强化学习风格的 value 预测。背后的核心共识就是 **Multitasking is effective**——连 GPT 当年能跑通通用能力，很大程度上也得益于大量异构任务的多任务混训。
-->

---

<div class="kicker">03 / in search of generalization: data</div>

# What makes experience valuable：从更多，到更可复用

<div class="mt-5">
<div class="belief-row"><span class="no">Belief 1</span><span class="name">Scaling</span><span class="kw">Diversity — 更多</span><span class="desc">扩大经验的覆盖，带来泛化。</span></div>
<div class="belief-row"><span class="no">Belief 2</span><span class="name">Data Quality</span><span class="kw">Clarity — 更明确</span><span class="desc">标注意图，消除歧义，行为更可靠。</span></div>
<div class="belief-row"><span class="no">Belief 3</span><span class="name">Simulation</span><span class="kw">Production — 更廉价</span><span class="desc">经验可以被制造，获取成本更低。</span></div>
<div class="belief-row"><span class="no">Belief 4</span><span class="name">Multi-task</span><span class="kw">Reuse — 更可复用</span><span class="desc">不同经验共享知识，利用效率更高。</span></div>
</div>

<!--
小结一下数据演进的四个阶段：最早觉得“越多越好”（Scaling）；数据变多后发现质量混杂训不出好模型，于是用精细条件标注把歧义消掉（Data Quality）；为了兼顾“又多又好又便宜”，开始大规模借力仿真来批量制造经验（Simulation）；最后通过多任务共训把跨领域的视觉语义和物理知识复用进来（Multi-task）。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div><div class="tag">Take-away 2</div></div>
<div class="statement-text">学习大规模、可迁移的能力。</div>

<!--
总结成一句话：去学习大规模、而且跨任务可迁移的能力。
-->

---

<div class="kicker">03 / in search of generalization: summary</div>

# Part III Summary: Putting Our Beliefs Together

<div class="mt-8">
<div class="grid grid-cols-[2.6rem_1fr] mb-6"><span class="mono accent text-[0.75rem] pt-1">01</span><div><div style="font-size:1.3rem">Generalization can be inherited.</div><div class="muted text-[0.6rem] mt-1">人类已经训练出的理解、预测与推理能力，可以成为机器人泛化能力的来源。</div></div></div>
<div v-click class="grid grid-cols-[2.6rem_1fr] mb-6"><span class="mono accent text-[0.75rem] pt-1">02</span><div><div style="font-size:1.3rem">Experience can be manufactured.</div><div class="muted text-[0.6rem] mt-1">借助 Agent 与仿真，突破完全依赖人类示范的数据生产方式。</div></div></div>
<div v-click class="grid grid-cols-[2.6rem_1fr] mb-6"><span class="mono accent text-[0.75rem] pt-1">03</span><div><div style="font-size:1.3rem">Intelligence can be amortized.</div><div class="muted text-[0.6rem] mt-1">昂贵计算（agent）获得的解决方案，可以通过训练被内化，让未来的执行更快、更可靠、更廉价。</div></div></div>
</div>

<!--
把 Model 和 Data 两边的信念合在一起收个尾，正好对应三句话：
1. **Generalization can be inherited**：泛化能力不必从零学起，可以从 VLM 的互联网知识、视频模型的物理演化预测，以及思维链（CoT）推理中直接继承过来。
2. **Experience can be manufactured**：依靠 Agent 与日益成熟的物理仿真（Sim2Real），训练经验可以规模化制造，而不必完全卡死在人工遥操上。
3. **Intelligence can be amortized**：像 PEAR 这样靠大模型“想很久”才拿起一个水杯的 Robot-Use Agent，虽然推理昂贵，但可以把这些成功轨迹采集下来反哺轻量小模型，把高昂的思考成本“摊销”成快速、可靠、低成本的执行——这也正是大家讨论 GPT Astra 如何降本的方向。
-->

---
class: part
---

<div class="part-pill">Part IV</div>
<div class="part-title">What’s Next?</div>
<div class="part-quote">Per aspera ad astra.</div>



<!--
最后用几页稍微展望一下未来：聊完这些之后，这个行业到底还值不值得做，接下来还有什么机会？
-->

---

<div class="kicker">04 / what’s next</div>
<div class="tag">What do we believe now?</div>

<div class="mt-8 flex flex-col gap-6">
<div><div style="font-size:1.05rem">Intelligence can be transferred.</div><div class="muted text-[0.6rem] mt-1">人类积累的视觉、语言和物理知识，值得被机器人继承。</div></div>
<div v-click><div style="font-size:1.05rem">Experience can be generated.</div><div class="muted text-[0.6rem] mt-1">随着 Agent 和仿真的发展，经验的来源可能逐渐摆脱对人类示范的依赖。</div></div>
<div v-click><div class="accent font-bold" style="font-size:1.05rem">Intelligence should create its own experience.</div><div class="muted text-[0.6rem] mt-1">真正能持续成长的机器人，应当能发现自己不知道什么，并主动获取相应的经验。</div></div>
</div>

<!--
至少不用过分悲观。抛开少数尚未完全公开细节的闭源前沿模型不谈，在大家都能理解的技术路线里，机器人其实正在形成一个非常实在的 **数据飞轮**：策略模型自己在环境里产出海量运行轨迹，做对的留下来继续强化自己，出错的经人工或自动检查修正后变成更高质量的负反馈与新数据，实现 **model in the loop** 的滚动迭代。
-->

---
class: navy
---

<div class="kicker">05 / epilogue: ad astra</div>
<div><div class="tag" style="background:#3a2a35;color:#f0a58d">Epilogue</div></div>
<div class="statement-text">人类能够提供的经验是有限的，<br/>而世界是无限的。</div>

<!--
归根结底在于一个现实约束：人类能亲手示范提供的经验永远是有限的，而真实世界里待解决的场景几乎是无限的。
-->

---
class: navy
---

<div class="kicker">05 / epilogue: ad astra</div>
<div class="statement-text" style="font-style:italic;font-size:1.45rem">Intelligence begins with the experience of others,<br/>and grows through experiences of its own.</div>

<!--
所以长期来看，具身智能同样需要迈向自我进化：先从人类的示范经验起步，再在自己的持续交互与试错中不断成长。
-->

---
class: navy
---

<div class="text-center" style="font-size:2.6rem;font-weight:700">Thanks for Listening !</div>
<div class="text-center mono mt-6" style="font-size:0.65rem;color:#7d84a3">Q &amp; A</div>

<!--
今天的分享就到这里，欢迎大家交流提问，比如关于预训练、后训练细节或者前沿架构的看法都可以。

**Q1：如何看待浙大孙俊涵博士等提到“解决 JEPA”的工作？如果专门做小模型才是更本质的方向怎么办？**
专用小模型确实可以在单一榜上刷得很高——比如把 3B 的 VLM 砍掉中间语言部分、换成更小的视觉编码器，压成 0.3B 甚至 0.003B；之前也有工作讨论过 VLA 未必需要这么大。但把模型做小、刷高特定指标，并不等同于通用智能的提升，距离真正解决开放世界里的泛化问题还有本质区别。

**Q2：GPT-Ada 这类模型发布后，如果以后 VLA、WAM 甚至 RUA 都被新架构淘汰了，现在的积累会不会白费？**
我觉得不重要——不管未来架构变成什么样，高质量的数据以及围绕数据如何采集、标注、配比的 **know-how** 才是最核心、且完全可以跨架构迁移的资产。哪怕你运气再背，刚入坑 DP 就遇上 VLA、刚做完 VLA 又出了 WAM 和 RUA，你攒下的数据认知照样能直接迁移到下一代基座模型的训练里，这是只追热点的大厂未必掌握的东西。

**Q3：生物是在和环境无监督交互中学会动作的，能否把类似思路（RL）直接迁到机器人上？**
我主要做偏 BC / 基础模型路线，但从观察来看真实环境的 RL 有两大难点：第一是比监督模仿学习昂贵得多，必须把水杯重量、碰撞摩擦等物理交互仿真得足够逼真；第二是 **reward 函数极难设计**——一些真机打乒乓球、打网球的 RL 工作光奖励函数就写满半页纸，里面全是不可复用的特例规则，跟“学可迁移通用知识”的初衷反而相悖。至于现在 LLM 训练里常用的 GRPO 等，没有真正和动态物理环境连续博弈，更接近轨迹层面上的离线/半离线优化。

没有其他问题的话今天就到这里，我在顾家远老师的 SEA Lab 实验室做基础模型训练，目前也在和初创团队合作，会后欢迎线下继续交流，谢谢大家！
-->
