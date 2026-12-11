---
title: "Agent 专题 21. 怎么理解 Agent：它和一次大模型调用差在哪"
author: "码良 (@cxjwin)"
source: "https://x.com/cxjwin/status/2120912392037241132"
published: 2026-11-12
saved: 2026-12-09
type: article
tags: [x, article]
---

# Agent 专题 21. 怎么理解 Agent：它和一次大模型调用差在哪

**作者：** 码良 ([@cxjwin](https://x.com/cxjwin))  
**日期：** 2026年11月13日 00:11  
**来源：** https://x.com/cxjwin/status/2120912392037241132

---

![Agent 专题 21. 怎么理解 Agent：它和一次大模型调用差在哪](https://pbs.twimg.com/media/HW79tSibQAMGZMo.jpg)

字节剪映一场 AI 应用开发一轮，问到开发者的 Coding Agent 项目时连着追问：这个项目里，模型负责哪些功能，代码负责哪些功能？相比直接在 ChatGPT 里聊天，你的 Agent 多了哪些步骤和特有能力？字节抖音电商一场客户端一轮反过来问：你做的这套调用能力，和真正的 Agent 之间有什么区别？

值班时有人在群里问：订单接口从下午三点开始报 500，为什么？把这句话原样发给大模型，它只能照着字面猜。Agent 会去查日志、看最近的发布、读相关代码、跑一次复现，再给结论。两者差在三处：能不能拿到新信息，能不能走多步，下一步由谁定。

这是 Agent 核心技术专题第 21 题。原专题目录记了 20 位作者、23 场交流。这次重读了库里留有链接、还能看到正文的 515 篇复盘帖，其中 44 位作者在 46 场交流里遇到了这道题。下表按作者数排序，一场交流可以问到几个方向。

![](https://pbs.twimg.com/media/HW79wW6bsAAs5Fv.jpg)

## 一、同一个问题，一次调用和 Agent 各做了什么

先看一次调用。把「订单接口从下午三点开始报 500，为什么」发给模型，不带别的材料，回来的大致是一张清单：可能是刚发布的版本有问题，可能是数据库连接池满了，可能是下游超时，建议先看错误日志。这几条都说得通，今天是哪一条，它不知道。日志、发布记录和代码都不在那句话里。

再看 Agent。给同一个模型四个工具：查日志、看发布记录、读代码、往预发环境发请求。程序把问题和工具说明一起发给模型，模型说要调哪个工具，程序就去执行，把结果送回去，再问它下一步。一次排查的经过大致是这样：

![](https://pbs.twimg.com/media/HW79zxqasAAQqV5.jpg)

这四步没有谁事先写好。第 1 步的日志要是一片连接超时，模型接下来可能先去查数据库连接池和下游支付接口，用不着读优惠券的代码。走哪条路，是它读完上一步的结果才定的。

和一次调用相比，差别有三处。它拿到了问题里没有的信息，日志、发布记录、代码和复现结果都是工具取回来的。它走了多步，后一步用上了前一步的结果。每一步做什么由模型定，程序只管执行和把结果送回去。

字节剪映那场问模型负责哪些、代码负责哪些，在这个例子里可以这样分。选哪个工具、填什么参数、查到这里够不够下结论，是模型定的。发请求、读文件、把结果拼回消息、数步数，是代码做的。线上排查怎么做成一套系统，第 13 题第十节讲过。

## 二、定义落在哪三个要素上

Agent 这个词没有统一定义。Simon Willison 在 2025 年 9 月的一篇文章里提到，自己在 Twitter 上征集到过 211 个定义。文章用的是一句话：「An LLM agent runs tools in a loop to achieve a goal」，大模型为了达成一个目标，在循环里运行工具。文章的判断是，AI 工程圈也许终于有了一个接受面够广的定义。

Anthropic 2024 年 12 月的《Building effective agents》说法相近：Agent 通常就是大模型在一个循环里，根据环境反馈使用工具。同一篇文章把 Workflow 和 Agent 分开，Workflow 用预先写好的代码路径编排模型和工具，Agent 由模型动态决定自己的流程和工具用法。OpenAI 的《A practical guide to building agents》有一句排除：接了大模型、但没有用它来控制流程执行的应用不算 Agent，举的例子是简单的聊天机器人、单轮调用和情感分类器。

把这三份资料放在一起，定义落在三个要素上。

![](https://pbs.twimg.com/media/HW793cUbMAAyWak.jpg)

OPPO 一场 IT 开发一轮问，Agent 具备哪些特征？可以先答这三条，再补 OpenAI 那份指南列的几条行为：它能认出流程什么时候算完成，需要时能主动纠正自己的动作，失败时可以停止执行，把控制权交还给用户。

字节一场 AI Infra 一轮问，为什么现在会有 Agent 这个概念？Anthropic 的说法是，Agent 开始进入生产，是因为模型在几项关键能力上成熟了：理解复杂输入、推理和规划、可靠地使用工具、从错误中恢复。Lilian Weng 2023 年 6 月那篇综述《LLM Powered Autonomous Agents》里，AutoGPT 这些项目还被叫作概念验证，文中写到模型输出的可靠性成问题，演示代码有很大一部分在解析模型的输出。循环那时已经有人搭出来，不稳的是模型这一环。那场接着问 MCP、Skill 这一代已经有了 tools，为什么还需要 Agent，第 7 题第四节答过：MCP 和 Skill 都不是执行者，得有一个在跑的循环来用它们。

这个词还有宽窄两种用法。Anthropic 那篇文章开头说，有的客户把长时间独立运行的全自主系统叫 Agent，有的把照预定流程走的实现也叫 Agent，它把两类统称为 agentic systems，再在里面分 Workflow 和 Agent。被问到自己做的东西和真正的 Agent 有什么区别，先说你用的是窄的那个意思，再拿三个要素一条一条对自己的项目。

## 三、和大模型、Chatbot、RAG 问答怎么分

把几种常见的形态放在一起，用上一节的三个要素比。

![](https://pbs.twimg.com/media/HW7971kbkAAy8EU.jpg)

![](https://pbs.twimg.com/media/HW7-EOJawAAX-iw.jpg)

这张表是按三个要素归纳的，不是哪份资料里的分类。

百度一场年度后端二轮问 Agent 和 LLM 有什么不同，样本里另有几场问法相近。大模型是零件，Agent 是整套系统。模型做的事是读一段输入、给一段输出，输出可以是一段话，也可以是一条「调这个工具、参数是这些」的请求。它不执行工具，上一步查到了什么，也要靠程序放回消息列表、下一轮一起发给它。把模型放进循环、替它执行工具、把结果记回去的那个程序，加上模型，合起来才是 Agent。第 9 题引过 LangChain 的写法：Agent = Model + Harness。

B 站一场 AI 应用岗 Agent 开发一轮问，相比传统 LLM Chatbot，Agent 最大的区别是什么？高德地图一场 Agent 开发二轮、水滴一场质量年度一轮也问了和 Chatbot 的区别。Chatbot 也是多轮，看上去也在循环，区别在转这个循环的是谁。在聊天窗口里排查，去查日志、把报错贴进来、决定接下来看发布记录的都是人，模型每轮只回一段话。Agent 把取信息和定下一步都接了过去，人在开头给任务，在它需要确认或补充信息时再出现。聊天产品接上搜索、代码执行这类工具以后，里面跑的就是带工具的循环了，所以答这一问先说清，比的是没接工具的那种。

和 RAG 的区别，样本里有三场问到。平安科技一场年度后端全栈一轮问，RAG 和 Agent 的关系和区别是什么，什么时候会用到 RAG？万兴科技一轮问的也是两者的区别。

RAG 问答的流程是程序定的：拿用户的问题去检索，把结果拼进提示词，让模型生成。检索不检索、检索几次都写在代码里（第 1 题）。Agent 里，检索是工具之一，查不查、用什么词查、查完够不够，由模型定。两者不在一层：RAG 是给模型补信息的一种办法，Agent 是让模型自己安排步骤的运行方式。把检索做成工具放进循环，两样就合在一起了。Anthropic 那篇文章讲基础构件时也写到，现在的模型可以主动使用检索、工具和记忆这些增强，自己生成检索词、选工具、决定保留哪些信息。

知识在文档里、检索一次就能答的问题，RAG 问答就够。「连接池打满怎么处理」查故障手册就有；今天的 500 要现查日志和发布，是另一类问题。

## 四、最小的 Agent 要哪些模块

模块组成是这道题第二多的问法。B 站那场问完核心模块和 Chatbot 的区别，下一问就是：规划、记忆、工具调用和执行模块分别承担什么职责？蚂蚁一场 AI Agent 开发年度一轮、度小满一轮、快手电商一场后端实战一轮，问的也是核心模块或核心组成。

规划、记忆、工具这套拆法，Lilian Weng 那篇综述里就有：大模型当大脑，配上规划（拆子目标、反思改进）、记忆（短期是上下文，长期是外部向量库）和工具使用三个组件。OpenAI 那份指南是另一种拆法：模型、工具、指令。拆法不止一种，交流时报完名词，接着说每一个落在循环的哪一行。还是查订单 500，最小的版本是这样：

![](https://pbs.twimg.com/media/HW7-G3dbMAAGla4.jpg)

![](https://pbs.twimg.com/media/HW7-JXzbEAAT3l8.jpg)

规划在最小的版本里没有单独的模块，它就是每一轮那次模型调用。记忆最小的形态是消息列表。Willison 那篇文章也这么说：这种循环自带一种基本的记忆，对话里前面的步骤就是完成当前目标要用的短期记忆；要长期记忆，文章认为最有希望的做法是再加一组工具。执行是程序的事，模型只给出要调什么，第 27 题讲这个机制。

第 9 题的失分点里有一条：只会说「Agent = 模型 + 工具 + 记忆 + 规划」，说不出循环里每一步谁在做什么。上面这张表就是把四个词对到代码上。

百度一场广告投放大模型研发工程师二轮问，没有 Codex、Claude Code 和 ChatGPT 网页版，只有模型 API 和 VS Code，怎么搭起一整套 Agent 应用？骨架就是这十几行：带着工具定义调模型接口，执行它要的工具，把结果送回去，循环到它不再要工具。Anthropic 的建议也是先直接用模型 API，很多模式几行代码就能实现。循环怎么停、并发、取消和崩溃恢复，第 9 题第二节讲过。

阿里国际一场 Agent 开发三轮问，整体架构里最核心的模块是什么？从最小的版本看，规划和记忆都没有单独的代码，要写的是工具和循环。Anthropic 那篇文章强调的也是工具：Agent 的实现往往很直接，所以要把工具集和它们的说明设计得清楚、周到。

## 五、Agent 开发和传统前后端开发差在哪

字节火山引擎一场 Agent 开发年度一轮问，Agent 开发和传统前后端开发有哪些区别？百度一场 Agent 一轮要开发者比难度：传统后端开发和 Agent 开发，哪个难度更高，说明原因。

把排查订单 500 写成传统的后端脚本，是一个函数：先查日志，再查发布，有发布就读那次的改动。顺序写在代码里，同样的输入走同样的路。换成 Agent，这条路是模型每次现走的，下面几行差别都从这里来。

![](https://pbs.twimg.com/media/HW7-MBEbgAAFO-3.jpg)

验证这一行，Anthropic 2026 年 1 月讲 Agent 评测的文章里有两处可以用。模型的输出每次运行都有变化，所以同一个任务要跑多次。还要看最终状态：订机票的 Agent 最后说机票订好了，要查的是数据库里有没有那条预订。放到订单 500 上，要核的是回滚以后 500 有没有消失，不能只看它的结论写得通不通。

排查这一行，同一篇文章把一次运行的完整记录叫 transcript，也叫 trace 或 trajectory，包括输出、工具调用、推理和中间结果，并且说读这些记录是做 Agent 开发的一项关键技能。多步还有一个后果：错误会沿着步骤传下去、叠起来。第 1 步把异常位置读错，后面三步都在错的方向上查。

成本这一行，Anthropic 的说法是 agentic 系统常常拿延迟和成本换更好的任务表现。Claude Agent SDK 的文档里，最大轮数和最大花费两个上限默认都是不限。第 9 题第二节写过我九月的一次多 Agent 实测：预算是 100 万 token，实际用掉 1.92 亿，因为预算只写在题面里，循环没有检查。

启云方一场 AI Agent 一轮问，做 Agent 开发主要是在做哪些事情？百度年度那场后端二轮的下一问是，怎么开发自己的 Agent，主要时间花在哪里？循环只有十几行，时间不花在这里，花在表里最后一行那几样上，再加上评测集。Anthropic 写过他们做 SWE-bench 那个 Agent 的经过：花在优化工具上的时间比花在整体提示词上的多。模型离开根目录以后用相对路径会出错，他们把工具改成只收绝对路径，模型就不再出错。

回到哪个更难。两边难的地方不一样。并发、一致性、容量这些，Agent 系统一样躲不开，工具后面还是那些服务。Agent 多出来的是不确定：路径事先列不全，测试没法只靠断言，出了错要读完整条轨迹才知道从哪一步开始偏。

## 六、什么时候不需要 Agent

58 同城一场 Agent 开发一轮，问完开发者的数据分析 Agent 解决了什么问题，接着追问：不用 Agent 正常也能取数，那 Agent 带来的价值是什么？后面几问接着问，外层大流程是不是项目控的，相当于在项目里实现了一个工作流？是不是在某个节点请求一次模型？

这几问可以用第三节那张表来答：下一步是代码定的，还是模型定的。流程是项目写死的，只在某个节点调一次模型，那它是 Workflow 里放了一次模型调用。照实说，再讲清楚这样为什么够用。

Anthropic 那篇文章的建议是找最简单的方案，需要时才加复杂度，这可能意味着根本不搭 agentic 系统；对很多应用，把单次调用配上检索和上下文示例优化好，通常就够了。它给 Agent 划的适用范围是开放式的问题：步数难以预测，路径没法写死。OpenAI 那份指南说，动手之前先确认场景明确符合它列的几条标准，不然确定性的方案可能就够了。

放回例子里。假如一个团队的 500 多半是刚发布的版本带来的，写一个固定脚本，查到刚有发布就提示回滚，又快又便宜，每一步都能测。原因事先列不全的那部分，才值得让模型一步一步去查。千问一场 AI 研发一轮把两问连在一句里：你理解的 Agent 是什么，什么场景适合 Agent，什么场景适合固定 Workflow？后半句怎么选，第 23 题讲。

## 七、交流怎么答

**两分钟主线**

1. Agent 是大模型在一个循环里用工具完成目标，每一步做什么由模型看了上一步的结果再定。定义落在三个要素上：工具、循环、下一步由模型定。
2. 和一次大模型调用比，差在三处。比如问「订单接口从下午三点开始报 500，为什么」，一次调用只能照着这句话猜。Agent 会查日志、看发布、读代码、复现，再给结论。它能拿到新信息，能走多步，路线不用事先写死。
3. 和几个相近的词比：大模型是其中的零件，自己不执行工具。Chatbot 也多轮，取信息和定下一步的是人。RAG 问答是程序检索一次再生成，检索可以做成 Agent 的一个工具。Workflow 的步骤写在代码里。
4. 最小的 Agent 是一个模型接口、一组工具定义、一个消息列表和十几行循环。规划是每一轮那次模型调用，记忆是消息列表，工具是模型看得到的名字、说明和参数，执行是程序。
5. 和传统前后端开发比，控制流到运行时才定。所以验证靠评测集和多次运行，排查靠读轨迹，成本和延迟要设上限，时间主要花在工具、上下文和评测上。
6. 步骤固定就写 Workflow，一次调用加检索能答的就不加循环。问题开放、步数说不准、路径写不死的时候才用 Agent。

**准备自己的项目**

带一条自己项目里的真实轨迹：一个任务，模型走了哪几步，哪一步是它看了上一步的结果临时改的方向。再列一张分工：哪些决定是模型做的，哪些是代码写死的。如果你的项目其实是固定流程里调了一两次模型，直接说它是 Workflow，再讲为什么这样够用，或者哪一段换成让模型定会更好。

**容易答错的地方**

- 只报「模型、工具、记忆、规划」四个词，说不出各自落在循环的哪一步。
- 把调了大模型 API、接了知识库的应用都叫 Agent。
- 把多轮对话当成循环。Chatbot 的下一步是用户定的。
- 把 RAG 和 Agent 讲成二选一。
- 以为工具是模型执行的。
- 被问和传统开发的区别，只答「多了写提示词」。
- 默认所有需求都该上 Agent。

![](https://pbs.twimg.com/media/HW7-OjOb0AAryuv.jpg)

## 出处

复盘帖按发帖人记述转述。原专题目录和本次复核的样本范围、收录条件有差别。

- Agent 是什么，为什么需要它：[复盘帖-8（标题未写公司）](https://www.nowcoder.com/feed/main/detail/36065a6f101b4e4bb4d0b9a095579303) · [百度广告投放大模型研发工程师二轮](https://www.nowcoder.com/discuss/920349833402011648) · [美团 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/1d067ce539c64d3988eabb9b646ef8a0) · [OPPO IT 开发一轮](https://www.nowcoder.com/discuss/923561467092160512) · [去哪儿旅行一轮（AI 交流）](https://www.nowcoder.com/feed/main/detail/2ed12b3fa1d4491f8bb029f99cf9de73) · [字节二轮（Trae）](https://www.nowcoder.com/discuss/924821959647440896) · [启云方 AI Agent 一轮](https://www.nowcoder.com/feed/main/detail/fea2d18bd59a421da7d16fe16223d38c) · [水滴质量年度一轮](https://www.nowcoder.com/feed/main/detail/13f249a698cb4672992eefb9003d5e07) · [小厂技术交流](https://www.nowcoder.com/feed/main/detail/0afb68d0b6e14fb5a6506676d24fcda0) · [中科全安一轮 + 二轮](https://www.nowcoder.com/feed/main/detail/ed0901dd5eb54235a65f97a5ebe7239d) · [得物客户端一轮](https://www.nowcoder.com/feed/main/detail/1dd767667efb483292690c74bb4a1b01) · [字节 AI Infra 一轮](https://www.nowcoder.com/feed/main/detail/a1ce24c561874141abe6ba18a466f982) · [平安科技年度后端全栈一轮](https://www.nowcoder.com/feed/main/detail/4fac87164f41465d89102d636f4d1968) · [虾皮 Chatbot 研发实战一轮](https://www.nowcoder.com/feed/main/detail/9f02a7f8009d4aca9fc730a18b9f96cc) · [千问 AI 研发一轮](https://www.nowcoder.com/feed/main/detail/ebf0ec03e5ee4fa8a140cc8d247b1e20) · [vivo 线下面 Agent 开发](https://www.nowcoder.com/discuss/932016298563809280) · [百度 AIGC 多模态二轮](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc) · [小厂一轮](https://www.nowcoder.com/discuss/939580601693229056) · [58 同城 Agent 开发一轮](https://www.nowcoder.com/discuss/941138590514356224)。
- 由哪些模块组成，搭一个要做什么：[B 站 AI 应用岗 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/0df78025653d492d86cc7b7273c2a0c2) · [百度后端一轮（8.19）](https://www.nowcoder.com/feed/main/detail/1d81340e139a461e92321f71ce7ca9bd) · [百度广告投放大模型研发工程师二轮](https://www.nowcoder.com/discuss/920349833402011648) · [美团 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/1d067ce539c64d3988eabb9b646ef8a0) · [蚂蚁 AI Agent 开发年度一轮](https://www.nowcoder.com/feed/main/detail/6490526c86124f92b79a993e171f7222) · [懂车帝 AI Agent 一轮](https://www.nowcoder.com/feed/main/detail/69e209d77a4647b7896ef3fd835239b6) · [阿里国际 Agent 开发三轮](https://www.nowcoder.com/feed/main/detail/747f07e71f4448bebdce6ada5de800cd) · [北京小厂 AI 日常项目交流](https://www.nowcoder.com/feed/main/detail/acd9a6c18142403b89398366cd4bbadd) · [美团交流（一挂）](https://www.nowcoder.com/feed/main/detail/ccf6c19be7424f139ea4d6b3c557764d) · [去哪儿旅行一轮（AI 交流）](https://www.nowcoder.com/feed/main/detail/2ed12b3fa1d4491f8bb029f99cf9de73) · [腾讯大模型算法岗一轮](https://www.nowcoder.com/feed/main/detail/924b039b90864b1caaf11d8f2e0184cc) · [快手电商后端实战一轮](https://www.nowcoder.com/feed/main/detail/78fc3b815b4a4b3bb27d642fb53da16b) · [字节前端泛抖音一轮](https://www.nowcoder.com/feed/main/detail/27ecaad483364bdaa0c64bc88c4248ca) · [度小满一轮](https://www.nowcoder.com/feed/main/detail/41baab8c631647568203ebfaf3898574) · [字节数据中台 Agent 全栈交流](https://www.nowcoder.com/feed/main/detail/fe77496948f74b4091ab4bb6e8156c8b) · [WXG 一轮](https://www.nowcoder.com/feed/main/detail/b7811e3f8b5942a0b1eab4c1a9704d81)。
- 和大模型调用、Chatbot 的区别：[B 站 AI 应用岗 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/0df78025653d492d86cc7b7273c2a0c2) · [复盘帖-8（标题未写公司）](https://www.nowcoder.com/feed/main/detail/36065a6f101b4e4bb4d0b9a095579303) · [百度年度后端二轮](https://www.nowcoder.com/feed/main/detail/375c98ff67c949c4b7e55b1422f8474d) · [高德地图 Agent 开发二轮](https://www.nowcoder.com/feed/main/detail/0208597586e744c884bdc571dc441fad) · [水滴质量年度一轮](https://www.nowcoder.com/feed/main/detail/13f249a698cb4672992eefb9003d5e07) · [字节抖音电商客户端一轮](https://www.nowcoder.com/feed/main/detail/9d9259986b304b749bc8ab07c20365c9) · [小米后端二轮](https://www.nowcoder.com/discuss/929769764719775744) · [字节中国交易与广告电商日常交流](https://www.nowcoder.com/feed/main/detail/45e715fbedcb4c1c93a968647823214c) · [小红书 Product Engineer 一轮](https://www.nowcoder.com/feed/main/detail/70ad5ead2f784676b0b399eab877d3d4) · [字节剪映 AI 应用开发一轮](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d) · [字节内部跨转抖音开放平台一轮](https://www.nowcoder.com/feed/main/detail/f73acafa8a1d4123a3ec0324a446691f) · [字节业务中台 AI 全栈日常项目](https://www.nowcoder.com/feed/main/detail/6ac5ba31705a4b64a407b087f39d5447)。
- 和传统开发的区别，Agent 开发做什么：[百度年度后端二轮](https://www.nowcoder.com/feed/main/detail/375c98ff67c949c4b7e55b1422f8474d) · [美团 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/1d067ce539c64d3988eabb9b646ef8a0) · [百度前端实战一轮](https://www.nowcoder.com/feed/main/detail/4cb9fa9388f745f0857a4c0e8c7417b5) · [百度 Agent 一轮](https://www.nowcoder.com/feed/main/detail/53542e2dcfd44b1d84b0ae55b4fc1b35) · [阿里国际 Agent 开发三轮](https://www.nowcoder.com/feed/main/detail/747f07e71f4448bebdce6ada5de800cd) · [启云方 AI Agent 一轮](https://www.nowcoder.com/feed/main/detail/fea2d18bd59a421da7d16fe16223d38c) · [中科全安一轮 + 二轮](https://www.nowcoder.com/feed/main/detail/ed0901dd5eb54235a65f97a5ebe7239d) · [百度 AIGC 多模态二轮](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc) · [字节火山引擎 Agent 开发年度一轮](https://www.nowcoder.com/feed/main/detail/3ae147c4caaf40b580071ef9da71da2e)。
- 和 RAG 的区别：[万兴科技一轮](https://www.nowcoder.com/feed/main/detail/d8486ad1e6814878b3eaafc6ec262a94) · [百度搜索后端二轮](https://www.nowcoder.com/feed/main/detail/827bbf23fcac4e8c9efc5dabc129cb68) · [平安科技年度后端全栈一轮](https://www.nowcoder.com/feed/main/detail/4fac87164f41465d89102d636f4d1968)。

外部资料按用途分三组。

- Agent 的定义，Workflow 和 Agent 怎么分，什么时候不用。Anthropic [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)（2024-12-19）· Simon Willison [I think "agent" may finally have a widely enough agreed upon definition to be useful jargon now](https://simonwillison.net/2025/Sep/18/agents/)（2025-09-18）· OpenAI [A practical guide to building agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)（PDF，文件创建于 2025-04-07）。
- 规划、记忆、工具的拆法，循环的步骤和上限。Lilian Weng [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)（2023-06-23）· Claude Agent SDK [How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop)（2026-11-11 读取）。
- 多次运行、轨迹和最终状态。Anthropic [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)（2026-01-09）。
