# Hotel Video Production Skill (`video-production`)

面向 **Google Antigravity**、**OpenAI Codex** 与 **WorkBuddy 桌面端** 的酒店短视频全流程交互式编排 Skill。结合本地 **ChatCut Desktop MCP**、**HyperFrames** 与 **FFmpeg**，实现从项目建档、酒店资料检索、看片选镜、防抖调色、动效渲染到空白工程多轨排轨的本地化闭环。

## 核心能力与硬性规范

- **四大风格每条直问（绝不写死）**：每条视频在 `/grill-me` 阶段逐项确认「视频风格与节奏」「动效与字幕风格」「每次全新的专属片尾动效 `HF-END`」「音乐风格与氛围」，内置顶奢、轻奢杂志、高转化探店、东方禅意与自定义方向。
- **严禁横竖屏拉伸 + 丝滑高级跨方向分屏拼贴动效**：
  - 审片强制识别含手机旋转元数据在内的真实横竖屏方向，`ffmpeg` 预处理严禁强行改比例拉伸（保持原始 `DAR` 与 `SAR=1:1`），在 ChatCut 中锁死等比缩放（`scaleX == scaleY`）。
  - 横屏画布需用竖屏素材时，支持设计**横向三竖格（或双格）画廊拼贴**；竖屏画布需用横屏素材时，支持设计**竖向三横格（或双格）电影感拼贴**；并配以**交错丝滑减速入场、微幅慢推漂移（Ken Burns）与独立透明 V3 轨细线边框动效**，且每个分屏素材仍留在独立轨道方便随时替换微调。
- **全片非破坏性处理（无论多长一律不裁）**：严禁使用 `ffmpeg` 对素材做物理截断（禁用 `-ss`/`-t`/`-to`），全片 100% 完整导出，仅在 ChatCut V1 时间轴做软裁切，随时可左右拉出完整头尾余量。
- **动效与底片绝对分离**：所有覆盖层动效（含分屏细线边框）必须以透明背景渲染为独立 Alpha 通道文件（如 ProRes 4444 `.mov`）并单独排在 **V3 轨**，严禁嵌底片或烧录进 V1；替换或修改任意视频镜头，动效 100% 完好留存。
- **100% 逐字零错别字锁死**：所有 ChatCut 字幕与 HyperFrames 动效文案强制逐字对齐用户文案（`01_script/`），交付前执行字符级比对，杜绝 ASR 自动识别同音错字。
- **慢运镜长镜头友好 + 抖动三级评估**：支持 1 句话用 1 个镜头或同场景连续 2 句话共用 1 个慢运镜长镜头，避免碎切；局部抖动软裁平稳段、轻抖全片防抖复检、不可救再淘汰并触发缺片主动追问。
- **灰片（Log/HLG）还原与全片统一调色**：自动识别灰片，先还原 Rec.709 再统一全片（及同组三分屏内）的曝光与白平衡，并生成对比图视觉自检。
- **BGM 零 API 费衔接**：默认输出定制英文 **Lyria 3 Pro** 提示词，由用户在 Gemini 网页版生成后拖入对话自动复制进 `04_audio_bgm/`（不依赖 `gemini-api` CLI），额度耗尽自动切换 ChatCut 内置同风格曲库。
- **防脱机复制 & 全新工程 & 单店记忆隔离**：只复制用到的素材到工作区并锁定工作区路径；每次新建全新空白 ChatCut 工程，绝不复用旧草稿；酒店专属偏好严格隔离在单店 `.agents/rules/video-revision-memory.md`。

## 仓库目录结构

```text
.
├── README.md                                  # 项目说明、安装与多端更新指南
├── CHANGELOG.md                               # 版本更新日志
├── .gitignore                                 # 防止误传酒店资料、大体积素材与单店记忆
└── video-production/                          # 核心 Skill 目录（直接导入或复制使用）
    ├── SKILL.md                               # 主流程编排与全局铁律
    └── references/
        ├── luxury-aesthetic-guide.md          # 多风格手册 + 跨方向丝滑分屏动效设计规范
        ├── interview-checklist.md             # /grill-me 逐题访谈清单与兜底类型
        ├── footage-and-color-guide.md         # 审片、防拉伸、分屏、全片不裁、长镜头、防抖与灰片调色
        ├── storyboard-template.md             # /plan 分镜与多轨软裁模板
        └── workspace-memory-template.md       # 单店工作区记忆初始化模板
```

## 本机环境依赖

使用本 Skill 需在本地电脑准备好以下 4 项工具：

1. **FFmpeg & FFprobe**（支持 `libvidstab`）：用于抽帧审片、全片防抖、慢放与灰片还原。
2. **Node.js (LTS)**：用于运行 HyperFrames 动效引擎。
3. **HyperFrames**：执行 `npx hyperframes skills update` 安装核心技能。
4. **ChatCut Desktop**：登录桌面端，并在侧边栏「这台电脑上的 Agent」中连接对应客户端（Antigravity / Codex / WorkBuddy）。

## 各客户端安装与目录位置

将仓库中的 `video-production/` 文件夹放置或导入到对应客户端的技能目录后，重启客户端（或新开对话）即可生效：

| 客户端 | 全局 Skill 目标路径 / 导入方式 | 启动方式 |
| :--- | :--- | :--- |
| **Google Antigravity** | `~/.gemini/config/skills/video-production/` | `/grill-me /video-production 开始制作一条新视频` |
| **OpenAI Codex** | `~/.agents/skills/video-production/`（旧版兼顾 `~/.codex/skills/`） | 桌面端 `@Video Production` / CLI `$video-production` |
| **WorkBuddy 桌面端** | 左侧「技能 → 导入本地技能包」导入 `video-production` 文件夹或 ZIP | 挂载 `video-production` 后发「开始制作一条新视频」 |

## 其他电脑如何让 Agent 从 GitHub 直接更新

> **注意**：若仓库为 **Public（公开）**，可直接用下面指令让 Agent 拉取更新；若仓库为 **Private（私有）**，请先在浏览器打开 `https://github.com/zhangdongxu529/my-video-skills` 点击绿色 **Code → Download ZIP** 下载到本地，再交给 Agent 或导入 WorkBuddy。

把下面这句直接发给其他电脑上的 Agent 即可：

```text
请从我的 GitHub 仓库 https://github.com/zhangdongxu529/my-video-skills （或源码包 https://github.com/zhangdongxu529/my-video-skills/archive/refs/heads/main.zip ）下载最新版的 video-production 文件夹（包含 SKILL.md 和 references/ 全部 6 个文件），覆盖更新到本机当前客户端使用的 video-production 技能目录中；更新完成后列出各文件字节大小给我核对。
```

## 隐私与安全提醒

- 本仓库**仅存放通用 Skill 规则文件**。
- **切勿上传**任何酒店内部文档、价格表、实拍音视频素材或单店记忆文件（`.agents/rules/video-revision-memory.md`）。
