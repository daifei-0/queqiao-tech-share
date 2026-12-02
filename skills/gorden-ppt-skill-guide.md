# GordenPPTSkill 怎么用？一句话生成高颜值原生中文 PPT：21 套模板、安装与实测

很多人试过让 AI 直接写代码生成 PPT，结果往往很劝退：要么全篇都是白底黑字的简陋大纲，像二十年前的课件；要么 AI 自己算坐标画矩形、画箭头，最后文字叠在一起、标题跑出边框、字体乱成一锅粥，**修排版花的时间比自己从头做还长**。

国内汇报、年终总结、大厂架构复盘、开题答辩这些场景，真正难的从来不是写几句提纲，而是**高信息密度下的版式秩序**——对齐、配色、层级、图示一个都不能歪。

**GordenPPTSkill** 换了一条非常务实的工程路线：它不让大模型从零瞎算坐标画图，而是直接内置了 **21 套打磨好的中文原生 `.pptx` 模板**（同时支持你传入自己的 `.pptx` 模板），把每页每个文本框拆成带字数容量和坐标的 `detail.json`。AI 只需要选页、填 `edits.json`，再由 `build_pptx.py` **只替换文本 run、彻底锁死原形状的位置、配色和字号**，直接吐出一份能在 PowerPoint / WPS 里继续二次编辑的原生 `.pptx`。

> [!NOTE] 关于本文
> 这是一篇**好物分享**：项目由开源作者 Gorden Sun 创作并在 [LINUX DO 社区](https://linux.do/t/topic/2278294) 分享，**并非鹊桥的作品**。我们在 Windows 上克隆了最新仓库（`v1.0.20`）并实际跑通了模板构建脚本才推荐。版权、更新与问题反馈以 [GitHub 主页](https://github.com/GordenSun/GordenPPTSkill) 为准。

> [!WARNING] 使用前必读：非商业使用边界
> 作者在仓库与 `SKILL.md` 中明确声明：**本仓库内置的 21 套 PPT 模板素材来自第三方设计师，仅供个人学习与研究，严禁用于任何商业用途或二次分发**（含商业演示、客户提案、收费培训等）。如果你要用于公司正式商用，请使用它的**模式 B（传入你们自己有版权的 `.pptx` 模板）**或**模式 C（纯代码极简原创版式）**。

## 它解决哪些痛点

| 痛点 | 传统 AI 生成 PPT 的常见问题 | GordenPPTSkill 的做法 |
| --- | --- | --- |
| 排版简陋或元素重叠炸裂 | 让模型手写坐标和配色，稍微多写两行字就叠在一起 | **只改文字不改排版**：严格保留模板形状的位置、大小、配色、字号和行距 |
| 英文模板水土不服，中文塞不下 | 海外工具偏极简留白，放不下国内高信息密度汇报内容 | 内置 **21 套中文高频场景模板**（大厂架构、麦肯锡风、竞聘述职、开题答辩、党政、教学） |
| 网页导出图片，交稿前没法微调 | 很多在线 AI PPT 导出是扁平图或会员锁死格式 | 产出 **100% 原生可编辑 `.pptx`**，PowerPoint / WPS 打开即可逐字微调 |
| AI 偷懒截断文字、到处加省略号 | 字数略超就硬切出 `...` 半句话 | 规则明确**严禁截断加省略号**，内置按文本框尺寸的出框检测，靠精炼重写控字数 |
| 只有顶级贵模型才能跑得动 | 复杂前端/绘图脚本挑模型，弱一点的模型经常报错 | 拆成结构化 JSON 填槽，作者实测 **DeepSeek、GPT、Claude、小米 MiMo** 均能稳定完成 |
| 装完 Skill 后再也不更新 | 仓库加了新模板、修了规则，本地一直用旧版 | 内置 `apply_update.py` / `check_update.py` **增量更新机制**，只拉变动文件 |

![深夜手动对齐崩溃 vs 用 GordenPPTSkill 一句话生成高密度原生商务 PPT](https://queqiaoaiai.com/docs/img/tech/gorden-ppt-pain-vs-easy.jpg)

## 21 套内置模板与三种工作模式

虽然项目简介里还保留着早期「17 套」的说法，但我们在最新 `v1.0.20` 仓库里实测核对，内置模板已经扩充到了 **21 套**，覆盖了绝大多数中文演示场景：

| 场景分类 | 代表模板（slug） | 页数与风格特点 |
| --- | --- | --- |
| 季度 / 年度工作总结 | `minimal-business-summary`、`geometric-summary`、`quarterly-illust` | 16–21 页，涵盖深蓝极简商务、多彩几何与互联网插画风 |
| 互联网大厂 / 咨询战略 | `premium-corp`、`mckinsey-style`、`architecture-deck` | 35–37 页，酱红/深蓝配色，含真实大厂架构图、金字塔与漏斗模型 |
| 运营 / 数据可视化 / 竞聘 | `operations-deck`、`data-viz-deck`、`competition-speech`、`report-savior` | 41–59 页素材库型，其中 `data-viz-deck` 含 **20+ 原生可改数据的图表页** |
| 思维模型与复盘合辑 | `report-massive-models`、`report-massive-charts`、`report-massive-reports` | 37–38 页，覆盖 SWOT / PDCA / KISS / 鱼骨图与转化漏斗 |
| 学术开题 / 课题答辩 | `thesis-formula`、`top-thesis`、`thesis-novice` | 32–39 页，内置四段开题公式与 32 套跨专业研究方法范例 |
| 教学课件 / 党政主题 | `cute-orange-class`、`red-teaching-framework`、`red-patriot-general` 等 | 16–30 页，含卡通教学、教学比赛框架与红色党课风格 |

除了挑内置模板（**模式 A**），Skill 还支持另外两条很实用的路子：

- **模式 B（自带公司模板）**：把你手里现有的 `.pptx` 发给 Agent，它用 `python-pptx` 现场探查每页结构并自动跳过广告页，**不修改原文件**，按你的公司模板生成全新一份 PPT（商用场景首选）。
- **模式 C（纯代码极简原创）**：明确告诉它「不用模板，做极简干净版式」，它会走白底 + 单主色 + 严格留白规范，用代码直接生成轻量演示文稿。

![GordenPPTSkill 核心工作流：1 浏览 21 套模板并由你三选一 → 2 锁死原排版并用 edits.json 填槽 → 3 一键生成原生可编辑 .pptx](https://queqiaoaiai.com/docs/img/tech/gorden-ppt-workflow.jpg)

整个构建过程只有四步：**查更新 → 看 `preview.png` 挑模板 → 读 `detail.json` 写 `edits.json` → 跑 `build_pptx.py` 生成成品**。如果没指定模板，Skill 还会强制要求 Agent 拿出 **3 个候选模板的 2×2 预览图**给你看图拍板，不满意可以「换一批」，避免盲做返工。

## 怎么安装（Hermes / ChatGPT / DeepSeek 全适配）

本 Skill 需要 **Python 3 + `python-pptx`（1.0+）** 来把 `edits.json` 编译成真正的 `.pptx` 文件；如果想让 Agent 生成完后自动渲染成 PNG 预览图自检，才需要额外装 LibreOffice 和 Poppler（不装也能正常产出 `.pptx`）。

### 方式一：给 Hermes / ChatGPT（Codex）/ DeepSeek Harness 发一段话自动装（推荐）

只要你的客户端能执行本地命令（如 **Hermes Agent**、**ChatGPT 桌面端 Codex**、**DeepSeek Harness**、**Claude Code**），直接把下面这段话粘给它即可：

```text
帮我安装开源 PPT Skill「GordenPPTSkill」：
1. 检查本机 Python 3 与 python-pptx（1.0+），如果没有 python-pptx 请帮我安装（pip install python-pptx 或用 uv）。
2. 把 https://github.com/GordenSun/GordenPPTSkill 克隆（git clone --depth 1）到当前客户端的全局 skills 目录（保留完整的 SKILL.md、scripts/、references/ 和 templates/）：
   - Hermes Agent：~/.hermes/skills/gorden-ppt-skill/
   - ChatGPT / Codex：~/.codex/skills/gorden-ppt-skill/ 或 ~/.agents/skills/gorden-ppt-skill/
   - Claude Code：~/.claude/skills/gorden-ppt-skill/
3. 验证 python -c "import pptx; print(pptx.__version__)" 正常，并确认 templates/INDEX.md 可读取。
4. 装完告诉我怎么用一句话开始做第一份 PPT。
```

### 方式二：ChatGPT 网页版 / DeepSeek 纯对话客户端怎么用

如果你没有本地 Agent，只用 **ChatGPT 客户端（带 Python 代码解释器）** 或 **DeepSeek 纯对话**：

1. **ChatGPT 带 Python 沙箱**：去仓库下载某一套你喜欢的模板目录（只需 `template.pptx`、`detail.json`）以及 `scripts/build_pptx.py`，把这 3 个文件连同你的汇报材料一起上传进对话，让 ChatGPT 按 `detail.json` 写好 `edits.json` 并在沙箱里运行 `build_pptx.py`，直接下载生成的 `.pptx`。
2. **DeepSeek 纯网页/客户端**：先上传或粘贴目标模板的 `detail.json` 和你的材料，让 DeepSeek 帮你生成规范的 `edits.json`；再在本机终端执行下面这一条命令，1 秒就能出成品：

```bash
python scripts/build_pptx.py \
  templates/minimal-business-summary/template.pptx \
  edits.json \
  out/final.pptx \
  --detail templates/minimal-business-summary/detail.json
```

> [!TIP] 别忘了字体映射
> 21 套模板大多使用 Windows 自带的 **微软雅黑**。Windows 用户打开基本零偏差；macOS 或 Linux 用户如果渲染预览时发现换行跑偏，按仓库 README 配置 `Noto Sans SC` 或 `文泉驿微米黑` 的 fontconfig 别名即可解决。

## 怎么调用

在 Hermes、Codex、DeepSeek Harness 或 Claude Code 里装好后，直接用自然语言提需求就行：

**从零按本地文档做汇报（最常用）**：

```text
用 gorden-ppt-skill 读取当前目录下的 Q4-总结.md，帮我做一份 10 页左右的季度复盘 PPT。
风格偏深蓝商务简约，先给我看 3 个候选模板预览图，我挑完你再生成。
```

**用自己公司的合规模板套新内容（商用推荐）**：

```text
用 gorden-ppt-skill 的模式 B，以我给你的 company-template.pptx 为母版，
把这份项目提案大纲做成 12 页 PPT，不要改动原模板的配色和母版结构，输出到 out/proposal.pptx。
```

**只改现有 PPT 里的部分文字**：

```text
用 gorden-ppt-skill 帮我把 report-v1.pptx 第 3 页和第 7 页的数据更新成下面这组数字，
只改文字，不要破坏原排版，另存为 report-v2.pptx。
```

## 我们实测了什么

我们在 **Windows（Python 3.12.3、`uv`、`python-pptx 1.0.2`）** 上克隆了最新主分支（`v1.0.20`，commit `7d4a61c`），实际核对了模板数量、更新脚本和端到端 `.pptx` 构建流程：

![Windows 实测场景：1.01 秒完成 5 页 26 处文本槽位无损替换，生成 3.80 MB 原生可编辑 .pptx](https://queqiaoaiai.com/docs/img/tech/gorden-ppt-test-scene.jpg)

| 实测项目 | 实测对象 / 命令 | 实际结果 |
| --- | --- | --- |
| 仓库与模板核对 | `VERSION` 与 `templates/` 目录 | 版本 **`1.0.20`**，实有 **21 套**完整模板目录（每套均含 `template.pptx` / `intro.md` / `detail.json` / `preview.png`） |
| 核心构建脚本实测 | `build_pptx.py`（`minimal-business-summary`，选 5 页、填 26 处可编辑槽位） | 退出码 `0`，耗时 **`1.01 秒`**，生成 `demo-q4-review.pptx`（**3.80 MB**，5 页） |
| 生成文件回读校验 | 用 `python-pptx` 重新打开 `demo-q4-review.pptx` 读取全部文本框 | 5 页标题、4 章节目录、分章扉页、正文与结尾页全部准确替换，无报错、无占位残余 |
| 自动更新检查脚本 | `python scripts/check_update.py`（在浅克隆仓库下） | 输出 `WARN Could not fetch remote updates... using local copy`，自动回退本地版本，不阻塞构建 |

**实测边界说明**：本次测试机未安装 LibreOffice，因此没有跑可选的 `render_slides.py`（PPT 转 PNG 视觉自检）；核心的 `edits.json → build_pptx.py → 原生 .pptx` 全流程已在本机完整跑通并回读校验。

> [!TIP] 实测踩到的两个小细节（Windows 用户留意）
> 1. **浅克隆仓库下 `check_update.py` 可能报 git 警告**：用 `git clone --depth 1` 拉下来的仓库在 Windows 上跑更新检查时，偶发 `git checkout HEAD -- updates.json` 返回 255，脚本会提示回退使用本地副本，**不影响正常做 PPT**；如果希望启用增量拉更新，建议去掉 `--depth 1` 完整克隆，或手动 `git pull` 更新。
> 2. **建构时不要加 `--strict`**：作者在工作流文档里特别提醒，`build_pptx.py` 默认已经会打印出框提示；不要强行加 `--strict`，否则轻微超框就会直接拒存，反而逼着模型把好端端的句子截断成 `...`。

## 用之前要知道的几点

1. **商用务必切模式 B 或模式 C**：再强调一次，内置 21 套模板只供个人学习研究；给客户做方案或公司对外汇报，请传自己的合规模板（模式 B）或走极简原创（模式 C）。
2. **仓库体积偏大，首次克隆耐心等一下**：因为自带 21 套高质量 `.pptx` 模板和预览图，首次 `git clone` 会比普通纯文本 Skill 慢一些，建议加上 `--depth 1` 减少拉取历史提交的流量。
3. **复杂图表注意区分「真图表」和「装饰图形」**：比如 `data-viz-deck` 包含 20+ 原生可改数据的图表页，但部分简约模板（如 `minimal-business-summary` 第 15 页的环形百分比）只是静态装饰形状，改文字不会改变图形比例——好在 `detail.json` 里已经提前标出了 `shape_caution_pages`，Agent 按规则读取就不会踩坑。
4. **装上 LibreOffice 体验会更稳**：虽然不装也能 1 秒出 `.pptx`，但装了 LibreOffice + Poppler 后，Agent 可以在交稿前自己把每页渲染成图片检查换行和溢出，成品率更高。

## 常见问题

### 收费吗？用 DeepSeek 也能做出好效果吗？

Skill 本身开源免费，没有额外的 SaaS 会员费。因为核心排版已经交给模板和 Python 脚本兜底，模型只需要理解大纲、挑页和按字数约束写 `edits.json`，**DeepSeek、GPT、Claude 都能稳定驾驭**。如果你还没在客户端里配好鹊桥的 Key，可以先看 [ChatGPT / Codex 客户端配置教程](https://queqiaoaiai.com/docs/chatgpt-codex.html) 或 [DeepSeek Harness 教程](https://queqiaoaiai.com/docs/deepseek-harness.html)。

### 为什么我的模板数和网上旧帖里说的 17 套不一样？

作者一直在通过内置更新机制持续迭代模板库，截至我们实测的 `v1.0.20`，仓库 `templates/` 里已经扩充到了 **21 套**，且把早期的超大合辑拆分成了更好挑选的 `report-massive-models` / `charts` / `reports` 三套。以后只需要跑 `apply_update.py` 或 `git pull` 就能拿到新模板。

### 生成的 PPT 能在 WPS 和 Office 里正常改字吗？

可以。`build_pptx.py` 产出的是标准 `.pptx` 文件，底层只替换了文本段落的 run 内容，没有把页面压成死图，用 Microsoft PowerPoint、WPS Office 或 Keynote 打开都可以直接二次编辑。

---

相关阅读：[中英文「去 AI 味」Skill 怎么用？qu-ai-wei + Humanizer 组合](https://queqiaoaiai.com/docs/tech/qu-ai-wei-humanizer-skill-guide.html) · [ManuWeave 怎么用？让 AI 帮你排论文和公文格式](https://queqiaoaiai.com/docs/tech/manuweave-skill-guide.html)

---

> **原文首发于鹊桥AI技术文档站**：[GordenPPTSkill 怎么用？一句话生成高颜值原生中文 PPT：21 套模板、安装与实测](https://queqiaoaiai.com/docs/tech/gorden-ppt-skill-guide.html)
> 更多大模型 API 接入教程与开源 Skill 实战指南：[鹊桥AI（鹊桥API）官网](https://queqiaoaiai.com/) · [技术文档索引](https://queqiaoaiai.com/docs/tech/)
