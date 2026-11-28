---
title: Jack Clark IMF 演讲：奇点已经开始
lang: zh
aliases:
  - AI 学习/Jack Clark IMF 演讲 · 奇点已经开始
speaker: Jack Clark（Anthropic 联合创始人）
event: Per Jacobsson 基金会年度讲座，2026 IMF/世界银行年会
location: 泰国曼谷
date: 2026-10-17
created: 2026-10-22
updated: 2026-11-27
tags:
  - AI
  - Anthropic
  - AI政策
  - 经济学
  - 奇点
  - 演讲笔记
---

<p class="lang-switch"><a href="/talks/jack-clark-imf-lecture">English</a></p>

# Jack Clark IMF 演讲：奇点已经开始

> [!info] 基本信息
> - **演讲题目**：*Inside the Event Horizon: Why Everyone Should Take AI Progress Seriously*。"事件视界"原是黑洞的概念，指一旦越过就再也回不了头的边界。标题的意思是我们已经身在视界之内，所以每个人都该认真对待 AI 的进展。
> - **场合**：Per Jacobsson 基金会年度讲座，2026 IMF/世界银行年会，曼谷，2026-10-17 15:00–16:15（当地时间）
> - **演讲人**：Jack Clark，Anthropic 联合创始人。IMF 日程上写的头衔是政策负责人（Head of Policy），路透社的报道称他为公共利益负责人（head of public benefit）。
> - **开场与主持**：IMF 副总裁 Nigel Clarke 以基金会会长的身份致开场辞，主持人是基金会主席 Raghuram Rajan。据 Techsauce 报道，Clarke 提到这个讲座办了 62 年，还是第一次请一家成立不到 5 年的公司的创始人来讲。
> - **听众**：各国财政部长、央行行长和经济政策制定者，而不是 AI 研究者
> - **全文**：Clark 在自己的周刊发布了讲稿 → [Import AI 477: In which I tell the IMF the Singularity has begun](https://jack-clark.net/2026/10/19/import-ai-477-in-which-i-tell-the-imf-the-singularity-has-begun/)。他说明现场有部分即兴内容没有收录，所以下文凡是讲稿里没有、只见于现场报道的内容，都注明了出处。

## 一句话总结

> [!abstract] TL;DR
> **2026 年的种种迹象表明，"奇点"已经开始**：AI 正从工具变成能自己做出科学发现的研究者，并且已经在参与研发下一代 AI。它可能带来巨大的经济增长（在 Anthropic 推演的"极端"情形下，美国 GDP 到 2030 年可达 **44 万亿美元**），也带来严重的风险。萨根设想人类还有几十万年去学会审慎，Clark 说我们**只有短短几年**。他认为最难、也最可贵的品质是**克制**：用好 AI 的基础设施要抓紧建，但技术本身要放慢、稳着来。

---

## 1. 开场：Clark 是谁

- 经历：先当记者（专门报道数据中心）→ 2016 年加入 OpenAI → 后来联合创办 Anthropic。
- 他说自己在 AI 这件事上身兼三职：**讲故事的人**、**亲手推动它的人**、**向外界解释它的人**，并且对这三重责任都很看重。
- AI 已经在影响国家安全和全球经济，而它自身的发展还在加速。

## 2. 核心论点：奇点已经开始

- 引用科幻作家 **Vernor Vinge 在 1993 年的预言**：一旦比人更聪明的智能开始推动技术进步，进步就会自己越跑越快。这个转折点就是所谓的"奇点"。
- Clark 认为，**2026 年已经拿出了"令人信服的证据"**：AI 正在全面加快科学研究的速度，而不只是在某个小领域里有用。
- 关键变化：AI 正在成为**新知识的发现者**、**科学进步的推动力**，并且**已经在为自身的研发出力**。

## 3. 证据：AI 已经站到科学最前沿

| 领域 | 证据 |
| --- | --- |
| **软件开发** | AI 写代码已经超过大多数软件工程师。Clark 说，Anthropic 的研究员现在写出的代码量，是公司成立头四年的**将近 10 倍**。现场幻灯片上的数字据 Techsauce 报道是 9.3 倍；Anthropic 另一篇研究给出的是 8 倍 |
| **网络安全** | 写代码的能力上去了，攻击和防御两边都跟着变强，双方展开了一场竞赛 |
| **数学** | AI 被用来为多个悬而未决的难题提出解法：**纳维-斯托克斯方程**（千禧年大奖难题之一）、**雅可比猜想**、几个 **埃尔德什问题** |
| **生物** | AI 能从零设计病毒、找出候选药物，其中一些 AI 设计的药物已经进入试验 |
| **机器人/实验室** | AI 越来越多地自己操作实验设备，加快了电池、燃料电池等方向的研究 |

### 能力测评分数的飞跃

| 测评 | 刚推出时的最高分 | 现在的最高分 |
| --- | --- | --- |
| Humanity's Last Exam（"人类最后的考试"） | 8%（2025 年 1 月） | **67.7%**（Claude Opus 5.5） |
| FrontierMath（高难度数学题） | 2%（2024 年 11 月） | **94%**（讲稿没有点名模型，Techsauce 称是 GPT-6 Astra） |
| TheoPhysEval（50 道未公开的理论物理题） | — | **98%（49/50）**（GPT-6 Astra），见下 |

> [!example] 理论物理题的小插曲
> 物理学家 Suvrat Raju 说，GPT-6 Astra 一开始拿了接近九十分。后来专家发现，**模型说"答案有错"的那些地方，其实是专家自己写的参考答案错了**。把答案改正之后，它的得分升到了 98%。也就是说，AI 不只是会答题，已经开始反过来纠正人类专家。

- 据现场报道（讲稿未收录），Clark 还展示了大约 **100 张 AI 进步曲线图**，想说明进步是全面的、而且在加速，不是个别现象。
- 同样据现场报道，他把 Claude、ChatGPT、Gemini 这类系统称为 **"虚拟通才"**（virtual polymath）：哪个领域都能上手的全能型研究助手。

## 4. 为什么"创造力"是关键信号

- 前沿科学比的是**创造力**，而创造力一直被看作 AI 最难攻下的能力之一。
- 如果 AI 能在科学上创造性地解决问题，说明它的本事**能举一反三、迁移到别的领域**，包括 **AI 研究本身**，这就可能让创新出现**爆发式增长**。

## 5. 科学、增长与经济

- **"好点子越来越难找"**：过去大约半个世纪，研究人员越来越多，但每个人的研究产出反而在下降。
- AI 可以让任何一个问题上的研究人手变成原来的**成百上千倍**，而且培养它们比培养人快得多。培养一位人类专家要 **10–15 年、花费数百万美元**。
- 联合国教科文组织估计，全世界大约有 **1000 万名科学家**。Clark 的问题是：如果有 **10 亿甚至 100 亿个虚拟科学家**和他们一起工作，会发生什么？

### Anthropic 的经济情景推演（Econ Scenario Explorer v1.0，2026 年 9 月）

| 情形 | 假设 | 2030 年美国 GDP | 比没有 AI 时高出 |
| --- | --- | --- | --- |
| 温和（Modest） | AI 的影响和当年的互联网大致是同一类 | 34.1 万亿美元 | 1.6% |
| 显著（Substantial） | 到 2030 年，AI 能胜任一半的知识型工作 | 36.3 万亿美元 | 8.3% |
| **极端（Extreme）** | AI 在绝大多数知识型工作任务上比人更高效 | **44.4 万亿美元** | **32.4%** |

金额按 2025 年价格计算。Clark 在讲稿里只引用了 44 万亿这一个数字，这张表来自 Anthropic 的情景页面。

> [!warning] 注意
> Anthropic 强调这些是**情景推演**，不是**预测**，并提醒实际结果可能相差很大。"极端"也不等于"最好"：在同一个情景里，知识型工作者的工资到 2030 年下降超过 10%，失业率高于一般经济衰退时的水平。
>
> Clark 自己在演讲中也说，44 万亿这个数字"听上去很离谱"（据路透社）。另据 Startup Fortune 转述，他的判断是：**AI 的能力会进步得很快，但真正普及到整个经济，可能比乐观者想的更慢、更乱**。

- 据 Startup Fortune 报道，他还对政策制定者说：增长一旦到来，会出现很多"今天想都不敢想的政策选项"，各国**要准备好投入真金白银**。讲稿和路透社的稿件里都没有这两句。

## 6. 提前为 AI 的好局面做准备

1. **算力和电力**：Clark 说，他花了十年劝各国政府建电厂、建数据中心、打造 AI 供应链，但听进去的人很少。现在算力集中在**美国、中国，以及越来越多的中东国家**，而且价格还在涨。
2. **现实世界的基础设施**：下一阶段的主角是机器人和科学仪器，各国需要**实验室、测试设施和仪器设备**。不然，"在现实中做实验"就会成为卡脖子的环节。
3. **不同国家的机会**：
   - 发达国家：让现有的科学家效率更高。
   - 出口原材料的发展中国家：可以建起**人类和 AI 科学家一起工作的实验中心**，在产业链里往上走，实现**弯道超车**。
4. **成果落地的瓶颈**：如果一次只能测试几种药，发现再多也没用。必须加快把研究成果送进**医院、工厂和田间地头**。

## 7. 人类必须做出的选择

> [!question] 两个选择，和一个提醒
> 讲稿里明确编号的选择有两个：
>
> 1. **把这项技术引向哪里？** 不能放任 AI 在没人看管的情况下做科研。**生物研究**最需要严格的人类监督和公开透明。像 Anthropic 这样的公司，还得决定对 **"让 AI 去研发 AI"** 这件事管到什么程度。Clark 坦言，哪些实验可以交给 AI 做，目前还没有明确答案。
> 2. **AI 做的事，人需要理解到什么程度？** AI 给出的数学思路越来越有创意，人要理解到什么程度？AI 设计出的科学仪器，我们需要弄懂它的原理吗？
>
> 讲稿临近结尾还有一段以"最重要的是"开头：**我们敢不敢想象一个完全不同的世界？** 历史上，技术一次次突破了看似不可能逾越的极限。Techsauce 的报道把它和前两条合称"至少三个决定"。

- **滥用的风险**：同样的科研能力，也可能被用来制造**生物武器和网络武器**。

## 8. 建议与结论

- ✅ **用好 AI 的基础设施要抓紧建**（电力、数据中心、实验室、机器人），**但 AI 技术本身要慢慢来、稳着来**，把节奏控制住。
- ✅ 为这项技术和研发它的公司，制定**非同寻常、足够严格的规则**，包括对 AI 公司的监管。政府、科学家和 AI 公司要一起参与。
- ✅ **现在就投资科研能力**。
- ✅ 分清楚 **AI 能做什么** 和 **人类应该允许它做什么**。
- 据 Crypto Briefing 在演讲前的预告文章，他在 2026 年 9 月接受媒体采访时还提过两条具体主张：一是**监管要能被外界核实**，让监管者和公众能确认 AI 公司确实守了规矩；二是**强制性的安全措施**，比如能可靠地一键关停失控 AI 的"紧急开关"。预告文章没有说明是哪家媒体的采访。

> [!quote] 结尾：暗淡蓝点
> Clark 说 AI 是人类造出来的最重要的技术，并引用了天文学家**卡尔·萨根的《暗淡蓝点》**：萨根设想，人类还有**几十万年**的时间去学着变得更明智、更审慎。而 Clark 说，我们现在只有**短短几年**。他相信，只要我们足够认真地对待 AI，人类是能应对这个挑战的。他说，最难、也最可贵的品质，是**克制**。

---

## 9. 争议与批评

- **Gary Marcus**（认知科学家，AI 怀疑派）：8 月底就批评过 Anthropic 对外讲的"30 万亿美元以上"的市场规模，认为拿一个还会"一本正经地胡说八道"的模型去推算几十万亿美元，是在空想，跳过了根本还不存在的证据。这个批评针对的是 Anthropic 的增长叙事，时间在这场演讲和 9 月的情景推演之前；没有查到他对演讲本身的回应。
- **立场问题**：有评论指出，Clark 的说法对 Anthropic 有利，因为公司需要政府的支持，也需要投资者相信前沿 AI 能赚钱。不过，他主张的监管和"紧急开关"，同样会约束 Anthropic 自己。
- **市场背景**：演讲前后，市场正担心 AI 基础设施有泡沫。比如 CoreWeave 在 10 月 14 日盘中一度大跌 16%，它 2032 年到期的债券收益率逼近 15%。穆迪估计，2026 年六大科技公司在 AI 上的资本开支约为 7850 亿美元。

## 10. 我的思考 / 和工作的关系

- [ ] 对软件工程师的启示："代码量将近十倍"意味着，工程师的价值正在转向**定义问题、设计系统、验证和审查结果**。
- [ ] 网络安全的攻防竞赛：AI 写代码的能力同时增强了攻防两边，和 [[Cyber Security]] 方向直接相关。
- [ ] 待细读：Anthropic 经济情景推演的方法说明

## 相关链接

- Vernor Vinge, *The Coming Technological Singularity* (1993)
- Carl Sagan, *Pale Blue Dot*（《暗淡蓝点》，1994）

## 来源

- [Import AI 477: In which I tell the IMF the Singularity has begun（讲稿全文）](https://jack-clark.net/2026/10/19/import-ai-477-in-which-i-tell-the-imf-the-singularity-has-begun/)
- [IMF 年会日程：Per Jacobsson Foundation Lecture](https://www.imf.org/en/meetings/2026/annual/schedule/2026/10/17/per-jacobsson-foundation-lecture-212473)
- [Anthropic: Econ Scenario Explorer（经济情景推演，2026 年 9 月）](https://www.anthropic.com/institute/econ-scenarios)
- [CNBC（路透社稿）: AI rapidly improving, could vastly boost U.S. GDP, Anthropic's Clark tells policymakers](https://www.cnbc.com/2026/10/17/ai-us-gdp-anthropics-clark.html)
- [Techsauce: Anthropic's Jack Clark Says the World Has Less Than a Decade to Prepare for AI（现场报道）](https://techsauce.co/en/ai/jack-clark-per-jacobsson-lecture-ai-progress)
- [Startup Fortune: Anthropic's Jack Clark Tells the IMF AI Could Push US GDP to $44 Trillion](https://startupfortune.com/anthropics-jack-clark-tells-the-imf-ai-could-push-us-gdp-to-44-trillion/)
- [Crypto Briefing: Anthropic's Jack Clark takes the AI 'sudden change' warning to the IMF（10 月 13 日的预告文章）](https://cryptobriefing.com/jack-clark-imf-per-jacobsson-lecture-ai/)
