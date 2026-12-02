# quark-skill 怎么用？一句话找网盘资料并存进夸克：安装、调用与实测

平时找公开课件、开源电子书或教程资料，最折腾的往往不是「找」，而是后面那一连串机械操作：打开搜索站搜关键词 → 点开看是不是夸克链接 → 复制链接 → 切回夸克网盘粘贴 → 点开却发现**分享已失效** → 重来一遍；好不容易存进去，过两天又忘了存在哪个目录。

网上也有不少自动化转存脚本，但大多要你**手动抓浏览器 cookie**，甚至自己搭一套后端服务。cookie 一旦泄露风险不小，网盘网页接口一改脚本就全挂。

**quark-skill**（Skill 名 `quark-search-save`）走的是另一条更干净的路：它不抓 cookie、不逆向网页接口、也不用起常驻服务，而是把两段现成能力接进智能体的一次对话里——**PanSou 聚合搜索 + 夸克官方网盘 Skill 转存**。你在对话里说一句话，Agent 负责搜、验链接、等你挑、转存、回查保存路径，连载资料以后还能追更。

> [!NOTE] 关于本文
> 这是一篇**好物分享**：项目由开源作者 TTNAN 创作并在 [LINUX DO 社区](https://linux.do/t/topic/3198060) 开源自荐（MIT 协议），**并非鹊桥的作品**。我们在 Windows 上拉取代码做了完整实测才推荐。版权、更新和问题反馈以 [GitHub 主页](https://github.com/TTNAN/quark-skill) 为准。

## 它解决哪些痛点

| 痛点 | 它的做法 |
| --- | --- |
| 搜资料要在搜索站和网盘间来回切五六次窗口 | 全部收进一次 Agent 对话：说一句「帮我找 XX 存到夸克」即可 |
| 搜出来的链接经常点开就失效，白忙活 | 转存前调官方 `share-detail` 逐条预检，**明确失效的直接剔掉**，附带文件数与内容预览 |
| 第三方转存脚本要抓 cookie，账号不安全还容易失效 | 授权和转存全程走**夸克官方 Skill**（`login` / `saveas`），本仓库不碰任何凭据 |
| 整个分享动辄几十 GB，其实只要其中一两份 PDF | 支持在分享内 `share-search` 精准挑文件，只转存选中的几份 |
| 连载课程每周更新，每次都要重新找链接、重复存 | 存过一次后说「看看有没有更新」，调 `get-share-update-files` 与 `saveas-update` 只补新增文件 |
| 装依赖太麻烦，Python 包和 Node 环境老报错 | 自身脚本只用 Python 3.9+ 标准库（零 `pip install`）；缺夸克官方 Skill 时自动从官方地址装 |

![传统手动翻找、抓 cookie 风险 vs 用 quark-skill 一句话交给 AI 搜、验、存](https://queqiaoaiai.com/docs/img/tech/quark-skill-pain-vs-easy.jpg)

和常见方案放在一起看，边界非常清楚：

| 做法 | 要不要抓 cookie | 要不要部署服务 | 转存方式 | 主要风险 |
| --- | --- | --- | --- | --- |
| 手动搜 + 手动存 | 否 | 否 | 浏览器手点 | 切窗口繁琐，链接常失效 |
| 第三方抓 cookie 脚本 | **要** | 常常要 | 逆向网页接口 | 凭据泄露、接口变更即失效 |
| **quark-skill** | 否 | 否（只装一个 Skill） | 夸克官方 Skill `saveas` | 授权走官方 OAuth，本仓库不碰凭据 |

## 它怎么工作

Skill 本身只包含一份 `SKILL.md` 和四个纯 Python 标准库脚本（`find_quark_cli.py`、`install_quark_skill.py`、`pansou_search.py`、`check_links.py`），不附带、也不修改夸克官方的任何代码。一次完整任务按五步推进：

![quark-skill 工作流：1 一句话发起 → 2 PanSou 聚合搜索 → 3 官方 CLI 预检剔除失效链接 → 4 选定版本或单文件 → 5 官方 saveas 转存、回查目录并支持追更](https://queqiaoaiai.com/docs/img/tech/quark-skill-workflow.jpg)

1. **准备环境（首次用时）**：`find_quark_cli.py` 自动扫描 `.claude/skills`、`.codex/skills`、`.cursor/skills`、`.workbuddy/skills` 等常见目录，找夸克官方 Skill（`quarkclouddrive`）并用 `node quark-drive.cjs --help` 验证可用性。如果没装，先**征得你同意**，再由 `install_quark_skill.py` 向夸克官方接口（`open-api-drive.quark.cn`）拿最新版下载地址（强制校验 `*.quark.cn` HTTPS 域名），解压并运行官方 `scripts/install.sh`，随后引导你通过官方 `login` 完成浏览器授权。
2. **聚合搜索**：Agent 从你的原话里提取核心资源名（自动去掉「帮我找」、书名号、年份和版本修饰词），调用 `pansou_search.py` 请求 PanSou 公共实例（默认 `https://so.252035.xyz`，无需 Key），只保留 `pan.quark.cn` 链接，去重、补齐提取码并按日期倒序排列。遇到冷启动返回空或临时网络波动时，用**同一个关键词**按 5 / 10 / 15 秒自动退避重试。
3. **链接预检**：`check_links.py` 并发（默认 3 路）调用官方 CLI 的 `share-detail`，只剔除明确失效的链接（已知失效码 `41004 / 41006 / 41007` 或空分享），把能用的前 5 条补上**文件总数、大小和前 3 个文件名预览**；遇到限流或超时这类拿不准的情况，不误杀，标成「未验证」交给你判断。
4. **你来挑选（支持只存部分文件）**：Agent 把前 5 条排成表格让你确认，**你不点头绝不自动转存**。如果你说「要第 1 个，只要第 3 章」或「只要 PDF」，它会用官方 `share-search` 或 `share-detail` 在分享里挑出具体文件的 `fid`。
5. **转存与回查（附带追更）**：调用官方 `saveas`（带提取码时自动补 `--passcode`；你没指定目录就用夸克默认位置），完成后再用官方 `search` 回查确认，把真实的 `save_path` 原文告诉你。以后连载资源有新增时，直接说「看看有没有更新」，它用 `get-share-update-files` 列出新增文件，你同意后 `saveas-update` 只补新增部分。

作者把行为约定设计得非常保守：**不乱改关键词、不编造链接、不替你做主转存、装任何东西前先问你、转存失败就停下把官方原始报错告诉你**，避免 Agent 擅作主张往网盘里塞一堆垃圾。

## 怎么安装

前提条件很简单：本机有 **Python 3.9+**（不用装任何第三方 pip 包）和一个夸克网盘账号。Node.js 16+ 如果没装，夸克官方安装脚本会在首次安装时自动检查处理。

### 方式一：把一段话粘给 Agent 全程自动装（推荐）

不用自己敲路径。把下面这段话**直接粘给 Claude Code、Codex、Cursor 或 WorkBuddy**，它会自动检查环境、装好 Skill 并验证脚本可用：

```text
帮我安装开源 Agent Skill「quark-skill」（quark-search-save）：
1. 检查本机有没有 Python 3.9 及以上（python --version 或 python3 --version），
   以及是否能找到 bash（Windows 下如果装了 Git for Windows，后续跑官方安装脚本时
   请把 C:\Program Files\Git\bin 加入 PATH 或用 Git Bash 执行）。
2. 把 https://github.com/TTNAN/quark-skill 下载到临时目录（git clone --depth 1），
   把其中 skills/quark-search-save 整个文件夹（含 SKILL.md 和 scripts/，不能只复制 SKILL.md）
   复制到当前客户端的全局 skills 目录：
   - Claude Code：~/.claude/skills/
   - Codex：~/.codex/skills/ 或 ~/.agents/skills/
   - Cursor：~/.cursor/skills/
   - WorkBuddy：~/.workbuddy/skills/
3. 用自带脚本做一次冒烟检查：
   - python scripts/find_quark_cli.py --json（看是否已装夸克官方 Skill）
   - python scripts/pansou_search.py --kw "算法导论" --limit 3
4. 如果还没装夸克官方网盘 Skill（quarkclouddrive），先询问我，我同意后再用
   scripts/install_quark_skill.py 从夸克官方地址安装并引导我完成 login 授权。
5. 装完告诉我怎么用一句话调用它。
```

### 方式二：一条命令安装

如果你已经装了 Node.js，也可以直接用 `skills` CLI 全局安装：

```bash
npx skills add TTNAN/quark-skill -g -y
```

装好后重启客户端，第一次对话触发它时，它会自动发现缺少夸克官方 Skill，征得你同意后从官方地址装好并弹出浏览器授权页。

> [!TIP] 别只复制 `SKILL.md`
> 如果选择手动 `git clone`，务必复制**整个** `skills/quark-search-save/` 目录——里面 `scripts/` 下的 4 个 Python 脚本负责搜索、定位、安装和预检，只拷贝 `SKILL.md` 是跑不起来的。另外夸克官方要求把 `quarkclouddrive` 装在智能体的**全局** skills 目录，不要装进某个单项目目录。

## 怎么调用

最简版，一句话搞定：

```text
帮我找一下《深入理解计算机系统》的课件，存到夸克网盘
```

拿到表格后，常见后续指令示例：

| 你想做什么 | 直接这样说 |
| --- | --- |
| 整份存下 | `要第 1 个` |
| 只存分享里的一部分 | `要第 1 个，只要第 3 章` / `只要 PDF，不要视频` |
| 存进指定目录 | `要第 2 个，存到夸克的 /学习/计算机 里` |
| 连载资料追更 | `之前存的那个分享有更新吗？有的话把新增的存下来` |

如果是支持的定时任务智能体，还可以说「每天晚上 10 点帮我看看这个分享有没有更新，有就存下来」。

## 我们实测了什么

我们在 **Windows（Python 3.11.15、Node.js v24.14.0）** 上克隆了仓库最新主分支（`v1.3.6`），实际跑了离线单测、官方 Skill 自动安装、多关键词实时聚合搜索和并发链接预检四项测试：

![Windows 实测场景：64 项单测全通过、PanSou 自动重试拿结果、官方 CLI v1.0.25 自动装好并验证](https://queqiaoaiai.com/docs/img/tech/quark-skill-test-scene.jpg)

| 实测项目 | 实测命令 / 关键词 | 实际结果 |
| --- | --- | --- |
| 离线单元测试 | `python -X utf8 -m pytest -q` | **64 passed in 0.86s**（含搜索去重重试、安装越界保护、WorkBuddy 真实日志回放） |
| 官方 Skill 自动安装 | `install_quark_skill.py --dir <测试目录> --json` | 从夸克官方 `skill_config` 接口拉取 **v1.0.25**（`pdds.quark.cn`），通过 `install.sh` 与 `--help` 双重校验（约 12 秒） |
| 官方 CLI 定位 | `find_quark_cli.py --json` | 准确返回 `quark-drive.cjs` 绝对路径与版本号 `1.0.25` |
| PanSou 搜索 ① | `--kw "深入理解计算机系统" --limit 10 --json` | 第 1 次冷启动返回空 → **自动等 5 秒重试** → 第 2 次返回 **12 条**去重夸克链接（最新 2026-09-24） |
| PanSou 搜索 ② | `--kw "线性代数" --limit 10 --json` | 第 1 次遇临时 DNS 抖动（`getaddrinfo failed`）→ **自动等 5 秒重试** → 第 2 次返回 **12 条**去重链接（最新 2026-11-03） |
| PanSou 搜索 ③ | `--kw "算法导论" --limit 5` | 1 次直接命中，返回《算法导论（原书第3版）》高清 PDF 链接 |
| 链接并发预检 | `check_links.py`（10 条候选，3 并发） | 约 11 秒跑完 10 条；未登录时官方 CLI 返回 `-103`，脚本按保守策略全部标「未验证」并保留前 5 条，不误删 |

**实测边界说明**：本次测试没有绑定个人夸克网盘账号，因此未实际执行需要登录态的 `saveas` 转存、`search` 回查与 `saveas-update` 追更；这三步的命令格式与报错兜底已结合源码及仓库 `tests/fixtures/workbuddy/` 的官方 CLI 真实输出日志核对确认。

> [!TIP] 实测踩到的两个小坑（Windows 用户尤其留意）
> 1. **PowerShell 默认 PATH 找不到 `bash`**：我们本机装了 Git for Windows，但在 PowerShell 里直接跑 `install_quark_skill.py` 时，虽然官方 zip 已成功下载解压，最后调用官方 `scripts/install.sh` 却报错「`没有找到 bash，请手动运行官方 scripts/install.sh`」。原因是 PowerShell 默认 PATH 没把 `C:\Program Files\Git\bin` 加进去。**解决方法**：在 Git Bash 里跑，或在 PowerShell 里临时加上 `$env:Path = "C:\Program Files\Git\bin;" + $env:Path`，约 12 秒一次通过。
> 2. **官方 CLI v1.0.25 未登录时预检会退化为「未验证」**：虽然文档提到 `share-detail` 支持客态模式，但我们在官方 CLI `v1.0.25` 未登录状态下实测，直接返回 `code: -103`（`未登录，请先执行 login 命令完成登录授权`）。好在 `check_links.py` 不会把它们当死链删掉，而是标成「未验证」交给你选。建议装好后**先走完一次官方 `login` 授权**，之后的预检剔除失效链接和文件预览才真正生效。

## 用之前要知道的几点

1. **只支持夸克网盘**：PanSou 搜到的百度网盘、阿里云盘等其他网盘链接会被自动过滤，不适合多网盘批量囤资源。
2. **搜得到多少取决于 PanSou 实例**：默认公共演示站 `https://so.252035.xyz` 由 PanSou 作者维护，偶尔会有冷启动或限流波动；如果常用且追求稳定，可以按 [fish2018/pansou](https://github.com/fish2018/pansou) 用 Docker 自建实例，再配环境变量 `PANSOU_URL`（支持逗号写多个实例自动故障切换）和 `PANSOU_TOKEN`。
3. **一次只转存一条分享**：这是刻意设计，防止一次往网盘里误塞一堆无用文件夹；但单条分享里支持精准挑某几个文件转存。
4. **合规与版权边界**：本项目不存储也不托管任何资源，只串起公开搜索接口和夸克官方转存能力，请只转存你有权保存的公开课件、开源书籍、个人分享等资料。

## 常见问题

### 收费吗？

Skill 本身开源免费（MIT 协议），PanSou 默认公共实例和夸克官方 Skill 均无需额外付费。对话和调度消耗的是你自己在智能体里配置的模型额度；超出夸克免费用户单次转存文件数或容量上限时，按夸克网盘自身会员规则处理。

### 用鹊桥的 Key 能跑吗？

能。这个 Skill 不自己调用任何 AI 接口，搜索、预检、挑选和转存全部在你的 Claude Code、Codex、Cursor 等客户端里执行。还没配好客户端的，可以先看 [CC Switch 一键配置 Claude Code 和 Codex](https://queqiaoaiai.com/docs/faq/cc-switch-claude-code-codex-setup.html)；想了解 Skill 的通用机制，可以看 [Codex Skills 怎么用](https://queqiaoaiai.com/docs/tech/codex-skills-guide.html)。

### 明明有资源，为什么偶尔搜不到？

常见原因有两个：一是 PanSou 异步聚合冷启动（脚本已内置 5 / 10 / 15 秒退避重试，最多等一两分钟）；二是**关键词太长**——别带版本号、年份、出版社或「高清 PDF」这类修饰词，只留核心书名或课程名本身，命中率高得多。

### 提示未授权或 token 过期怎么办？

这是夸克官方 Skill 的登录状态问题。直接在对话里让智能体重新跑一次官方 `login` 授权即可（浏览器打不开时按提示把页面上的授权码贴进对话）。本 Skill 不会绕过授权强行重试。

---

相关阅读：[公司深度背景调查 Skill 怎么用？让 AI 把一家公司查清楚](https://queqiaoaiai.com/docs/tech/company-background-investigation-skill-guide.html) · [Answer me with HTML 怎么用？让 AI 用一页网页回答复杂问题](https://queqiaoaiai.com/docs/tech/answer-me-with-html-skill-guide.html)

---

> **原文首发于鹊桥AI技术文档站**：[quark-skill 怎么用？一句话找网盘资料并存进夸克：安装、调用与实测](https://queqiaoaiai.com/docs/tech/quark-search-save-skill-guide.html)
> 更多大模型 API 接入教程与开源 Skill 实战指南：[鹊桥AI（鹊桥API）官网](https://queqiaoaiai.com/) · [技术文档索引](https://queqiaoaiai.com/docs/tech/)
