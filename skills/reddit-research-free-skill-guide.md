# reddit-research 怎么用？完全免费免 Key 的舆情调研 Skill：安装、工作流与黄金价格波动实测

很多人想让 AI 帮自己做市场调研、选品痛点分析或热点舆情复盘，一搜开源数据采集 Skill，经常会遇到一个现实门槛：虽然 Skill 本身免费，但底层调用的是红狐数据、TikHub 等第三方付费数据接口，**还得另外去别家网站注册账号、充钱买积分，小白折腾两步就劝退了**。

如果你想找一款**现在免费试用、长期用也完全不用向第三方数据接口掏钱**的调研 Skill，同作者开源的 **reddit-research** 是非常省心的选择：它不直连限流严格的 Reddit 官网，而是走公开免认证的 **Arctic Shift 档案接口**，**不用申请任何数据 API Key、不用绑卡、不用买服务器**，只用本机 Python 标准库就能拉取指定社区近几个月甚至更长时间的帖子和完整评论树。

> [!NOTE] 关于本文
> 这是一篇**好物分享**：项目由开源作者 `liangdabiao` 开源分享，**并非鹊桥的作品**。我们在实际环境完整跑通了它的探测与评论树脚本，并以近期最受关注的**黄金价格波动**做了真实数据抓取验证才推荐。

## 为什么选它（对比常见付费数据 Skill）

| 对比项 | 常见社媒付费数据 Skill（如红狐 / TikHub） | **reddit-research（长期免费免 Key）** |
| --- | --- | --- |
| 数据接口费用 | 需向第三方平台按次充值（几分钱/次，批量跑容易累积） | **0 元**，走公开免认证接口，长期无接口费 |
| 注册与配置门槛 | 要额外注册第三方账号、申请 Token、配环境变量 | **免注册、免 Key**，装好 Skill 就能直接抓 |
| 覆盖场景 | 偏国内抖音、小红书、公众号等平台 | 全球趋势、跨境选品、消费电子/软件口碑、大宗商品（如黄金）海外散户情绪 |
| 防 AI 编造机制 | 需用户自己核对原始 JSON | 内置 `verify_citations.py` **数字闭环校验**，每条结论强制核对原帖 ID、赞数和日期 |

![被付费墙和繁琐 Key 卡住 vs 用免费免 Key 的 reddit-research 轻松拉取一手讨论数据](https://queqiaoaiai.com/docs/img/tech/reddit-free-vs-paid.jpg)

## 它是怎么工作的（六步防跑偏流水线）

很多 AI 联网搜索只随便翻三五条网页就下结论，极容易以偏概全。`reddit-research` 把调研拆成了 6 个自带脚本的硬步骤：

![reddit-research 四阶段核心流水线：探测活跃度 → 断点续传全量拉取 → 情绪/痛点分类与评论树补刀 → 原帖数字闭环校验](https://queqiaoaiai.com/docs/img/tech/reddit-workflow-pipeline.jpg)

1. **先探测活跃度（`probe_subreddit.py`）**：先查目标板块近 N 天精确帖量和最新发帖日期，日均低于 1 帖的冷门板块直接排除，不拿废数据硬写报告。
2. **断点续传拉取（`fetch_subreddit.py`）**：按时间窗口分页抓取并实时落盘，中途断网重跑直接续传，已抓数据不丢失。
3. **本地过滤与体检（`analyze_title_level.py`）**：不在搜索接口里碰运气，而是把标题和正文拉回本地做正则统计，先检查数据相关性，防止混入无关水帖。
4. **定向抓评论树（`comment_tree.py`）**：专门挑高争议、高互动的讨论帖抓嵌套评论（避开只有“好看/真棒”的晒图帖），提取真实购买意愿、困惑点与反对意见。
5. **双模式产出**：轻量问「最近大家在聊什么」直接出痛点与趋势计数；做深度选品或竞品调研时自动切 7 模块商业报告。
6. **数字闭环校验（`verify_citations.py`）**：交稿前自动核对报告里引用的每一条原帖 ID、点赞数、评论数和日期是否与原始数据完全一致，杜绝 AI 编造链接。

## 实测案例：用它抓近三个月「黄金价格波动」一手数据与结论

为了检验它到底能不能产出真结论，我们没用任何付费数据 Key，直接用 `reddit-research` 对黄金核心讨论社区 **`r/Gold`** 跑了一遍 **2026 年 9 月—11 月（近 90 天）** 实测，再对照国内市场公开走势，形成一份阶段数据结论。

![黄金波动实测案例：结合近 90 天海外社区情绪数据与国内金价走势形成多空判断](https://queqiaoaiai.com/docs/img/tech/reddit-gold-case-study.jpg)

### 实测第一步：探测社区体量与月度情绪变化

运行 `python3 scripts/probe_subreddit.py Gold --days 90`（耗时约 1 秒，零 Key 一次通过）：

- **`r/Gold` 近 90 天精确帖量**：**4,343 帖**（日均 **48.3 帖**，最新帖截至 `2026-11-28`），样本极其活跃。

我们进一步按 9 月、10 月、11 月各抽取月末 100 帖做关键词情绪统计，可以一眼看出这三个月市场心态的真实拐点：

| 月份（每月末 100 帖抽样） | 价格波动相关帖占比 | 跌势 / 恐慌词提及 | 抄底 / 看多买入词提及 | 当月高互动代表帖（原帖实证） |
| --- | --- | --- | --- | --- |
| **2026 年 9 月** | **17%** | 16% | 33% | `9-29` *Buying the dip*（1,050 赞 · 47 评）— 社区仍以晒实物为主，波动焦虑尚轻 |
| **2026 年 10 月** | **34%（直接翻倍）** | **23%（三月峰值）** | 34% | `10-30` *For what reason did Gold not increase in value...*（**294 评**）、`10-31` *Here's why gold is going down right now*（311 赞 · **144 评**） |
| **2026 年 11 月** | **33%（维持高位）** | **20%（恐慌回落）** | **37%（三月新高）** | `11-25` *Inflation up Gold Down ... WTF ?*（88 评）、`11-26` *Bought the dip*（326 赞）、`11-27` *Gold back in business? +2.5%*（58 评）、`11-27` *Advice for the next few weeks - from a 90 year old*（**100 评**） |

### 实测第二步：定向抓评论树，看懂「为什么跌」和「现在怎么选」

接着用官方 `scripts/comment_tree.py` 拉取 11 月底 3 条最高争议帖（`1y5mgro`、`1y6mdnw`、`1y6hpnd`）的评论树，结合国内 9–11 月行情（2026 年初国际金价曾摸高 5,500–5,600 美元/盎司、国内基础金价一度逼近千元，11 月下旬国际金价一度跌破 3,500 美元、国内基础金价回落至 760–890 元/克区间，11-27 单日深 V 反弹约 +2.5%），可以得出非常清晰的**阶段数据结论**：

1. **当前所处状态：恐慌高点已过，进入「流动性换手 + 高位宽幅震荡」期**
   - 10 月是恐慌和质疑最集中的月份（波动讨论占比从 17% 暴涨到 34%，恐慌词达 23% 峰值），大量帖子反思「前期涨得太急、该回调挤泡沫」（如 10-30 热帖 *Lets be real, we shot up way more than we should have*）。
   - 到 11 月下旬，恐慌词回落至 20%，高赞评论点破了“通胀走高金价反跌”的核心原因——**流动性挤兑下变现需求**（热评原话：*"Gold is being liquidated for cash"* / *"so does stocks, crypto, etc."*，即连同股票和加密资产一起被抛售换现金）。
2. **短期能不能立刻回到 1,000 元/克，还是会继续深跌？**
   - **短期难一口气直回 1,000 元/克（基础金价）**：美国高利率韧性压制无息资产估值、前期获利盘与 ETF 流出尚未完全消化，加上 11 月下旬国内交易所与各大银行密集发风险提示，缺少突发强催化时上方套牢压力明显。
   - **但也极难无底线崩盘**：无论国内北京菜百/深圳水贝的线下抢金，还是海外 `r/Gold` 在 11 月升至三个月新高的 **37% 抄底看多占比**（大量用户晒出折合 ~3,750 美元/盎司实盘接盘），叠加全球央行长期购金托底，3,500 美元附近已形成强承接带。
   - **综合判断**：当下既不是“闭眼梭哈立刻重返千元”的单边狂热期，也不是“崩盘归零”的踩踏初期，而是**多空分歧剧烈的宽幅震荡筑底阶段**；普通人更适合控制仓位、分批配置，切忌加杠杆猜短期顶底。

> [!TIP] 免责说明
> 以上黄金分析仅用于演示 `reddit-research` 如何从零付费接口拉取真实一手数据并形成量化结论，**不构成任何投资建议**。

## 怎么安装（ChatGPT / Codex / Hermes / Claude Code 通用）

前提只要本机有 **Python 3**（不需要装任何第三方 pip 包，也不用买服务器、不用申请 Reddit 账号）。

### 方式一：发一段话给 AI 全程自动装（推荐）

把下面这段话直接发给 **ChatGPT（Codex）**、**Hermes Agent** 或 **Claude Code**：

```text
帮我安装完全免费、免 API Key 的开源调研 Skill「reddit-research」：
1. 把 https://github.com/liangdabiao/reddit-research 克隆（git clone --depth 1）到当前客户端的全局 skills 目录：
   - ChatGPT / Codex：~/.codex/skills/reddit-research
   - Hermes Agent：~/.hermes/skills/reddit-research
   - Claude Code：~/.claude/skills/reddit-research
   - Cursor：~/.cursor/skills/reddit-research
2. 检查本机 python3 可用（本 Skill 仅依赖 Python 标准库，无需 pip install）。
3. 跑一次轻量冒烟测试确认网络畅通：
   python scripts/probe_subreddit.py Gold --days 7
4. 装完告诉我怎么用一句话开始调研。
```

### 方式二：装好后怎么一句话调用

重启客户端后，直接按你的业务问题提问即可：

```text
用 reddit-research 调研 r/Gold 最近 90 天关于金价下跌和抄底的讨论趋势，
按月统计情绪变化，挑出高互动争议帖抓评论树，最后给我一份带原帖链接的数据结论。
```

跨境电商和产品经理也很适合这样用：

```text
用 reddit-research 调研 r/espresso 最近 90 天用户对家用浓缩咖啡机的主要抱怨和退货原因，
整理出 Top 5 痛点评分卡和竞品口碑对比，全部附 Reddit 原帖链接。
```

## 用之前要知道的三件事

1. **数据接口永久免费，但对话仍消耗你自己的模型额度**：抓数据本身 0 费用；AI 分析几十条帖子和评论树时消耗的是你客户端里接的大模型额度（用鹊桥的 Key 接在 ChatGPT / Codex / DeepSeek Harness / Hermes 里都能直接跑）。
2. **它只抓公开的 Reddit 历史档案**：适合做**跨境电商选品、出海产品口碑、全球金融/科技热点舆情**；如果你需要的是小红书、抖音、公众号的国内平台实时数据，才需要考虑付费数据接口。
3. **不要直连 `reddit.com` 盲爬**：务必让 AI 按 Skill 规则走内置的 Arctic Shift 脚本并开启断点续传，既稳定又不用折腾登录 Cookie。

---

相关阅读：[公司深度背景调查 Skill 怎么用？让 AI 把一家公司查清楚](https://queqiaoaiai.com/docs/tech/company-background-investigation-skill-guide.html) · [中英文「去 AI 味」Skill 怎么用？qu-ai-wei + Humanizer 组合](https://queqiaoaiai.com/docs/tech/qu-ai-wei-humanizer-skill-guide.html)

---

> **原文首发于鹊桥AI技术文档站**：[reddit-research 怎么用？完全免费免 Key 的舆情调研 Skill：安装、工作流与黄金价格波动实测](https://queqiaoaiai.com/docs/tech/reddit-research-free-skill-guide.html)
> 更多大模型 API 接入教程与开源 Skill 实战指南：[鹊桥AI（鹊桥API）官网](https://queqiaoaiai.com/) · [技术文档索引](https://queqiaoaiai.com/docs/tech/)
