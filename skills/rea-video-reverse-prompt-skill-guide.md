# 爆款视频逆向拆解与反推提示词：rea-video Skill 实测与零广告上手

![rea-video 视频逆向拆解与提示词反推封面](https://queqiaoaiai.com/docs/img/tech/cover-rea-video-skill.jpg)

刷到一条爆款 AI 短视频或带货片，想知道它**到底是不是 AI 做的、分了几个镜头、每个镜头怎么写提示词才能复刻**？以前我们只能一帧帧截图再拿图片去反推，费时还容易漏掉运镜、剪辑节奏和声音设计。

今天实测分享开源项目 **rea-video**（Apache-2.0 协议）——一套专为 **Codex / Claude Code** 等能跑本地命令的 AI 客户端设计的视频逆向拆解 Skill。

> [!TIP]
> **先说定位**：它不只是“逆向提示词工具”，而是一套完整的**视频制作法医 + 复刻规划流水线**。一次拆解同时输出给人看的网页报告 `report.html` 和给 AI 分层读取的省 Token 拆片包 `VIDEO.md`。

## 它能帮你拆出什么

把一条本地 MP4 丢给它，它会按镜头把视频剥成四层：

| 拆解维度 | 具体产出 | 实用价值 |
|---|---|---|
| **底层画面溯源** | 逐镜判断 11 类来源（实拍 / AI 视频 / 数字人 / 3D / 2D 动画 / 代码渲染 / 录屏等） | 一眼看清哪些镜头该用 AI 生成、哪些必须自己实拍或用代码做动效 |
| **剪辑包装提取** | 自动 OCR 提取字幕时间轴、花字文案、字色描边、贴纸与入场方式 | 直接复用爆款排版与文案节奏，不把后期花字误写进生视频提示词 |
| **声音分轨分析** | 本地 ONNX 模型剥离 `原声 / 人声 / 配乐 / 音效` 独立 WAV 轨，测算 BPM 与卡点 | 拿干声配音参考、直接对照音效卡在哪个画面动作上 |
| **反推提示词与复刻方案** | 逐镜输出首帧图提示词 + 多镜头分时视频提示词，内置 **30+ 视频/图像模型语法库** | 自动把 8 镜合并为 3 次调用（适配 Kling 3.0、Veo 3.1、MiniMax H3、Wan 3.0、Vidu Q3 等） |

![rea-video 三步视频逆向拆解工作流](https://queqiaoaiai.com/docs/img/tech/rea-video-workflow.jpg)

## Windows 实测数据与真实效果

我们在普通 **Windows + Python 3.12 + FFmpeg** 环境下完整跑通了两条真实竖屏短片，以下是实打实的测试结果：

### 测试片一：21 秒 9:16 便携榨汁杯 AI 带货短片（8 镜头）

1. **安装与首次拆解**：隔离环境安装 `rea-video[ocr]` 耗时 **18 秒**；首次执行 `decompose` 耗时 **144.9 秒**（其中包含首次自动下载约 216 MB 的本地音轨分离与人脸检测 ONNX 模型）。
2. **纯本地确定性输出**：自动切出 8 个镜头，识别顶部花字「这个榨汁杯真的绝了」，剥离出 4 条音频轨，并自动规划为 **3 个多镜头生成单元**（`G1 #1-#4 6.2s`、`G2 #5-#6 8.3s`、`G3 #7-#8 6.5s`）。
3. **关键发现（看图复核前 vs 后）**：
   - 仅跑本地 `decompose`（不开 VLM）时，AI 判定置信度只有 **`0.66`**，且提示词草稿中的镜头画面描述为空占位；
   - 执行 `rea-video review` 让能看图的 Agent 复核全部 8 个分镜并运行 `apply-review` + `plan` 后，AI 置信度跃升至 **`0.847`**（抓出了第 6 镜杯身文字轻微畸变的铁证），自动串联出完整叙事线（`#1 抓注意 → #2-5 补信息 → #6 给证据 → #7 转折 → #8 给结论`），并填满可直接复制使用的分时多镜头提示词。

实测生成的 `G1` 单元（镜头 #1–#4，6.2 秒）反推提示词片段如下：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] Close-up vertical 9:16 product shot of a dark navy portable blender cup on a marble kitchen counter, a hand enters from the lower right holding fresh sliced red strawberries, soft natural window lighting, subtle handheld camera feel. (composition: <Picture 1>)
[Shot 2] At 00:01.833, the camera cuts to: Slightly high-angle vertical shot as a hand drops diced red strawberries into the open dark navy blender cup on a marble counter, a clear fruit container sits on the right, crisp natural lighting. (composition: <Picture 2>)
[Shot 3] At 00:02.800, the camera cuts to: Matching angle with subtle push-in as a hand drops diced green kiwi pieces on top of the red strawberries inside the portable blender cup. (composition: <Picture 3>)
[Shot 4] At 00:03.733, the camera cuts to: Close-up vertical shot of a white plastic milk jug pouring smooth white milk from the right into the dark navy blender cup over strawberries and kiwi. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

### 测试片二：19 秒混合制作短片（10 镜头，热缓存）

跳过模型下载后二次运行，耗时 **137.8 秒**。工具自动区分出「代码/模板渲染 59% + AI 生成 41%」，精准提取了 **20 句字幕样式**（白字黑描边、字高 3.0% 及逐句入场动效）与 **13 处花字标注**，并测出音频节拍 `121.6 BPM / F major`。

## 两种使用路线怎么选

![零额外配置 Agent 复核模式与接入鹊桥 AI 全自动 VLM 模式对比](https://queqiaoaiai.com/docs/img/tech/rea-video-two-modes.jpg)

### 方式一：免配外部 VLM（小白首选，零额外配置）

如果你已经在用连好 **鹊桥 AI** 的 **Codex** 或 **Claude Code**（本身就能看图），**完全不用单独配置 VLM 密钥**。

让 Agent 本地跑完 `decompose`，接着由 Agent 自己调用 `review` 看分镜图复核并执行 `apply-review` 写入反推提示词。官方评测集实测也证实：**由多模态 Agent 亲自看图复核并入，准确率往往高于单开外部视觉模型**。

### 方式二：接入鹊桥 AI 自动 VLM（适合批量拆片）

如果你想一条命令行全自动跑完、不需要人工/Agent 中间复核，直接配置 OpenAI 兼容环境变量对接 **鹊桥 AI** 即可。新建一个 `.env` 文件填入：

```bash
REA_VLM_BASE_URL=https://cdn.5202828.xyz/v1
REA_VLM_API_KEY=你的鹊桥AI令牌
# GPT 分组推荐用最省钱的 gpt-6.2-sol（最低可用 gpt-5.6-sol，支持逗号写备用模型）
REA_VLM_MODEL=gpt-6.2-sol,gpt-5.6-sol
REA_VLM_MEDIA=frames
REA_VLM_REASONING_EFFORT=low
```

> [!TIP]
> **模型选择参考**：使用 GPT 分组（`default` / `GPT-codex(自营版)`）令牌时，推荐填性价比最高的 **`gpt-6.2-sol`**（最低档可用 **`gpt-5.6-sol`**，追求更高视觉精度可换 `gpt-6.2-astra`）；如果你用的是 `gemini(反重力)` 分组令牌，也可填 `gemini-4-neon` 或 `gemini-3.8-flash`。具体分组与模型以鹊桥控制台「模型广场」为准。

运行时加上 `--env-file` 和 `--vlm`：

```bash
rea-video --env-file .env decompose 你的视频.mp4 -o out/demo --vlm --lang zh
```

## 三步快速安装与使用

> [!NOTE]
> **关于加速纯净包**：原版 GitHub 仓库因包含 77 MB 示例视频与完整历史达到 **151 MB**，且 Skill 提示词中带有第三方剪辑软件赞助引导。我们基于其 Apache-2.0 协议重新打包了一份 **0.75 MB 的轻量纯净镜像**，剔除了冗余大文件与所有第三方广告引导，国内下载 1 秒完成。

### 安装前提（一次性）

电脑需具备 **Python ≥ 3.10** 和 **FFmpeg**（纯网页聊天窗口无法运行本地视频拆解）：

- **Windows**：在 PowerShell 执行 `winget install Gyan.FFmpeg`（装完重开终端）
- **macOS**：在终端执行 `brew install ffmpeg`

### 让 AI 客户端自动装好 Skill

打开已配置好的 **Codex** 或 **Claude Code**，直接发送下面这段指令：

```text
请帮我下载并安装 rea-video Skill：
1. 下载纯净轻量包：https://5202828.xyz/docs/files/rea-video-skill.zip
   （备用节点：https://cdn.5202828.xyz/docs/files/rea-video-skill.zip）
2. 解压到本地目录后，用 Python 3.10+ 执行 pip install ".[ocr]" 安装命令行工具（如果 Python ≤ 3.12 顺带装了 opencv-python，请卸载它并保留 opencv-python-headless）。
3. 把解压目录里的 skills/rea-video 安装到当前客户端的 skills 目录。
4. 运行 rea-video --help 确认安装成功。
```

### 一句话开始逆向拆解

装好后重启客户端，把本地 MP4 路径直接发给它：

```text
用 rea-video 拆解这条视频：D:\videos\demo.mp4
拆完后请你亲自看分镜图完成 review 和 apply-review 复核，并按 kling-3.0（或你常用的模型）输出可直接复刻的逐镜反推提示词与 report.html 路径。
```

## 实测避坑提醒

1. **必须走看图复核或开 VLM**：只跑本地 `decompose` 不开 VLM、不做 `review`，生成的分镜提示词会留空，只起到切镜和音轨分离的作用。
2. **耗时预期**：Windows 普通 CPU 下，一条 20 秒视频约需 **2 分钟**（主要耗在本地 ONNX 人声/配乐/音效分离与逐帧 OCR）；首次运行还会自动下载约 216 MB 模型缓存，后续复用无需再下。
3. **Windows 图片中文小瑕疵**：实测中 `storyboard.jpg` 和 `audio.png` 图里的中文标签在 Windows 默认字体下会显示为方框 `□□`，不影响 `report.html`、`report.md` 和 `VIDEO.md` 的正常中文显示。
4. **顶部花字擦除边界**：`plan` 自动生成的参考帧主要清理底部常规字幕，顶部白底气泡类花字（如「这个榨汁杯真的绝了」）可能保留在参考帧上，做图生视频前建议先微调或用首帧提示词重绘一张干净首帧。

相关阅读：[图片反推提示词 Skill：image-prompt-reverse 实测与零门槛教程](https://queqiaoaiai.com/docs/tech/image-prompt-reverse-skill-guide.html) · [生图 Skill 配置与常见问题 FAQ](https://queqiaoaiai.com/docs/faq.html) · [ChatGPT 客户端（Codex）配置教程](https://queqiaoaiai.com/docs/chatgpt-codex.html) · [Claude Code 客户端配置教程](https://queqiaoaiai.com/docs/claude-code.html)

---

> **原文首发于鹊桥AI技术文档站**：[爆款视频逆向拆解与反推提示词：rea-video Skill 实测与零广告上手](https://queqiaoaiai.com/docs/tech/rea-video-reverse-prompt-skill-guide.html)
> 更多大模型 API 接入教程与开源 Skill 实战指南：[鹊桥AI（鹊桥API）官网](https://queqiaoaiai.com/) · [技术文档索引](https://queqiaoaiai.com/docs/tech/)
