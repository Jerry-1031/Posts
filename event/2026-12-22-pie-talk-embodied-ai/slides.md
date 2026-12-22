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
洪沐天，这边听得到吗？可以的，听到了，你们那边看到有问题吗？没问题就好，OK，感觉时间也差不多，然后我们差不多可以开始今天的 Pie Talk 了，然后想要拍屏幕的也可以拍一下，在我们今天的 talk 开始之前，我稍微先叠个甲，就在我做 PPT 的时候，GPT-Ada 模型发布了，我就只能连夜修改这个 PPT，变成了大家如今看到的样子，也是被龙娘一脚踢飞了哈，对，你们相信机器人行业是被一脚踢飞了，但是 whatever，我们今天来讨论一下这其中的 know-how，就是机器人是如何发展到今天这样一个程度的，我也稍微统计一下，来听讲座的同学有多少是 CS 专业的，能举个手了解一下吗？OK，那有多少是具体从事，比如说机器人相关的之类的？OK，那我大概收到，懂你意思，我们今天大概主要的议程是这样的，我们今天前 10，分钟会给大家先介绍一下机器人这样一个问题，就是 the robotics problem，后面的时间，则会稍微更加深入一些，毕竟大家还有很多 CS 同学的，我们会从更加模型和更加数据的视角，来看这样一个机器人是如何走向泛化的，OK，那我们今天正式开始。
-->

---
class: part
---

<div class="part-pill">Part I</div>
<div class="part-title">Robots,<br/>from Programming to Learning</div>
<div class="part-quote">“For the things we have to learn before we can do them, we learn by doing them.”</div>
<div class="part-cite">— Aristotle, Nicomachean Ethics</div>


<!--
OK，首先我们今天的第一个事情，就是在前 10 分钟内让大家普及一下机器人的基本问题。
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
我们先来看一个最简单的机器人问题，这是在电脑模拟的环境，我们称之为仿真环境里面的 pick and place，具体来说，你的任务很简单，就是把左边的小方块移动到右边的盒子里面，它是比如说某一门课的作业之类的，它的实现非常简单，你只需要在仿真里面拿到物体的精确的位置，把你的机器人的夹爪移动到物体上面，关闭夹爪，再移动到另外一边释放就可以，这就好比把大象如何塞进冰箱里一样简单，从这样一个非常简单的例子里面。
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
我们大概可以看到机器人的基本问题，所谓机器人问题，就是在看到的世界，知道身体的状态，给定一个任务目标的情况下，决定你下一步的动作是什么，写成形式化，就是这样一个函数，输入你的 observation，state 和 language，最后输出你的一个 action，这是一个 straightforward 的定义。
-->

---

<div class="kicker">01 / robots: from programming to learning</div>

# 什么是<span style="text-decoration:line-through;color:var(--subtle)">机器人问题</span> 21 世纪的机器人问题？

<div class="mono" style="font-size:2.25rem;margin-top:7.4rem;color:var(--subtle);opacity:0.75;text-decoration:line-through;text-decoration-thickness:1.5px">program a = f(o, s, l)</div>

<div class="mono" style="font-size:3.3rem;margin-top:0rem;line-height:1.2">learn a ~ <span class="hot">p</span>(a | o, s, l)</div>

<!--
作为一个 21 世纪的学生，你当然会想到我们今天要用深度学习去解决问题，而不是硬着去编码，因为编码它不是智能嘛，今天我编码了一个机器人用来做 pick and place，明天让它拧个螺丝，它就不会拧了，这显然是不对的，那我们今天想着要通过深度学习的方式去拟合它，我们拟合的分布就是刚才的分布，在给定 observation，state 和 language 的情况下，去知道一个 action 的分布。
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
现在机器人的行业是怎么做的？主要来说一般是有两种范式，第一种是 behavior cloning，具体来说，我们会在人工上采集大量的这样一个 demonstration，我们称之为示范，我们告诉机器人在当前状态下怎么动，也就是把人类成功完成任务的视频输入这个模型，让它去拟合，这样就可以得到机器人模型，还有一种会更复杂一点，叫做强化学习，具体来说，这个模型需要输出 action 到一个环境，执行完这个 action 后，会对这样场景的变化进行一个打分，也就是称之为 reward，回到这个模型里，这样这个模型就可以知道自己的动作是好还是不好，总而言之，我们第一步是训练，训练完之后你就可以得到一个 policy，我们称之为，这其中的模型，我们称之为 policy，它就可以在一个你部署的环境里去输出 action 了。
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
但是问题也是很显然的，深度学习的基本问题就是泛化性，这个数据是有限的，但你机器人的任务几乎是无限的，比如说我们今天有工业型机械臂，也有偏科研或者家用的一些小型的机械臂，有的重达 5 吨，有的可能也就几千克，然后做的任务也不尽相同，有的是工业产线，有的是家庭场景中的 pick and place，我们真的需要把每个数据都训一遍吗？这毫无疑问是不现实的，因此来说，我们今天讨论的最主要。
-->

---
class: navy
---

<div class="kicker">01 / robots: from programming to learning</div>
<div class="muted" style="font-size:0.9rem;color:#b7bcd0">We need</div>
<div style="font-size:3rem;font-weight:700">Generalization</div>

<!--
最主要的问题就是泛化性。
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
既然说到泛化性，我相信大家都知道一个泛化得非常好的例子，毫无疑问就是我们今天的 ChatGPT，这个 Claude 我们就不讨论了，它不太像人类，对，我们今天讨论，我们就先从 GPT 的视角来观察一下它是怎么进行泛化的。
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
我们来看一下 ChatGPT 究竟改变了什么，首先，它统一了所有的任务，曾经来说，你会有专门的模型去做专门的事情，比如说我们会用 Google Translate 进行翻译，我们有 AlphaGo 会下棋，我们有 Wolfram Alpha，它会解数学上的积分，我都不知道现在还有多少人知道 Wolfram Alpha 这个东西，现在都是问 GPT，或者甚至你问豆包，我觉得它都能解，2022 年 GPT 横空出世之后，所有人都想到我们今天可以把这个题问问 GPT，因此，我们就把这个 ChatGPT Moment，定义为一个基础的通用模型出现，它可以解决所有问题，机器人行业现在的状况是什么？它是 GPT 这个样子吗？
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

<div class="text-[0.72rem] mt-10 leading-relaxed"><b>机器人</b>：每个任务要单独采数据、后训练<br/><span style="padding-left:3.6rem">缺少一个无需后训练、直接解决所有任务的通用模型。</span><br/><span class="muted">另：在我写稿的时候，skydive / gpt-ada 发布了（</span></div>

<!--
不是的，机器人今天的现状是，你所有的机器人在部署之前，基本上都要先经过一个额外的后训练，这个流程可能是这样，比如说今天我是一家工厂的老板，我想要部署一个给我拧螺丝的打灰机器人，我今天第一步的事情不是说我先拿到它的 API，然后直接开始用，而是说我要先收集大量的这样一个拧螺丝的数据，用它来进行一个机器人的 fine-tune，叫做后训练，然后才能有一个部署的过程，甚至于训练的过程也没有那么尽如人意，我今天在这个环境下后训练，可能明天搬到另外一个背景下，它可能就没有以前工作得那么好，它的 success rate 就会掉。因此，我们可以说机器人现在是没有一个这样通用的基础模型的，当然，昨天没有，今天有了，在我写稿的时候 GPT-Ada 发布了，打的就是这一块，无需后训练的这样一个基础通用模型，我也没办法，我也是没招了，然后就写上来了。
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
我们来看看 GPT 是怎么做到这样一个泛化性的，我们能在机器人上复制这样一个 GPT 吗？我们来拆解一下这个问题，当今世界所有的 learning problem，你基本上都可以拆为三个要素，分别是 task、model 以及 data，ChatGPT 的任务，大家都已经相对来说非常熟悉了，不管是在新闻还是在课上都看到过，它做的任务就是 next token prediction，输入前面的 token，它就可以吐出最后一个 token，模型，大家知道它是一个 LLM，我们更准确一点来说，它可能是一个 VLM，它可以读图，也可以读文字输入，最后它输出的就是语言的形式，最后，它训练的数据就是这样一个 image-text pair，或者就是纯 text 文本，机器人行业的话，我们是怎么复制它的？很简单，我们做的任务就是 next action prediction，它的形式是比较接近的，给定我们之前同样是图像的观测，机器人本体的状态以及语言的指令，让它输出后面的 action，模型上，比如说一个比较好的 baseline 是 VLA，它就是在 VLM 的基础上，再去加一个去理解这个动作生成的这样一个 expert，自然而然地，data 上我们也要加上这个 action 的部分，所以实际上来说，机器人的问题，我们可以把它做得和 ChatGPT 非常相似，那为什么机器人还没有这样一个 ChatGPT 出现？想必大家也都能猜到原因是什么，我们来对比一下两者的规模有多大的差异。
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
首先是模型，比如说以 GPT-6 Astra 为例，可能外界随便估一个参数，我们也不知道它到底是多大，我们估它可能是 10T，它里面可能是有 MoE，可能是有 loop transformer，可能是什么，我们都不知道它是怎么做的，作为 VLA 的一个比较好的 baseline，我们这里选 π0.5，它是 25 年 Physical Intelligence，发布的一个比较好的模型，它的大小是什么？它是 3B，我们换算成 T 的单位的话，它就是 0.003T，这就差了 5 个小数点了，规模上差距可以说相当之大，然后在数据上也是相似的，比如说 GPT 可能在超过 10T 的 token 上做训练，超过 1B 的 image，π0.5 最引以为傲的是自己在一个 1，万小时的数据上进行了一个大规模的预训练，换算成 GPT 的单位就是 0.01，单比这个 video hour 都可以差出来 3 个单位了，相对差得是非常之多，所以我们今天几乎可以得出一个结论。
-->

---
class: navy
---

<div class="kicker">02 / the chatgpt moment</div>
<div style="font-size:0.95rem;color:#b7bcd0">Generalization =</div>
<div style="font-size:2.5rem;font-weight:700">Better Model + Larger Dataset.</div>

<!--
我们想要有一个通用的、泛化的机器人模型，我们就需要有更大的模型，以及更大的 dataset，因此，这就引出了我们今天最主要要讨论的问题。
-->

---
class: part
---

<div class="part-pill">Part III</div>
<div class="part-title">In Search of Generalization</div>
<div class="part-quote"><i>What do we believe will lead us to general-purpose robots?</i></div>



<!--
就是 robotics scientists，他们是怎么去得到一个机器人泛化的模型的，我们要怎么做才能得到一个能够泛化的，general-purpose robot，OK，所以到目前为止，我们机器人的基本问题差不多就介绍完了，后面的内容可能会稍微需要一点大家 CS 相关的知识，我们的讲法会通过 belief 来串起来，我们说做科研最重要的就是你相信什么，你相信它能 work，它 work 了，那就是好事；它不 work，那你就要更新自己的认知，这就是 belief。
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
那我们就来拆解一下我们刚才所提到的子模块，首先就是模型，我们应该如何去呈现这样一个智能？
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
首先我们知道，现如今计算机模型基本上都是一个 encoder-decoder，或者 decoder-only 的这样一个基本的结构，我们这里为了方便大家理解，就硬是把它拆成了三个模块，首先前面有个 encoder，很简单，它就是把输入变为 token，翻译成机器可以理解的语言，然后再通过某种 backbone 来处理一下信息，最后通过一个 decoder 来输出你最后要的东西，当然实际上来说，backbone 和 decoder somehow，你也可以把它看作是一个吧，它要解决的问题，就是下面这个基本的 task，叫做 next action prediction，我们先从最基础的一个 belief 出发。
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
也就是 behavior cloning 这样一个定义本身，我们相信 we can learn to act by imitation，模仿学习。我们最重要的就是先模仿，怎么模仿？我们随便选一个，比如说可能很早期的一个架构，叫做 diffusion，我们在前面接一个这样的 visual encoder，后面接一个 U-Net，中间 denoise 几步，它就可以输出一段 action，非常简单，straightforward 的一个概念。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Diffusion Policy</div>

# Belief 0: We can learn to act by imitation.

<div class="figure"><img src="./assets/fig-diffusion-policy.webp" style="max-height:17rem" /><div class="cap">Diffusion Policy, 2024</div></div>

<!--
DP 就是这样做的，这篇论文叫 Diffusion Policy，它做的事情非常简单，就是我要用 diffusion 去生成 action，这个事情非常简单，但是简单的话，自然而然就会有其中的问题。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div class="statement-text">动作需要模仿学习，<br/>但关于世界的知识不必从零开始积累。</div>

<!--
动作当然是可以模仿学习的，但我们关于这个世界的知识，真的需要从零开始积累吗？比如说刚才提到这样一个 diffusion U-Net，它是一个随机初始化的 U-Net，它就没有任何对这个世界的理解。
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
因此人们就想到，目前来说训练得比较好的一个架构就是 VLM，因此这个 VLA 就出现了，所谓 VLA，其实就是在一个比如说 VLM 的 backbone 上，再去给它加一个 action expert，然后这个 action expert 可能是一个 DiT 的结构，它也可以去读到 VLM backbone 里的这样一个 token，或者说 KV cache，然后来进行一个自己的输出，它的好处很简单，我们利用了 VLM 内部的表征，它就可以有一个更好的原生的这样一个泛化性，至少我们的 belief 是，这样一个 understanding can transfer to action，按理来说，我今天比如说后训练它去抓一个苹果，它明天不可能就不认识这个梨了。那实际上。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">VLA</div>

# Belief 1: Understanding can be transferred to action.

<div class="figure"><img src="./assets/fig-pi05.webp" style="max-height:17.5rem" /><div class="cap">π<sub>0.5</sub>, 2025</div></div>

<!--
我们刚才所提到的这个 baseline π0.5 也是这么做的，大家可以先忽略前面上面有很多奇怪的预测任务，我们今天就主要讨论这样一个 action 的预测，这就是我们刚才提到的 action expert，然后它里面的这个 pre-trained VLM，可能就是一个比如说 PaliGemma 之类的结构，当然，在我做演讲的时候，前几天 π1 也发布了，我说我真是，做演讲什么都发布了，神了，OK，那这个 VLA 的架构结束之后，我们会想，既然机器人能够理解这个世界，它和完成一个任务之间，还会不会有其他的距离？人们想到，这其中是可以有距离的，这就引出了后面另外一个比较新的模型。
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
叫做 world action model，它的 belief 也很简单，从 understanding 到 predicting，或者说 we can learn to act by predicting，the world，具体来说，我们先看它的任务模式，可以观察到前面的输入是一样的，输入还是 observation，language 和 state，但是我们在输出 action 的同时，还增加了一个新的 o，它是什么？它预测这个世界在你的动作之后会怎么变化，这是今年的一个机器人的转变，我们希望机器人从理解这个世界，到能够知道这个动作的后果，我们认为这是 belief 上的进步。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">World Action Model</div>

# Belief 2: We can learn to act by predicting the world.

<div class="figure"><img src="./assets/fig-dreamzero.webp" style="max-height:17rem" /><div class="cap">DreamZero, 2026</div></div>

<!--
相应地，我们也可以看到一些比较类似的论文，比如说今年 3 月份的时候，NVIDIA 发了一篇论文叫做 DreamZero，它的思想很简单，比如说我们从中间的一个 Wan 2.2 的 video，diffusion model 开始，我们称之为世界模型，然后在上面接上你前面需要的各种 encoder，后面需要的各种东西，再进行一个大规模的训练，就得到了一个机器人的基础模型，这和 world action model 的名字是相似的，我们去掉 model 来看，一个是预测 action，一个是预测 future world，OK，那这样一个系统，首先来说，它其实确实非常繁重了，因为你训练机器人的模型的同时，中间要带一个巨大的 video diffusion model，同时还有一个更重要的问题。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div class="statement-text">知道世界会如何变化，<br/>并不意味着知道应该让世界如何变化。</div>

<!--
就是我们知道世界会如何变化，但我们并不知道应该如何让这个世界变化，你在执行一个动作的时候，你可以 planning，说我今天要先拿这个再拿那个，我们知道这个世界会在我们的动作下如何变化，不等于我们知道应该让它如何变化，因此，现在在 agent 的帮助下，机器人行业迭代也是非常快，在大概 11 月份的时候。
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
就迎来了机器人的下一个热点，叫做 robot use agent，实际上来说，它现在就是一个 VLM 了，它甚至连 action expert 都不要了，为什么这么做？因为我们要的就是其中的 thinking 的过程，那哪里有 thinking？自然就是在我们现在所用到的 agent 里，它会有这个 thinking 的模块，因此来说，我们就一通乱砍，砍得只剩我们现在最熟悉的 VLM 的架构，同样输入你的 observation，language 和 state，最后再以文字的形式去输出 action，比如说这个手部可能就是 +0.1、+0.2，+0.1 这样一个位置，我们这里也选一篇比较典型的论文。
-->

---

<div class="kicker">03 / in search of generalization: model</div>
<div class="tag">Robot-Use Agent</div>

# Belief 3: We can learn to act by reasoning about the world.

<div class="figure"><img src="./assets/fig-pear.webp" style="max-height:17rem" /><div class="cap">PEAR, 2026</div></div>

<!--
是 PEAR，这个是 MIT 的韩松老师最新发布的一篇论文，甚至于这篇论文发完一两个星期，什么 PEAR-Go、什么 Fast-RUA，什么都出来了，现在有 agent，大家做得也非常之快，对，它主打的能力就是泛化性会比较好，比如说它可能选用的模型是千问 27B，千问 4，我们做一个 fine-tune，比如说在 robot 常见的 dataset，RoboTwin、LIBERO、RoboTwin Plus，LIBERO-Plus 等等上面，我们能达到一个大家所熟知的成功率，比如说都能刷到 98、99，同时，我能有一个比较好的泛化性，可能在一个真正 unknown 的 scene，一个没有见过的场景上，比如说他们的模型可以到 30、40，50 的成功率，但 VLA 可能就会瞬间掉到 0%，world action model 也会掉到 0%，OK，所以我们就通过这样一条线，串起了我们今天所认识的机器人热点讨论到的所有模型。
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
OK，我们来稍微整理一下我们目前所知道的所有事情，我们最开始的 belief 是模仿学习本身，我们就用一个大家都所熟知的 diffusion，model 去做一个动作的生成，第二步，我们是要理解你的视觉的内容或者任务的内容，我们希望充分地利用上这个 vision language，model 里面的 internal representation，利用已经认识的一个世界，防止它出现一个非常不好的泛化的情况，我们在理解之后，在今年 3 月份，我们又走进了预测这样一个热点，我们不仅希望它能理解你的任务，还希望它能预测任务背后带来的结果，最后就是我们今年 11 月份来到了新兴热点，推理。我们希望在机器人推理运行过程中，也能充分运用上这些推理的过程，我们稍微回顾一下刚才像 PEAR 这样一篇论文。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div><div class="tag">Take-away 1</div></div>
<div class="statement-text">我们试图从不同的基础模型中，<br/>继承不同形式的泛化能力。</div>

<!--
具体来说，就一件事，我们希望从不同的基础模型中，去继承一个不同形式的泛化能力。
-->

---
class: navy
---

<div class="kicker">03 / in search of generalization: model</div>
<div style="font-size:1.75rem;font-weight:700;line-height:1.5">We want a robot that<br/>thinks like an <span style="color:#ff8a5c">agent</span>,<br/>predicts like a <span style="color:#ff8a5c">world model</span>,<br/>and acts as fast as a <span style="color:#ff8a5c">policy</span>.</div>

<!--
或者说，we want a robot that thinks like an，agent, predicts like a world model,，and acts as fast as a policy，从我们最新的 robot use agent 的结果来看，我觉得前两个基本上已经被解决得差不多了，最后这个速度的快慢的话，从一些工程上的程度来说，还有距离，但是这个其实也快差不多了。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: model</div>
<div class="statement-text">架构决定了模型如何计算，<br/>但这些能力究竟从哪里学来？</div>

<!--
但是问题在于，架构决定了模型如何计算，但这些能力究竟应该从哪里来？那很显然，我们今天也知道。
-->

---
class: navy
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization</div>
<div class="text-center" style="font-size:4.2rem;font-weight:700">Data</div>

<!--
深度学习更重要的一个话题，就是 data，就是你的数据，我们几乎可以说，你有好的数据，就一定能训出好的模型；你只有好的模型，没有好的数据，那就是巧妇难为无米之炊，欢迎来到我们的下面半个部分。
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
就是如何去得到一个训练机器人的数据，什么样的数据才是能够训出好的机器人的。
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
首先，我们还是从最基础的，最 straightforward 的 belief 开始，也就是你需要泛化，就需要更大的 diversity，我们从第一性原理的角度去思考，既然模型只能学会它经历过的东西，最直接的办法就是我们让它什么都学一遍，我们甚至说得极端一点，像 ChatGPT 这样的模型去做了一个大规模的预训练，它就是人类史上最大规模的 overfit，因此来说，我们现在的目标就是要扩大这个数据的采集的分布。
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
有什么数据是我们在机器人行业中会利用到的？最简单的肯定就是机器人本身的数据，一般来说的做法就是机器人遥操，比如说我们会有人类去操作一台机器人，它记录下自己所有时刻的视频的输入，语言的指令、执行的动作，就可以得到机器人训练的 image-text-action pair，右边是随着 world action model，也就是视频预测模型所火起来的一类数据，就是人的 ego 数据，ego 就是自己的，就是从我自己的视角看到的这些数据，因为它其中也包含了一些运用到操作物体的过程，介于其中间，人们还提出了另外一种数据采集方式，我们称之为 UMI，这个 UMI 是 Stanford 在 2024 年提出的一个东西，你看到它介于人类和机器人中间，它只是让人手拿一个夹爪，因此它的数据采集会相对来说比较容易，这个数据表示可能也不一定完全是符合机器人的，因为你手的关节运动方式和机器人都有区别嘛，但我们这些思想就是，我们要尽可能地简化机器人数据采集，扩大数据的分布，然后我们来看一个模型训练的案例。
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
比如说，今天假如我们想训一个大规模的模型，我们会用到什么数据，这个数据怎么配比？具体来说，我们可以构建一个数据金字塔，比如说最直接、也是最顶上的，是最稀少的数据，机器人采集的数据，这部分数据非常昂贵，因为你想，我需要把一个车移动到某一个位置，再去采集，这是非常麻烦的事情，往下就是其他的数据，比如说我们刚才提到的人手的数据，UMI 的数据，再往下，甚至有广泛的互联网视频的数据，也是想要利用上这样一个通用的基本能力。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div class="statement-text">What about mixed data quality?</div>
<div class="lead mt-4">有的人用左手抓，有的人用右手<br/>有的人快，有的人慢<br/>有的人会停顿，有的人不会<br/>…</div>

<!--
但数据越来越多，我们自然而然也会想到另外一个问题，就是数据的质量怎么办？有的人喜欢用左手抓，有的人喜欢用右手抓，有的人做事情很快，有的人做事情很慢，有的人在机器人操作的时候中间会停顿，有的人不会，这样一个参差不齐的数据，我们也没有办法训出一个很好的模型。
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
因此我们这里想提出一个问题，同一个指令是存在多种合理的行为的，这对机器人而言比较重要，比如说，我今天想要绕过一个柱子去拿一个物体，我可以从上面绕，也可以从下面绕，如果模型学到的是从中间走，它被模式平均了怎么办？或者模式崩塌了，我只学到一个行为怎么办？我所有的行为都是同一个，这也不利于我们机器人的学习，这就要引出 data quality 相关的 belief。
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
就是 better conditions make better behaviors，我们来看一下这个 case，比如说在没有标注的情况下，我们的模型确实像刚才提到的，不知道从上面走还是从下面走，但我们可以有一个标注，我告诉它，我今天就要你从上面绕，这样一个指令就没有歧义了，相似的场景。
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
相似的标注可以发生在很多地方，比如说数据采集的时候，会有 subgoal 的问题：我有三个碗，我应该先拿哪一个？还有动作速度的问题，还有机器人控制的问题，比如说有些机器人跟踪很准，我今天发一个指令到这，它马上就到，有的跟得比较慢，可能要 1 秒多才到，这些都是可以作为隐藏的变量标注出来的，它有助于模型更好地学习，同时也控制了数据的质量。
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
我们举一些例子，比如说现在就有很多论文，它会大规模去做精细化的数据标注，同时，模型想要利用上这些能力，也可以做相应的预测，比如说像 π0.5，我们刚才提到的一个比较好的 VLA baseline，它的一大特色就是做这个 subgoal prediction，不仅训练机器人输出 action，同时需要训练它能够做出 subgoal，然后我个人的训练的感受就是，subgoal 带来的提升确实是非常之明显的，甚至说你对着 π0.5 把这里的 subgoal 做好，基本上就可以复现出差不多的性能。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div class="statement-text">谁来为海量数据提供这些条件？</div>
<div class="lead mt-3">条件越具体，动作越容易生成；但系统对条件的依赖也越强。</div>

<!--
我们现在是既需要大规模的数据，又需要高质量的数据，那谁来提供这些数据？比如说我们就以 GPT 为例，它可能要训 100 万个小时，我们总不可能有一个人站在一个机器面前采，100 万小时的数据，这几乎是不现实的。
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
我们具体来看一下第三个 belief，就是 experience can be manufactured，因为我们知道，现在 GPT Astra 出来之后，甚至 Astra 出来之前，agent 能力就已经非常之强了，因此我们可以在计算机仿真的环境中，去做一个大规模的场景和运动轨迹的标注，同时因为你是在仿真里面，你会有比较好的 privileged information，我可以检测到这个碗是叠好了还是没叠好，这样来说，数据标注的成本就会降低很多，会简单很多，因此人们就想到了。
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
我们可以做大规模的数据采集，其中包括了这样一些工作，比如说生成场景，像 RoboCasa 就自己去标注了很多场景，包括现在有很多工作都在做场景的生成，其次是轨迹的生成，我们这边可能会用到 NVIDIA 的一个库叫 cuRobo，它可以比较好地帮你去做一个机器人控制轨迹的规划等等，然后同时，现在有很多 real-to-sim-to-real 的工作，具体来说，我们要对齐机器人的仿真和真机的数据，让它们是同样的分布，这其实还是比较关键的，因为机器人部署是有非常多的问题，我们今天可能没有逐一去介绍，最后，除了机器人数据。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div class="statement-text">除了机器人数据，能否利用其他数据？</div>

<!--
我们还能不能利用上其他的数据？充分利用数据也是非常有必要的。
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
当然是可以的，事实上来说，我们在互联网上有很多其他任务的数据，比如说我们有 VQA，比如说有视觉的 tracking，比如有深度预测，比如说有物体检测，比如 COCO，那实际上来说，这些都是可以被机器人训练所拿来使用的，为什么？因为知识是可以迁移的，我今天预测手和物体大概有多少的距离，你确实可以用到比如说深度预测的知识，我今天要拿的是碗还是苹果，就可以用到 object detection 相关的知识，我们可以把它作为一个 training-time objective，来让机器人去做一个 multitasking，这样对于它的机器人的动作是有相当大的帮助的。
-->

---

<div class="kicker">03 / in search of generalization: data</div>
<div class="tag">Multi-task</div>

# Belief 4: Different experiences share underlying knowledge.

<div class="figure"><img src="./assets/fig-pi1.webp" style="max-height:17rem" /><div class="cap">π<sub>1</sub>, 2026</div></div>

<!--
我们这里回到 π 系列，我们这次用的是 π1 这个模型，是 π0.5 这个 baseline 的进化，刚刚发布的这样一个模型，大家可以看到，除了动作的生成以外，还有什么任务？它有 reasoning 相关的任务，它可以 reason 出我下一步要做的 subgoal 是什么，比如说它还会有视频预测的任务，它可能中间会有一个 video expert，也可以做出后面的视频预测，甚至来说，它还有一个 value 的预测，value 可能要涉及到一些强化学习的知识，我们这边就不做展开了，总而言之，我们这里的思想就是 multitasking is effective，有非常多的论文都证明了这一点，让机器人去做一个 multitasking 是非常有用的，甚至于说 GPT 这样的 model 之所以能 work，很大程度上也是因为 multitasking。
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
OK，我们来总结一下数据层面我们现在有什么认识，我们最一开始的 belief 就是更多就是更好，其次，我们在数据更多之后发现训不出模型，我们就希望开始有更好的数据质量，通过精细化标注的方式，第三，就是我们既然需要又多又好的数据，这个数据就不能太贵，它就只能是一个比较廉价的数据，因此来说，现在仿真产业可以说是相当的发达，像在之前，中国可能有非常多的数据标注工厂，现在主要都转向了这种 simulation-based，最后就是 multitasking，我们希望把各种各样的数据都能利用起来，让数据是更可复用的，这就是我们在 data 上面的主要的 belief。
-->

---
class: statement
---

<div class="kicker absolute" style="top:2rem">03 / in search of generalization: data</div>
<div><div class="tag">Take-away 2</div></div>
<div class="statement-text">学习大规模、可迁移的能力。</div>

<!--
总结为一句话来说：学习大规模，可以迁移的能力。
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
最后，我们希望把我们的模型和 data 的 belief 放在一起来讲述，我觉得可以总结为以下几个，首先，泛化性并不是凭空而来的，我们可以通过 VLM 对互联网知识的认知，可以通过 video model 对世界的预测能力，以及 CoT 这样一个 thinking 的能力，得到其中的泛化性，这是模型层面，数据层面，experience can be manufactured，现在仿真产业也非常发达，真机和仿真的 gap 只会越来越小，现在 real-to-sim-to-real 相关的论文也是非常多，最后，intelligence can be amortized，这里 amortize 是什么意思？很简单，比如说像 PEAR 这样一个 robot use agent，它可能今天拿一个水杯，它要思考非常久，它有一个 extra long 的 thinking process，但很显然这个任务没有这么难，因此，我们希望把这样一个采集出来的轨迹，进一步用来训练后面的模型，让它更快，更可靠、更廉价，这也就是大家所讨论到的，比如说 GPT Astra 如何去降成本的一个问题。
-->

---
class: part
---

<div class="part-pill">Part IV</div>
<div class="part-title">What’s Next?</div>
<div class="part-quote">Per aspera ad astra.</div>



<!--
最后，我们也希望展望一下未来，我们后面还有什么可以做的？具身行业是不是所谓被一脚踢飞了？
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
我觉得也不太至于，我们回顾一下我们现在 believe 的内容，现在我们处于一个什么进度？至少抛开 OpenAI 内部我们人类已经无法理解的模型以外，在我们能理解的部分里，机器人正在进入一个非常大的飞轮，它会产出大量的轨迹，可以用来训练自己，再有正确和错误的轨迹，错误的轨迹我们可以修正，然后形成一个 model in the loop 的这样一个迭代，model in the loop 就是说，我自己产的数据，再拿来人工修改一下，把它变得更好，再训自己之类的。
-->

---
class: navy
---

<div class="kicker">05 / epilogue: ad astra</div>
<div><div class="tag" style="background:#3a2a35;color:#f0a58d">Epilogue</div></div>
<div class="statement-text">人类能够提供的经验是有限的，<br/>而世界是无限的。</div>

<!--
总而言之，我们想说的事情很简单，在机器人行业，我们能提供的经验是非常有限的，但是机器人所需要做的事情，我们所期待它做的事情，几乎是无限多的。
-->

---
class: navy
---

<div class="kicker">05 / epilogue: ad astra</div>
<div class="statement-text" style="font-style:italic;font-size:1.45rem">Intelligence begins with the experience of others,<br/>and grows through experiences of its own.</div>

<!--
所以说，我们很有可能也是要面临 RSI 降临，intelligence begins with the experience，of others, and grows through experiences，of its own。
-->

---
class: navy
---

<div class="text-center" style="font-size:2.6rem;font-weight:700">Thanks for Listening !</div>
<div class="text-center mono mt-6" style="font-size:0.65rem;color:#7d84a3">Q &amp; A</div>

<!--
我们今天的 sharing 就到此结束，thanks for listening，大家有相关的问题都可以问我，对，有相关的问题都可以问我，比如说你们自己在做的预训练，后训练等等之类的，（现场提问：浙大的孙俊涵博士说自己解决了 JEPA，对此怎么看？ 万一更小的模型本质上是对的呢？）我觉得不重要，是这样的，你模型当然可以越做越小，专用模型当然可以越做越小，比如说我现在一个比较好的 baseline 的 VLM 可能是 3B，我当然可以把它压缩到 0.3B，甚至 0.003B，我只要把中间 language 的 model 删掉，我甚至把前面的 vision encoder 也换成一个更小的，vision encoder，我当然可以越做越小，但是没有意义，我越做越小，它不代表它智能就会变得越来越好，我刷榜当然也可以刷得更高，比如说 Saining Xie 下面的同学发过一篇论文，就说其实你们都错了，VLA 根本不用这么大，他做了比如说 0.3B 甚至 0.003B 的模型，这就意味着它能解决机器人问题吗？它显然不是，我的看法是这样的，（现场提问：GPT-Ada 出来之后，还看好具身行业吗？ 万一 VLA、WAM 甚至 RUA 都是错的呢？）我先给出我的结论：不重要，VLA 也好，world action model 也好，robot use agent 也好，甚至以后可能是完全全新的一套架构，都不重要。为什么？因为你最后一定会需要一个非常好的 data 去训练它，同时你在 data 当中还包含了大量的 know-how，这个数据本身就包含了比如说你对于机器人的，思考是怎么进行的，如何训出更好的机器人模型，它会有一套你的认知，换言之，假设你是一个非常倒霉的人，两年前刚好在 VLA 出来之前入坑了 DP，你在 world action model 之前发布了自己 VLA 的论文，在 robot use agent 出来之前发布了自己的，world action model，但你还是可以把自己的知识迁移到这样一个 LLM 的训练上来，所以不重要，你有很多你的 know-how，是大型的厂商或者其他的公司不知道的，对，我的看法是这样的，感觉确实普遍悲观，但是大家的 know-how 还是非常重要的，做科研最重要的是 know-how 和 belief，我看到有很多工作会对一些动作有很详尽的解释，但是我们考虑现实里的生物，在学习动作的时候，是不断在与世界交互的，很多过程都是无监督的，你认为我们能否把这种更无监督的，跟世界实时互动的学习方式迁移到机器人上？所以你想讨论的就是 reinforcement learning，RL 这个事情吗？OK，我的看法是这样的，虽然说我自己 RL 的经验没有那么多，我并不是做 RL 的，我的看法是这样，首先，RL 确实本身会比 SFT，或者说现在 behavior cloning 这样一个模式更昂贵，因为你需要造很多的场景，保证它的交互是足够仿真的，比如说你今天必须要保证，我这个杯子拿得起来就是拿得起来，然后它重量是多少，扔出去之后摩擦是多少，仿真环境会相对来说更难构建一些，比这个成本更重要的问题是，它非常难做，什么意思？因为你知道，做真正的 RL 是需要有一个 reward 的，这个 reward 的定义可以说是非常难，比如说，我们就以我可能去年或者今年早期看到的一些论文为例，你可能看到一些人用 RL 的方法做到了真机打网球，真机打乒乓球，claim 自己打得非常好，那他们 RL 的 reward 是怎么设计的？你会看到他的 reward 一项一项一项一项一项，列了一整页，可能半页，比如说球拍到球的距离，然后什么时间要打到球等等之类的，你会发现这里有大量人工需要去 teach 的事情，这个事情几乎就是不可复用的经验，它和我们 behavior cloning 的基本逻辑是违背的，我们 behavior cloning 这边，LLM 这边希望学习到可迁移的知识，但 RL reward 这里用到了非常多几乎就是不好做的东西，对，这是仿真 RL，还有另外一个问题，可能你也会想到，比如说你现在训 LLM 可能也会用到 RL，但我个人可能会把它称之为一种伪 RL，因为它没有真的在和一个环境交互，你可能只是在 trajectory 里面去做了一个比如说，GRPO 也好，或者现在可能用 MOPD 之类的等等，它可能不一定称之为真 RL，我的看法是这样的，还有问题吗？有问题可以举手，OK，我觉得如果没有问题的话，那我们今天 sharing 差不多就到这里为止，如果有想来加我的，也可以来加我，有问题也可以私下交流，然后宣传一下我们实验室，我现在是在顾家远老师的 SEA Lab 实验室，做的是基础模型的训练，也是在和一家初创公司一起合作，有需要私下问我的问题也可以问我，我们今天这个 sharing 就到此为止，好，谢谢大家！
-->
