# ai 网页抓取 工具 推荐：Firecrawl 的 5,000 credits 到底能抓多少页？遇到 Cloudflare 为什么贵 5 倍？按场景怎么选（附 credits 消耗对照表）

Firecrawl 的入门档是 $16/月，含 5,000 credits，一个标准页面扣 1 credit。在托管型 AI 抓取工具里这个价格不高，但它有个前提：那 5,000 页得是普通页面。目标站挂了 Cloudflare 之类的防护，你要用到的 Stealth Mode 按每页 5 credits 计；让 AI 直接输出结构化字段，同样 5 credits；先爬一遍再提取，一页能吃掉 7 credits。同样是 5,000 credits，实际能抓 5,000 页还是 714 页，取决于你抓的是什么站。

这篇按“抓什么站、抓多少、团队有没有 Python 能力”三件事来分，把 Firecrawl 的套餐、credits 换算和几条影响账单的限制讲清楚，再和 Crawl4AI、Apify 这些放一起对比，方便你直接决定买不买、买哪档。

## 三类需求，分别对应哪款工具

**要给 RAG 或 AI agent 喂干净的网页文本，不想自己维护 Playwright 和代理池**：Firecrawl。它把任意 URL 转成 Markdown 或结构化 JSON，原生集成 LangChain、LlamaIndex，提供面向 Claude Code、Cursor 的 MCP server，支持 PDF 提取和 Python/Node SDK。$16/月 5,000 credits 起步，够一个原型或小团队跑日常文档入库。

**有 Python 团队，要求 IP 来源可审计，抓取量在十万页以上**：Crawl4AI。Apache-2.0 开源，自托管，软件本身不收钱，成本落在代理、浏览器依赖和运维人力上。

**需要现成的平台 Actor，或者要抓 Amazon、Google Maps、LinkedIn 这类固定目标**：Apify。云端 Actor 市场加 Crawlee SDK，Starter 从 $29/月起，按计算资源计费。

> 大多数读者落在第一类：先用 Firecrawl 的 Hobby 档把流程跑通，比一上来自建省事得多。$16/月是订阅制，额度当月不清零就浪费，先估算自己每月真实页数再买。
> 👉 [查看 Firecrawl 当前套餐与价格](https://firecrawl.link/frvps)

## Firecrawl 的套餐与价格

| 套餐 | 每月 credits | 标价 | 计费方式 | 购买 |
| --- | --- | --- | --- | --- |
| Hobby | 5,000 | $16/月 | 订阅制，未用额度不结转 | [查看 Hobby 价格](https://firecrawl.link/frvps) |

Hobby 档已包含 JavaScript 渲染和基础反爬能力。官网还提供面向更高月抓取量的 Growth、Scale 和 Enterprise 档位，公开资料里能确认的是这些档位按用量报价，本文没有拿到可核验的统一标价，下单前请在价格页确认对应额度和单价。

规模化之后单页成本会降下来。第三方拆解给出的高用量抓取成本约 $0.0008/页，Hobby 档按 $16 除以 5,000 算是 $0.0032/页。差距来自量级，不是同一档位的两种说法。

## 5,000 credits 不等于 5,000 个页面

这张表是本文最该看的部分。同样一个月费，页面类型不同，能抓的数量差 5 到 7 倍。

| 抓取方式 | 每页消耗 credits | 5,000 credits 可抓页数 | 折算每页成本 |
| --- | --- | --- | --- |
| 标准抓取 | 1 | 5,000 | 约 $0.0032 |
| Stealth Mode（Cloudflare、Akamai 等防护站） | 5 | 1,000 | 约 $0.016 |
| AI 驱动提取 | 5 | 1,000 | 约 $0.016 |
| 先爬取再提取 | 7 | 约 714 | 约 $0.022 |

决策顺序应该反过来：先看你的目标站里有多少是受保护的，再看要不要 AI 提取，最后才决定买哪档。

- 抓公开文档站、博客、GitHub、arXiv 这类弱防护页面，基本按 1 credit 走，5,000 页够用很久。
- 目标站是电商、招聘、房产、新闻门户，Cloudflare 和 PerimeterX 出现频率高，实际可用页数按五分之一算。
- 需要从页面里抽出固定字段（价格、库存、职位），AI 提取再叠 5 credits；先爬后提取的流水线按 7 credits 计。

一个 RAG 团队最常见的意外，是拿 $16 的标价除以目标页面数，估出“一个月能灌 5,000 篇文档”，跑完发现只灌了一千出头。如果你的语料里受保护站点占比超过三成，按 1,000 到 1,500 页来规划预算更接近实际。

👉 [用 $16 的 Hobby 档先跑一批真实目标页](https://firecrawl.link/frvps)，看后台 credits 消耗对不对得上你的估算，再决定要不要升档。

## 三个会改变账单的细节

**未用完的额度不结转。** Firecrawl 只提供订阅制，当月额度月底清零。这条直接影响“先买大套餐慢慢用”的思路，用不完就是浪费，宁可从小档起、按实际消耗上调。

**不能自带代理。** 代理包含在订阅套餐里，Stealth Mode 按每页 5 credits 计，但代理层已经固化在架构中，没法替换成你自有的住宅代理池。已经有成熟代理资源的团队要意识到，这部分钱是重复付的。

**反爬能力按档位分。** Hobby 提供的是基础能力，针对一级防护目标（Cloudflare、Akamai、PerimeterX）的绕过在更高套餐或作为附加项提供。抓最难的那批站点，光靠 Hobby 不一定够。

对比一下自托管方案的成本结构：Crawl4AI 软件免费，但你得自己装 Playwright 浏览器、配代理、处理重试和目标站改版。它的云端 API 免费额度是每月 1,000 credits。软件不要钱不等于零成本，代理账单和运维时间都要算进去。

## Firecrawl 适合谁，不适合谁

**适合**：做 RAG 数据摄取、要给 AI agent 提供网页访问能力、需要 Markdown 输出来压 token 成本的团队。Firecrawl 声称其 Markdown 比原始 HTML 少用约 67% 的 token，这条对按 token 向模型付费的人是实打实的账。结构简单的页面上，它的提取质量稳定，接入成本低，几行 SDK 调用就能跑。

**不适合**：需要可视化点选、不想写代码的业务人员，Firecrawl 是开发者向的 API 产品，没有无代码界面。手上已经有代理池、抓取量在百万页级别的团队，自建更划算。目标站几乎全是高防护站点、又不想付 5 倍倍率的，也该看看别的方案。

## 和 Crawl4AI、Apify 放一起怎么选

| 工具 | 模式 | 起步价 | 反爬 | 适合 |
| --- | --- | --- | --- | --- |
| Firecrawl | 托管 API，原生 Markdown/JSON | $16/月含 5,000 credits | 高阶套餐或附加项，Stealth 5 credits/页 | RAG 摄取、agent 联网、快速上线 |
| Crawl4AI | 开源自托管（Apache-2.0） | 软件免费，自付代理与浏览器 | 自备 Playwright stealth + 代理 | 有 Python 团队、要 IP 可审计、量大 |
| Apify | 云端 Actor 平台 | Starter $29/月，Scale $199/月，Business $999/月 | 视具体 Actor | 固定平台目标、混合技术团队 |
| ScrapingBee | 托管 API | Freelance $49/月 | 附加项或更高套餐 | 通用抓取、开发者 API |
| Bright Data | 企业级按记录计费 | $1.50/1K records 起 | 捆绑，能力强 | 企业级、最难目标 |

Crawl4AI 的社区规模值得单独说一句：GitHub 88.5k stars、9,247 forks，Apache-2.0，2024 年 5 月建仓，最近一次推送在 2026 年 11 月。它用 Playwright 起无头浏览器，异步取 HTML，再用 PruningContentFilterLXML、BM25ContentFilter 之类的过滤器去掉菜单和页脚，输出保留标题、列表、表格、代码块的 Markdown，支持缓存、会话、代理、Cookie 和钩子。代价是环境要自己搭，JS 密集或反爬严格的站点得自己调浏览器参数。

Apify 的账要算细一点。它按计算资源计费，compute unit 大约 $0.20–$0.30，另外加 Actor 租用费和代理流量费，住宅代理附加项约 $8/GB。针对受保护目标的一次 JavaScript 密集型运行，几天内就能烧完 $29 入门档的额度。

一句话的分界线：抓取和访问是两个独立问题。提取质量决定你花多少 token，访问能力决定你能不能拿到页面。Firecrawl 把两件事打包卖了，省心但代理不能换；Crawl4AI 两件事都交给你，灵活但每样都要自己配。

👉 [确认 Stealth 倍率后再开通 Firecrawl](https://firecrawl.link/frvps)，如果你的目标站大部分是普通页面，这一档的性价比在托管方案里很难被超过。

## 下单前确认这几件事

1. **统计目标站的防护比例。** 抽 20 个 URL 跑一遍，看多少触发 Stealth。超过三成，按 1 credit 估的预算要重算。
2. **确认是否需要 AI 提取。** 只要能拿到干净的 Markdown 自己解析，就别开 AI 提取，省下 4 倍 credits。
3. **算清月消耗再选档位。** 额度不结转，买大了就是白付。
4. **检查现有代理资源。** 已经有住宅代理池的团队，Firecrawl 这笔代理费是重复支出。

## 常见问题

**Firecrawl 能抓 Cloudflare 保护的网站吗？**
能，走 Stealth Mode，按每页 5 credits 计。Hobby 档提供基础反爬，最难的那批目标需要更高套餐或附加项。

**credits 用不完能留到下个月吗？**
不能。订阅制，当月额度按月清零。

**能接自己的代理吗？**
不能。代理已固化在架构里，受保护目标只能按 Firecrawl 的 Stealth 倍率付费。

**非技术用户能用吗？**
它是 API 产品，需要调用 SDK 或接口。要可视化点选、直接导出表格的，应该看无代码类工具。

**5,000 credits 够一个 RAG 项目用多久？**
看页面类型。纯公开文档站，5,000 页能撑几个月的增量更新；要是每周全量重爬一次受保护站点，一个月就见底。

## 最后怎么定

抓公开文档、博客、论文，给 RAG 或 agent 供数据，从 $16 的 Hobby 档起，5,000 credits 按 1 credit/页算是实打实的 5,000 页。目标站以电商、招聘、房产为主，先把预算按 1,000 页算，别按标价除。要 AI 提取字段的，再按 714 页估。

下单前只剩一件事要确认：你的目标 URL 里，到底有多少是需要 Stealth 的。这个比例决定了 $16 是便宜的起步价，还是一个月只够跑一千页的入场券。

👉 [从 Firecrawl 的 Hobby 档开始，按实际 credits 消耗决定要不要升档](https://firecrawl.link/frvps)
