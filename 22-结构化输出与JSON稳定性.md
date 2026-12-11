---
title: "Agent 专题 22. 结构化输出：JSON 怎么稳住"
author: "码良 (@cxjwin)"
source: "https://x.com/cxjwin/status/2121219133354443197"
published: 2026-11-13
saved: 2026-12-09
type: article
tags: [x, article]
---

# Agent 专题 22. 结构化输出：JSON 怎么稳住

**作者：** 码良 ([@cxjwin](https://x.com/cxjwin))  
**日期：** 2026年11月13日 20:30  
**来源：** https://x.com/cxjwin/status/2121219133354443197

---

![Agent 专题 22. 结构化输出：JSON 怎么稳住](https://pbs.twimg.com/media/HXAT9tSaEAAo6qn.jpg)

恒生电子一场 AI 交流连着追了三问。模型有时会输出多余的解释文字，或者格式不合法，你用哪些手段提升结构化输出的稳定性和可解析性？提示词里已经写明只输出 JSON，它还是在 JSON 前后带自然语言说明，怎么处理？JSON 本身有转义错误、括号不匹配，正则也截不出合法片段，又怎么处理？百度一场后端 Go/Agent 一轮问的是校验之后的事：Agent 的输出格式校验失败，会让它把整个任务重新执行一遍吗？

这几问可以放到同一件小事上答：从一条客服工单里抽四个字段。提示词能让模型大概率写对，接口的严格模式能让它写不出不合约定的结构。结构合法以后，订单号是不是工单里写的那个，还得由代码去查。

这是 Agent 核心技术专题第 22 题。原专题目录记了 18 位作者、18 场交流。这次重读了库里留有链接、还能看到正文的 515 篇复盘帖，其中 13 位作者在 13 场交流里遇到了这道题。下表按作者数排序，一场交流可以问到几个方向。

![](https://pbs.twimg.com/media/HXAUAB-agAEPV0J.jpg)

## 一、一条工单，JSON 会坏成哪几种

假设客服系统收到这样一条工单：

> 订单 A20261103-7781，耳机右耳没声音，买了不到一周，申请退款 300 元，请尽快处理。

后端让模型从里面抽四个字段。下游按 category 分派队列，按 priority 排序，拿 order_id 查订单，refund_amount 进退款审批。

约定 category 只能取 refund、exchange、repair、other，priority 只能取 high、medium、low，refund_amount 是数字，单位是元。只在提示词里提这些要求，模型交回来的东西会有下面几种坏法。

![](https://pbs.twimg.com/media/HXAUC4AbIAAanWU.jpg)

前三种解析不了，恒生电子那场的后两问对应的是前两行。中间三种能解析，结构不符合约定。最后一种结构合法，值是错的。后面的手段也按这三类分：让模型大概率写对，让它写不出非法结构，结构合法以后再查内容。

## 二、三档手段，各保证什么

字节 10 月 12 日一场二轮问，大模型输出 JSON 格式不稳定，你有哪些方案来解决？去哪儿一场 AI 面（AI 全栈方向）问的是同一件事：生成 JSON 这类格式化内容，怎么确保可靠？手段按保证的强弱分三档。

![](https://pbs.twimg.com/media/HXAUFp4acAAuBj0.jpg)

表里的「挡住」按 OpenAI 和 Claude 文档写的保证填，例外见下文和第五节。

![](https://pbs.twimg.com/media/HXAUId9bgAAsGdh.jpg)

**提示词和示例。** 写明只输出 JSON，列出字段和取值范围，给一两条输入输出的示例，约定原文没写的字段填 null。这一档只提高写对的概率。网易一场 Agent 开发一轮问，如何用 Few-shot、CoT 提升输出稳定性，怎么避免格式混乱？示例里的字段名、枚举值、带不带围栏，都要和约定完全一致。CoT 是让模型先一步步推理，推理文字和 JSON 混在同一段输出里，就是表里第一行的「前后多话」。推理要么留在模型的思考内容里，要么做成结构里的一个字段，第四节讲。

**JSON 模式。** OpenAI 的做法是把输出格式设成 json_object。文档的说法是，保证输出是能解析的合法 JSON，不保证符合任何特定的 schema。用的时候有两条：上下文里没有「JSON」这个词，接口会直接报错；输出被截断时拿到的不是完整对象，要应用自己检测。DeepSeek 的 JSON Output 也是这一档，文档提醒返回内容可能只有空格，finish_reason 仍然是 stop，要在代码里处理。

**按 schema 约束解码。** 把 JSON Schema 随请求交给接口，由接口保证输出符合它。OpenAI 叫 Structured Outputs，输出格式设成 json_schema 并打开 strict。Claude 叫 JSON outputs，schema 放在 output_config.format 里。OpenAI 文档写的保证是，不用担心模型漏掉必填的键，或者编出不合法的枚举值，它建议能用这一档就不用 JSON 模式。

恒生电子那场的第二问，提示词写明了只输出 JSON，模型还是带说明：换到后两档，输出里就没有放说明文字的位置。接口没有这两档，才在代码里截：从第一个 { 起按括号配对找到对应的 }，截出来再解析。

两家把同一套机制也用在工具参数上，就是工具定义里的 strict: true。韶音一场 AI 应用开发一轮问，大模型生成的内容如何与后续工具代码对接，如何约束输出规范？按 OpenAI 文档的分工，模型要调你的工具用 Function Calling，要规定它回复时的结构用结构化的输出格式。工具参数那一侧见第 11 题第二节，Function Calling 的原理见第 27 题。

## 三、约束解码怎么让模型写不出非法结构

这 13 场里没有评审人问到这一层。讲它，是因为上一节表里的「挡住」都靠它。

模型生成时，每一步先给词表里的每个 token 打分，再按分数采样出下一个。约束解码在采样之前加一步：对照语法，看当前位置接上哪些 token 仍然合法，把其余的排除，只在剩下的里面选。Outlines 文档的说法是，在生成时屏蔽不合法的 token，让模型产生不了不合法的输出。Claude 文档说，结构化输出是把 JSON Schema 编译成一份语法，用它约束输出。

语法的样子可以看 llama.cpp，它能把 JSON Schema 的一个子集转成自己的语法格式 GBNF。工单这份约定转出来大致如下，这里省掉了空白、字符串和数字的定义。

![](https://pbs.twimg.com/media/HXAULbsaEAEmhPs.jpg)

模型写完 "priority":，语法只允许接 "high"、"medium"、"low" 这三个串的开头，「紧急」对应的 token 分数再高也选不中。写到 "refund_amount":，只能接数字或 null，「三百元」写不出来。四个字段写完只能接 }，后面那句「如需调整请告诉我」没有位置。第一节表里的前六种坏法，除了截断，都是这样挡住的。

难处在 token 和字符对不齐：一个 token 可能同时跨过引号和冒号，引擎得判断词表里每个 token 接上去合不合法。Willard 和 Louf 2023 年的论文把生成表述成有限状态机上的状态转移，预先给词表建索引，实现在 Outlines 里。XGrammar 的论文把词表分成可以预先检查和要在运行时判断的两类 token，给上下文无关文法的执行提速。

这套机制有两个代价。schema 要先编译，OpenAI 和 Claude 的文档都写了，一份 schema 第一次请求会有额外延迟。Claude 把编译结果从最后一次使用起缓存 24 小时，改了 schema 的结构缓存就失效，只改 name 或 description 不失效。另一个代价是 schema 不能随便写，两家都只支持 JSON Schema 的一个子集，下一节讲。

它的边界有两条。约束管的是每一步能选哪些 token，token 上限到了，输出照样停在半截。它也不管选中的值对不对。

## 四、抽取和评分的 schema 怎么定

度小满一场一轮连着问：面对一份混乱文档，如何让大模型提取出结构化 JSON？从文档里「提取什么内容」，也是由 Prompt 决定吗？

提取什么，由 schema 定：有哪些字段，什么类型，能取哪些值。怎么判断、原文没写时怎么填，由字段的 description 和提示词定。工单那份约定，按两家严格模式的要求写出来是这样。

几处写法各有来由。

- 字段全部列进 required，可以为空的写成和 null 的联合类型，每个对象写 additionalProperties: false。这是 OpenAI 严格模式的要求。order_id 允许 null，是给「原文没写」留一个合法的填法。OpenAI 文档提醒，模型总会尽量按 schema 填，输入和 schema 完全对不上时可能导致幻觉，可以在提示词里约定这种情况返回空参数或一句固定的话。
- 键名直白，重要的字段写清楚 description，用评测决定哪种结构更合适。这是 OpenAI 文档对 schema 的三条建议。
- 键的顺序可以设计。OpenAI 的输出顺序和 schema 里一致。Claude 是必填属性在前、可选属性在后，各自按 schema 里的顺序。
- 数值范围两家不一样。OpenAI 的 schema 支持 minimum、maximum。Claude 的接口不支持，多数 SDK 辅助函数会把这类约束挪进字段的 description，带校验的辅助函数等结果回来再按原始 schema 校验。
- 两家都有不支持的写法和复杂度上限。OpenAI 不支持 allOf、not、if/then/else 这类关键字，开了严格模式又用到会直接报错。Claude 不支持递归 schema，一个请求里用联合类型的参数合计最多 16 个，语法太大编译不了时返回 400。工单这份 schema 有两个可以为 null 的字段，占两个名额。

字节 9 月 3 日一场 Agent 开发一轮问，项目文档评分是怎么做结构化输出的，从哪几个维度评分？维度由业务定，落到 schema 上是每个维度一组字段：分数是整数，理由是一句短文本，范围按上面那条处理。顺序在这里有用。模型从左到右一个 token 一个 token 地写，理由排在分数前面，分数是在理由写完以后才定的；反过来排，理由是在给已经写下的分数补说明。这一条是我的分析。OpenAI 文档的 Chain of thought 示例就是先放 steps 再放 final_answer。Claude 文档则提醒，要求输出思考过程或逐步推理的属性可能引发一种拒答，建议改成要一段简短解释。

## 五、开了严格模式，结果回来还要查什么

字节一场 Agent 全栈一轮（泛抖音）追问项目：前端后面的操作都基于后端返回的 JSON，这个 JSON 生成的成功率怎么样？怎么约束它一定能进到后续链路里？百度那场在问重跑之前，先问的是：Agent 的输出格式有要求吗，后端会不会做校验？

进后续链路之前，按顺序查三样。

1. **停止原因。** 两家文档都列了输出可能不符合 schema 的情况。一种是到了 token 上限，输出停在半截。一种是模型出于安全原因拒答，拒答的内容不一定按 schema 来。OpenAI 这边看响应的 status 是不是 incomplete，内容项的类型是不是 refusal。Claude 这边看 stop_reason 是不是 max_tokens 或 refusal，拒答时 HTTP 状态码仍然是 200。截断了，Claude 文档的做法是调高 max_tokens 重试。
2. **解析，再按原始 schema 校验。** 用 Pydantic、Zod 这类校验库。严格模式下，它兜的是接口不管的部分，比如 Claude 接口不支持的数值范围，再比如枚举值的大小写：Claude 文档写明不保证，模型可能返回只在大小写上和 schema 不同的值，响应照常结束，没有报错，建议比较时不区分大小写。用 JSON 模式或者只靠提示词时，这一步是主要的防线，OpenAI 文档对 JSON 模式的建议就是用校验库，必要时重试。
3. **内容。** 先和原文对：订单号这种应该原样抄下来的字段，查它是不是工单原文的一个子串，能拦住编出来的值。再过业务规则：order_id 在订单库里查得到，并且属于提交工单的用户；refund_amount 不超过这笔订单的实付金额。这些 schema 表达不了。模型为什么会编，是第 19 题的内容。

![](https://pbs.twimg.com/media/HXAUOUaakAAe8D7.jpg)

没通过怎么办，看错在哪一步。

阿里 Token Foundry 一场 AI 应用研发二轮问，模型返回的 JSON 不符合结构要求怎么办？把校验器报的具体错误回给模型，让它重写这一份输出。LangChain 文档里有个例子：评分字段限定 1 到 5，要解析的评价是「Amazing product, 10/10!」，模型第一次填了 10，校验报错「Input should be less than or equal to 5」作为一条工具消息回给模型，第二次它填了 5。工单的例子里，回给模型的可以是这样一段。

恒生电子那场的第三问，JSON 有转义错误、括号不匹配，正则也截不出合法片段。这时不再修，把解析器报的错误位置连同原输出回给模型，让它重写一次。接口有 JSON 模式或 schema 约束就换上去，按文档的保证，这类语法错不会再出现。

百度那场接着问，校验失败会让 Agent 把整个任务重新执行一遍吗？不用。LangChain 那个例子里，重试发生在同一段对话里，模型只重新交了一次结果。前面检索到的资料、工具结果都还在上下文里，把错误追加进去，只重做生成这份输出的一步。已经执行过的工具不重跑，有副作用的更不能重跑。重试要设次数上限，超过就走兜底：工单转人工，字段标成抽取失败，不拿默认值顶替。

有一种情况不该重试：模型抽对了，业务上不成立。用户在工单里确实写了 300 元，订单实付只有 259 元。抽取没有错，重试改变不了什么，这种交给流程处理，比如转人工审核。

字节剪映一场前端一轮问的是工具那一侧：工具调用输出不是标准 JSON 怎么办？处理是同一套，开 strict，校验失败作为一条标了错误的工具结果回给模型，细节见第 11 题第二节。

回到「成功率怎么样」：每次调用记下停在三步里的哪一步、重试了几次，按层统计，才答得出这个数。

## 六、流式时怎么解析

拼多多一场 Agent 复活赛一轮连着问：平时调模型用 stream 还是非 stream？流式输出下，怎么解析结构化结果，比如 JSON？有没有从 HTTP 协议层面考虑过这个问题？

第 16 题第六节给过三种做法，这里只补其中一种具体怎么做：边收边用部分 JSON 解析器展示，以最后校验过的完整结果为准。字节 Agent 全栈一轮（泛抖音）那场问的卡片是流式出来还是一次出来，第 16 题第五节比较过。

模型的输出一段一段到，每一段可以停在 JSON 的任何位置。把每一段追加进缓冲区，每次对整个缓冲区做部分解析：解析器把它当成一份还没写完的 JSON，读到末尾为止，交出当前能确定的部分。Pydantic 从 2.10 起有一个实验性的 partial validation，文档里的例子是输入 [{"a": 1, "b"，得到 [{'a': 1}]。末尾没写完的字符串，要开 trailing-strings 模式才会带出来。

![](https://pbs.twimg.com/media/HXAURv9akAEuzmc.jpg)

第二行里的 3 还不是最终的值。Pydantic 文档讲的是同一件事：只看到一部分输入时，错误常出在最后一个元素上，比如完整值是 10，当前只看到 1，所以它忽略最后一个元素上的全部校验错误。落到界面上，只展示已经闭合的字段，也就是后面已经出现逗号或右括号的那些。正在写的那个字段，长文本可以逐字显示，数字和枚举等它闭合。

顺序上，第四节说过严格模式下键的先后可以预期，想先显示的字段在 schema 里往前排。流结束以后，照第五节先看停止原因，再对完整结果解析、校验一次，下游只认这一份。OpenAI 的流里，拒答有单独的 response.refusal.delta 事件，文档建议流式的结构化输出交给 SDK 处理。

HTTP 这一层，帖子里没写评审人想听什么。按我的理解，要说的是传输的边界和 JSON 的边界对不上：SSE 以空行分隔事件，一个事件可能被拆成几个网络包，要先拼出完整的事件，再把里面的增量追加到 JSON 缓冲区。想让两层对齐，就让每个事件带一个完整的 JSON 对象。SSE 的格式见第 16 题第三节。

## 七、弱模型和自部署模型怎么办

中兴未来领军计划一场 AI 算法一轮问，弱模型无法结构化输出，怎么改进？

模型跑在自己的推理服务上，可以在服务里开约束解码。它作用在采样这一步，不依赖模型自己把格式写对。vLLM 的 OpenAI 兼容接口默认支持结构化输出，可以用 response_format 传 JSON Schema，也可以在 structured_outputs 里传正则、选项列表或者 EBNF 语法。llama.cpp 的服务接口能直接收 JSON Schema，转成 GBNF 语法来约束。Outlines 给 Transformers、llama.cpp、MLX 这类本地模型直接加 logits 处理器。

结构有了保证，内容没有。llama.cpp 文档有一条提醒：JSON Schema 只用来约束输出，不会注入提示词，模型看不到 schema，想让它理解预期的结构，要在提示词里明确描述。vLLM 的文档也建议在提示词里写明 schema 和各字段怎么填，说多数情况下能明显改善结果。只开语法约束、提示词里不讲字段，拿到的 JSON 结构合法，值却可能对不上。llama.cpp 的文档还提了两条：不支持的 schema 特性会被静默跳过，所以本地校验不能省；某些语法写法可能让采样变得极慢。

再往下是把任务变简单。OpenAI 文档对「结构对了、内容还有错」的建议是调指令、在系统指令里给示例、把任务拆成更简单的子任务。落到弱模型上，就是一次只抽一两个字段，结构拍平，能用枚举的不用自由文本。

接口既没有 schema 约束、也改不了采样的，还可以借工具调用。LangChain 对不支持原生结构化输出的模型就这么做：把 schema 包成一个工具，模型调用它时填的参数就是结果，校验失败把错误回给模型重试。前提是模型支持工具调用。

这些都用不上，就只剩提示词加第五节的校验和重试。

## 八、交流怎么答

**两分钟主线**

1. 先分清坏在哪一类。解析不了的有前后多话、语法错和截断。能解析但结构不对的有少字段、枚举值和类型不对。还有一类结构合法、内容是错的。对应三件事：让模型大概率写对，让它写不出非法结构，结构合法以后再查内容。
2. 手段按保证的强弱分三档。提示词和示例只提高概率。JSON 模式保证能解析，不保证符合 schema。按 schema 约束解码保证必填字段、类型和枚举值，前提是 schema 落在接口支持的子集里。
3. 约束解码是把 schema 编译成语法，生成的每一步只在接上去仍然合法的 token 里采样。所以一份新 schema 的第一次请求会慢一些，太复杂的 schema 会被拒绝。它只管结构，不管填的值对不对。
4. 开了严格模式，结果回来仍然先看停止原因：到 token 上限会截断，拒答时输出可能不符合 schema。然后解析，按原始 schema 校验，再查内容，比如订单号在原文里找得到、金额不超过实付。
5. 校验没过，把具体错误回给模型，只重做生成这份输出的一步，设次数上限，超过就转人工或标记失败。流式时边收边做部分解析，只展示已经闭合的字段，流结束后对完整结果再校验一次。
6. 模型弱或者自己部署时，在推理服务上开约束解码，同时在提示词里把字段讲清楚，再把任务拆小。

**准备自己的项目**

带一份项目里用过的 schema，脱敏以后能讲清每个字段为什么这么定。再带一组数：一段时间里的解析成功率、schema 校验通过率、内容检查通过率和平均重试次数。然后挑一次具体的坏输出，讲模型交回来的是什么，卡在哪一步，后来是改了 schema、换了档位还是加了校验规则，改完数字怎么变。没有线上数据，就拿几十条真实输入自己跑一遍，按第五节的三步记下每一步的通过数。

**容易答错的地方**

- 只答「在提示词里强调只输出 JSON」，没有后两档，也没有校验。
- 把 JSON 模式说成能保证字段齐全、取值合法。
- 认为开了严格模式就不用校验，漏掉截断、拒答和业务规则。
- 校验失败就把整个任务重跑，或者不设上限地重试。
- 流式时把还在生成的数字或枚举值当成最终值拿去用。

![](https://pbs.twimg.com/media/HXAUUfbbYAATLYD.jpg)

## 出处

复盘帖按发帖人记述转述。原专题目录和本次复核的样本范围、收录条件有差别。

- 怎么让模型稳定输出 JSON：[去哪儿 AI 面（AI 全栈方向）](https://www.nowcoder.com/feed/main/detail/9cf516b3c2404100baeac52564e40709) · [韶音 AI 应用开发一轮](https://www.nowcoder.com/feed/main/detail/11e40634018b47a7974bf5c96605024c) · [恒生电子 AI 交流（AI 应用开发岗）](https://www.nowcoder.com/feed/main/detail/724b6bc0f02b42e58ff7397be51df3b5) · [字节二轮（10.12）](https://www.nowcoder.com/feed/main/detail/63e2f08340594129b803aa6e6ea43a5f) · [字节 Agent 全栈一轮（泛抖音）](https://www.nowcoder.com/feed/main/detail/3d554c6d99e74b93a673fa9c39e9d113) · [网易 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/bad72b1323274ad5b172039f48bfa4b1)。
- 格式坏了、校验不过怎么办：[百度后端 Go/Agent 一轮](https://www.nowcoder.com/discuss/922907945363349504) · [阿里 Token Foundry AI 应用研发二轮](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61) · [字节剪映前端一轮](https://www.nowcoder.com/feed/main/detail/ffe074f01683402fb85c324430f2877d) · [恒生电子 AI 交流（AI 应用开发岗）](https://www.nowcoder.com/feed/main/detail/724b6bc0f02b42e58ff7397be51df3b5) · [网易 Agent 开发一轮](https://www.nowcoder.com/feed/main/detail/bad72b1323274ad5b172039f48bfa4b1)。
- 抽取和评分的输出结构怎么定：[字节 Agent 开发一轮（9.3）](https://www.nowcoder.com/discuss/925342611194286080) · [度小满一轮](https://www.nowcoder.com/feed/main/detail/41baab8c631647568203ebfaf3898574)。
- 流式时怎么解析和展示：[拼多多 Agent 复活赛一轮](https://www.nowcoder.com/feed/main/detail/2109cf8eb0254507911fbf86bcbf51e4) · [字节 Agent 全栈一轮（泛抖音）](https://www.nowcoder.com/feed/main/detail/3d554c6d99e74b93a673fa9c39e9d113)。
- 弱模型做不好怎么办：[中兴未来领军计划 AI 算法一轮](https://www.nowcoder.com/discuss/932316204088180736)。

外部资料按用途列，读的是 2026-11-10 和 11-11 的版本。

- 接口的保证、schema 限制和例外情况。[OpenAI Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs) · [Claude Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) · [DeepSeek JSON Output](https://api-docs.deepseek.com/guides/json_mode)。
- 约束解码的原理和开源实现。[Efficient Guided Generation for Large Language Models](https://arxiv.org/abs/2307.09702) · [XGrammar](https://arxiv.org/abs/2411.15100) · [Outlines 架构说明](https://dottxt-ai.github.io/outlines/latest/guide/architecture/) · [llama.cpp GBNF Guide](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md) · [vLLM Structured Outputs](https://docs.vllm.ai/en/latest/features/structured_outputs/)。
- 校验失败后的重试和流式时的部分校验。[LangChain Structured output](https://docs.langchain.com/oss/python/langchain/structured-output) · [Pydantic Partial Validation](https://github.com/pydantic/pydantic/blob/main/docs/concepts/experimental.md)。
