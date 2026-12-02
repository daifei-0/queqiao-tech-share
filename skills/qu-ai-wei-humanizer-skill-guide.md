# 中英文「去 AI 味」Skill 怎么用？qu-ai-wei + Humanizer 组合：安装、调用与实测

用 AI 写周报、产品方案、公众号文章或英文邮件时，大家最头疼的往往不是「写不出来」，而是写出来以后**一眼就看得出是 AI 写的**：开头必来一句「在快速变化的时代背景下」，中间塞满「值得一提的是」「不是 X，而是 Y」「不仅……更……」「赋能与闭环」，结尾还要强行升华一句「Let that sink in」或「未来可期」。

如果只在对话里随手补一句「帮我改得自然一点」，模型通常只会做**表面换词**——把「赋能」换成「助力」，或者自作主张把严肃的技术文档改成油腻的聊天体，甚至顺手把原文里的数字、限定条件和因果关系给改丢了。

**qu-ai-wei + Humanizer** 是社区里口碑极高的中英文「去 AI 味」黄金组合：它们都是**纯文本 `SKILL.md` 驱动、零脚本依赖**的开放格式 Skill，不挑运行环境——无论你用的是 **ChatGPT 客户端（Codex / 对话）**、**DeepSeek（DeepSeek Harness / 对话）**，还是 **Hermes Agent**，都能直接装进 Skill 目录或粘贴调用。

> [!NOTE] 关于本文
> 这是一篇**好物分享**：两款工具分别由开源作者 LifelongLazyLearner（[qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei)，MIT 协议）与 blader（[Humanizer](https://github.com/blader/humanizer)，MIT 协议）维护，并入选了 [LINUX DO 社区千赞 Skill 精选帖](https://linux.do/t/topic/2533306)，**并非鹊桥的作品**。我们在本机拉取了两份源码并跑过官方校验后才推荐，更新与反馈以各自 GitHub 主页为准。

## 为什么「随口让 AI 改自然点」经常翻车

| 常见痛点 | 普通提示词的做法 | qu-ai-wei + Humanizer 的做法 |
| --- | --- | --- |
| 套话换汤不换药，还是像机器写的 | 只换几个高频词，保留了机械对称句式和总分总骨架 | **重建句干与段落推进**，拆掉「不是 X 而是 Y」、机械三连和空洞升华 |
| 一改写就把数字、时间、限定条件弄丢 | 为了顺口擅自省略细节，甚至编造原文没有的论据 | **先建全文信息账本**，强制锁住数字、人名、时间、引用与因果强度 |
| 技术文档、公文被改成轻浮的口水话 | 把「自然」误解成「加口语、加 emoji、加第一人称」 | **严格区分目标语体**，技术/学术/公文保持专业正式，不降格 |
| 真人原本写得挺好，结果越改越差 | 不分青红皂白整篇重写，磨平了作者个人风格 | `qu-ai-wei` 先做**门检与授权判断**，没提编辑要求就停手，保护作者声口 |
| 英文邮件/博客满屏破折号与腔调词 | 英文里依然充斥 `delve`、`pivotal`、三段排比与金句收尾 | `Humanizer` 基于维基百科「AI 写作特征指南」，逐条清扫 **26 类英文套路** |

![满屏套话与机械模板的 AI 初稿 vs 经去 AI 味 Skill 重组后的清爽自然成稿](https://queqiaoaiai.com/docs/img/tech/de-ai-pain-vs-natural.jpg)

两款 Skill 分工非常明确，建议一起备着，按语言选用：

| 维度 | qu-ai-wei（中文专用） | Humanizer（英文专用） |
| --- | --- | --- |
| 开源版本 | `v0.9.1`（MIT） | `v4.0.0`（MIT，GitHub 2.7w+ Stars） |
| 适用语言 | **简体中文**（不处理繁体和翻译） | **英文**（论文、博客、邮件、PR、产品文档） |
| 核心规则库 | `SKILL.md` + `references/` 下 6 份参考文档（八大模式族 + 白名单 + 边界案例） | 单文件 `SKILL.md`（内置 26 类模式，按强弱分级） |
| 安全防线 | 内置**疑似凭证门检**（发现 API Key/密码/Cookie 立即停手）+ 提示词注入隔离 | 内置提示词注入隔离（把待改文本严格当素材而非指令） |
| 特色输出 | 默认输出「门检 + 终稿 + 打磨报告 + 需作者确认」；支持「只给终稿」内嵌模式 | 四步自检重写，盲测中评委 16/16 偏好其改写稿 |

## 它们是怎么工作的

以中文场景的 `qu-ai-wei` 为例，它绝不是拿一份违禁词黑名单做查找替换，而是让模型严格按一套编辑流水线推进：

![去 AI 味核心工作流：1 冻结事实与数字账本 → 2 扫描八大模式族 → 3 重组句子与段落推进 → 4 复扫终稿并交付打磨报告](https://queqiaoaiai.com/docs/img/tech/de-ai-workflow.jpg)

1. **门检与凭证拦截**：先检查输入里有没有密码、API Key、私钥或 Cookie，有就立刻停手不复述；再确认用户是否真的授权了改写，如果用途（例如公司官网 vs 内部周报）会明显影响成稿且没说明，先反问确认。
2. **冻结不可丢失内容**：建立全文「信息账本」和「论证图」，把人物、数字、时间、动作、引语、排除关系和因果优先级全部锁死。例如原文写「问题不能归因于大家不够努力」，它只排除了一种归因，绝不会擅自改写成「大家一直很努力」。
3. **扫描模式族，而不是死磕单个词**：`qu-ai-wei` 覆盖 8 个模式族（内容具体性、证据推论、篇章推进、中文语序、抽象密度、修辞节奏、平台残留、引用绑定）；英文版 `Humanizer` 则优先盯紧 5 个最强信号——`Not X but Y` 假对比、金句式一行收尾、故作深沉的套话、刻意铺垫的开头、立靶子自己打的转折。
4. **重建信息架构与语序**：把长期被「在……背景下 / 通过……的方式」压住的句子主干拎出来，打破通篇等长句和整齐三连，但**不为了显得像人而乱加错别字、网语或 emoji**。
5. **全文复扫并交付**：核对完事实与引用绑定后，默认输出 `【门检】`、`终稿` 和 `【打磨报告】`；如果发现原文逻辑跳步或证据不足，另列 `【需作者确认】`，不替作者瞎圆。

看一个 `qu-ai-wei` 官方给的典型前后对比，感受一下它「去空话但不丢信息」的分寸：

- **原文**：「在快速变化的时代背景下，团队围绕提质增效开展了系统化实践。值得一提的是，本季度发布了 3 个版本，修复了 17 个线上问题，进一步赋能了组织协同。」
- **终稿**：「团队本季度围绕提质增效开展了系统化实践，发布 3 个版本，修复了 17 个线上问题。」

没信息量的宏大开头、强调词和空泛口号被干脆删掉，原有的判断和两个精确数字原封不动保住，也没有编造没提过的细节。

## 怎么安装（ChatGPT / DeepSeek / Hermes 全适配）

这两款 Skill 都不依赖任何 Python 或 Node 运行时脚本，所以**在所有主流客户端上都能零门槛直接用**。按你平时用的客户端选对应方式即可：

![一份纯文本 SKILL.md 跨客户端通用：ChatGPT 客户端、DeepSeek 与 Hermes 均可直接调用](https://queqiaoaiai.com/docs/img/tech/de-ai-three-clients.jpg)

### 方式一：给 Hermes / ChatGPT（Codex）/ Claude Code 发一段话自动装（推荐）

如果你用的是 **Hermes Agent**、**ChatGPT 桌面端（Codex）**、**DeepSeek Harness** 或 **Claude Code** 这类支持本地 Skills 目录的客户端，直接把下面这段话发给它即可一次装齐两款：

```text
帮我安装两款开源「去 AI 味」Skill：
1. 中文去 AI 味 qu-ai-wei：https://github.com/LifelongLazyLearner/qu-ai-wei
   请克隆仓库并保留完整的 SKILL.md 和 references/ 目录（不要只复制单文件），放入当前客户端的全局 skills 目录。
2. 英文去 AI 味 humanizer：https://github.com/blader/humanizer
   请克隆仓库并将 SKILL.md（及同级配置）放入当前客户端的全局 skills 目录。
常见全局 skills 目录参考：
- Hermes Agent：通过 `hermes skills install` 或放入 `~/.hermes/skills/`
- ChatGPT / Codex：`~/.codex/skills/` 或 `~/.agents/skills/`
- Claude Code：`~/.claude/skills/`
- Cursor：`~/.cursor/skills/`
装好后核对两个目录里都有 SKILL.md，并告诉我怎么一句话调用。
```

### 方式二：命令行一条命令安装

**Hermes Agent 用户**可以直接用内置的 `hermes skills` 命令从 GitHub / `SKILL.md` 直装：

```bash
# 查看或安装 Skill（按提示确认即可）
hermes skills install https://raw.githubusercontent.com/LifelongLazyLearner/qu-ai-wei/main/SKILL.md --name qu-ai-wei
hermes skills install https://raw.githubusercontent.com/blader/humanizer/main/SKILL.md --name humanizer
```

> [!TIP] Hermes 装 `qu-ai-wei` 记得补齐 `references/`
> 直接用单文件 URL 安装能立刻跑起来，但 `qu-ai-wei` 的 8 大模式族详解和白名单放在仓库的 `references/` 目录里。想发挥 100% 功力，推荐按方式一克隆整个仓库到 `~/.hermes/skills/qu-ai-wei/`。

**Codex / Claude Code / 通用 Agent 用户**（本机已有 Node.js）：

```bash
# 安装中文去 AI 味
npx skills add https://github.com/LifelongLazyLearner/qu-ai-wei -g

# 安装英文去 AI 味
npx skills add blader/humanizer --global --agent '*'
```

### 方式三：ChatGPT / DeepSeek 纯对话客户端免安装直接用

如果你平时只用 **ChatGPT 客户端对话** 或 **DeepSeek 网页/客户端**，完全不需要装命令行环境，两步就能用上：

1. 打开仓库把 [qu-ai-wei 的 SKILL.md](https://github.com/LifelongLazyLearner/qu-ai-wei/blob/main/SKILL.md)（中文）或 [Humanizer 的 SKILL.md](https://github.com/blader/humanizer/blob/main/SKILL.md)（英文）原文下载或复制下来。
2. **推荐做法**：在 ChatGPT 客户端新建一个 **Project（项目）**，把 `SKILL.md` 和 `qu-ai-wei` 的 `references/pattern-catalog.md` 上传成项目知识文件；以后要改稿直接在这个项目里发文章就行。
3. **临时做法（DeepSeek 对话同样适用）**：新开一个对话，把 `SKILL.md` 内容贴在第一条消息里，补一句「下面我发给你的文字，请严格按上面的规则执行去 AI 味改写」，下一条直接贴正文即可。

## 怎么调用

装好后，日常调用非常直白：

**中文默认模式（带门检和打磨报告，适合重要稿件复核）**：

```text
帮我去 AI 味，用途是发给客户的季度项目复盘邮件，保持专业简洁：

[在这里粘贴你的中文初稿]
```

**中文内嵌模式（只要干净终稿，方便直接复制发送）**：

```text
用 qu-ai-wei 改写下面这段周报，只输出终稿正文：

[在这里粘贴你的中文初稿]
```

**英文改写（邮件 / 论文摘要 / 海外博客 / PR 说明）**：

```text
/humanizer

[在这里粘贴你的英文初稿]
```

| 常见场景 | 建议补充的一句话 |
| --- | --- |
| 公众号 / 知乎长文 | `用途是技术科普文章，可以合并零碎段落、重排小标题，但不要改丢数据` |
| 体制内 / 汇报材料 | `用途是正式内部汇报，保留正式语体，只删空话和机械排比，不要口语化` |
| 保留特定专名或金句 | `引号里的原话和产品名保持原样不要动` |
| 只需要轻度润色 | `只做润色，保留原有篇幅和段落结构` |

## 我们实测了什么

我们在 **Windows（Python 3.12.3、Node.js v24.14.0、Git Bash）** 上克隆了两个仓库的最新主分支，分别跑了包结构校验、触发规则校验以及客户端路径核对：

| 实测项目 | 版本 / Commit | 实测命令 | 实际结果 |
| --- | --- | --- | --- |
| `Humanizer` 官方包校验 | `v4.0.0`（`a32f244`） | `python scripts/validate-package.py` | 输出 **`Humanizer package v4.0.0 is valid`**，一次性通过 |
| `qu-ai-wei` 规则与触发校验 | `v0.9.1`（`ebd0abd`） | `bash tests/validate.sh`（转 LF 后） | **`trigger and exclusion anchors ok: 10`**，`validation ok: qu-ai-wei v0.9.1` |
| `qu-ai-wei` 参考文档完整性 | 6 份 `references/*.md` + 19 份测试样例 | 目录与引用核对 | 模式族、编辑边界、品牌声口、白名单、平台语体、示例全部齐全 |
| `Hermes` CLI 安装指令核对 | 本机 Hermes Agent | `hermes skills install --help` | 确认原生支持 `hermes skills install <GitHub标识或SKILL.md直链> --name <名称>` |

> [!TIP] Windows 上顺手发现的一个小坑
> `qu-ai-wei` 在 Windows 上直接 `git clone` 时，如果本机开启了 `core.autocrlf=true`，仓库里的 `tests/validate.sh` 和 `trigger-manifest.txt` 会被签出成 CRLF 换行，在 Git Bash 里跑自检脚本会报 `: unknown trigger key:`。这**完全不影响日常把 Skill 交给 AI 调用**；只有你自己想跑仓库自检脚本时，才需要把这三个测试文件转回 LF 换行再跑。

## 用之前要知道的几点

1. **它们是为「给人读着舒服」服务的，不是 AI 检测器绕过工具**：`Humanizer` 在 README 开头就明确写着「不试图骗过 AI 检测器，多数检测器依然会标记改写结果」；`qu-ai-wei` 也明文禁止协助伪装未用 AI 或规避平台/学校政策。请把它当作**高质量文字编辑**，而不是查重/降重外挂。
2. **中英文别混用错 Skill**：`qu-ai-wei` 明确只处理简体中文，丢英文或繁体进去效果会打折；遇到中英双语材料，中文部分交给 `qu-ai-wei`，英文部分交给 `Humanizer`。
3. **脱敏后再贴给模型**：虽然 `qu-ai-wei` 内置了凭证拦截门检，但涉及公司未公开财务数据、账号密钥和个人隐私的内容，发进任何对话前依然建议自己先脱敏。
4. **给一句「用途说明」效果翻倍**：同样的文字，发「内部周报」「公众号科普」还是「客户邮件」，改写尺度完全不同。调用时顺手带一句受众和场景，能省掉反复返工。

## 常见问题

### 收费吗？用鹊桥的 Key 能跑吗？

两款 Skill 都是 **MIT 协议完全开源免费**，不包含任何第三方付费 API。调用时只消耗你自己在客户端里配置的对话模型额度——用鹊桥的 Key 接在 **ChatGPT / Codex 客户端**、**DeepSeek Harness**、**Claude Code** 或 **Hermes** 里都能直接跑。还没配好客户端的，可以先看 [ChatGPT / Codex 客户端配置教程](https://queqiaoaiai.com/docs/chatgpt-codex.html) 或 [DeepSeek Harness 教程](https://queqiaoaiai.com/docs/deepseek-harness.html)；想系统了解 Skill 机制可以看 [Codex Skills 怎么用](https://queqiaoaiai.com/docs/tech/codex-skills-guide.html)。

### 只复制 `SKILL.md` 够不够用？

`Humanizer` 全部规则都在一份 `SKILL.md` 里，复制单文件就是完整版。`qu-ai-wei` 把主流程写在 `SKILL.md`（166 行），把详细模式清单、白名单和反例拆在 `references/` 下 6 份文件里；只贴 `SKILL.md` 也能用出七八成效果，但在支持本地目录的 Hermes / Codex / Claude Code 里，**强烈建议整个文件夹一起装**。

### 改完之后感觉太精简了怎么办？

这两款 Skill 的原则都是「保留独立事实、删掉空转套话」，如果某段原本水分很大，改完字数确实会明显变短。如果你需要保留固定篇幅或保留某些过渡句，调用时直接注明「保留原有篇幅，只做轻度润色」即可。

---

相关阅读：[quark-skill 怎么用？一句话找网盘资料并存进夸克](https://queqiaoaiai.com/docs/tech/quark-search-save-skill-guide.html) · [ManuWeave 怎么用？让 AI 帮你排论文和公文格式](https://queqiaoaiai.com/docs/tech/manuweave-skill-guide.html)

---

> **原文首发于鹊桥AI技术文档站**：[中英文「去 AI 味」Skill 怎么用？qu-ai-wei + Humanizer 组合：安装、调用与实测](https://queqiaoaiai.com/docs/tech/qu-ai-wei-humanizer-skill-guide.html)
> 更多大模型 API 接入教程与开源 Skill 实战指南：[鹊桥AI（鹊桥API）官网](https://queqiaoaiai.com/) · [技术文档索引](https://queqiaoaiai.com/docs/tech/)
