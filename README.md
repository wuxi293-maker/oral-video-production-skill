# 口播视频制作 Skill

`oral-video-production`：从飞书脚本/配音到竖屏成片的可复用 Skill。包含 Remotion 工程骨架、四套已登记模板、字幕/转场实现、交付前自检脚本与抖音安全区参考。

> 版本：2026-11-30 规则版  
> 模板：TP01 明黄信息版 / TP02 酒红卡片版 / TP03 黑网格灰卡版 / TP04 白框压边版  
> 仓库：https://github.com/wuxi293-maker/oral-video-production-skill

## 这套 Skill 解决什么

- 口播不固定单镜 3 秒，按脚本语义和语音节奏切。
- 硬切为主，转场只放在章节/时空跳点，不逐切点堆；可用多种样式。
- 素材内重点提示按词级时间轴出现，入场用遮罩/弹入/上滑/模糊；TP03 另有居中冲击字幕。
- 底部整句字幕底板常驻、文字瞬时换字，避免句界闪空；一句可跨镜头。
- BGM 用抖音热门曲、不用 AI 生成，默认增益约 0.20（TP03 为 0.28）。
- 制作完成后必须自检：素材—音频对应、素材异常、字幕闪动、抖音字幕和操作安全区；QC 脚本为 PASS/REVIEW/FAIL 三态。

## 模板

| 编号 | 名称 | 适用 | 说明卡 | 预览 |
|---|---|---|---|---|
| TP01 | 明黄信息版 | 资讯口播、数据解读、产业分析 | `references/tp01-amber-info.md` | https://aka.doubaocdn.com/s/g4wx45oPmB |
| TP02 | 酒红卡片版 | 叙事口播、历史对照、身份反转 | `references/tp02-wine-card.md` | https://aka.doubaocdn.com/s/fQl5RoB0cs |
| TP03 | 黑网格灰卡版 | 工业调查、产业对抗、事实核查 | `references/tp03-grid-gray.md` | https://aka.doubaocdn.com/s/RiAVW5WwjI |
| TP04 | 白框压边版 | 参考图改版、口播/访谈叙事、无圆角素材窗 + 压边白框 | `references/tp04-white-border.md` | https://aka.doubaocdn.com/s/Xn59w3DVx7 |

- 每张说明卡都记了：版面坐标、圆角/字体/配色、动效与声音、**当初的原始要求**、**反复强调的硬约束**、复用清单、已知坑。
- 新模板从 TP05 起编号；TP01–TP03 是历史交付记录，卡内旧约束与现行 SKILL 冲突时，以现行 SKILL 为准。
- 用户给参考图/参考视频时，参考先作 `candidate`；建立模板和存入模板库前必须用户确认。

## 目录

```text
oral-video-production/
├── SKILL.md
├── agents/
│   ├── doubao.yaml
│   └── openai.yaml
├── references/
│   ├── workflow.md
│   ├── remotion-patterns.md
│   ├── self-check.md
│   ├── samples.md
│   ├── tp01-amber-info.md
│   ├── tp02-wine-card.md
│   ├── tp03-grid-gray.md
│   ├── tp04-white-border.md
│   └── audit-2026-11-27.md
├── scripts/
│   ├── qc_video.py
│   └── qc_captions.py
└── assets/
    ├── template-registry.json
    ├── douyin-safe-area-1080x1920.svg
    ├── audio/
    │   └── README.md
    └── previews/
        └── README.md
```

## 安装

推荐直接把根目录的 `安装提示词.md` 整段发给要安装的 AI 助手。

手动安装：

```bash
cp -a oral-video-production-skill/oral-video-production \
  <workspace>/.user_skills/oral-video-production
```

安装后重新加载技能列表，调用名为 `$oral-video-production`，显示名“口播视频制作”。

## 依赖

- Node 18+、npm/npx、Remotion
- FFmpeg / ffprobe
- Python 3.9+、numpy
- 中文字体：Noto Sans CJK SC Black 900（或同字重替代）

## 样片

四套模板都有真实成片样片，登记在 `references/samples.md`：

- TP01：`03_AI攻克黎曼猜想_v9.mp4`（101.2s）
- TP02：`05_一百年_中国从求人变成被求_v2.mp4`（33.6s）
- TP03：`04_福特建得起厂，却等不来宁王一个点头_v3.mp4`（31.34s）
- TP04：`20261130_03_车企的两块硬骨头_v2.mp4`（35.434s）

## 已知边界

- 仓库不保存样片、JPG 预览和 BGM/SFX 二进制，样片/预览用 CDN；音频资产库只保留索引，运行时从本地 `assets/audio/` 放文件。
- TP01 源工程已不在本机，坐标为成片反测（±3px）；TP02/TP03 有对应 Remotion 工程路径；TP04 源工程为会话路径，清理后不可用。
- TP02 历史样片的字幕带 4/3 帧淡入淡出，属已知缺陷；模板已改为常驻换字。
- TP04 白框 4px 必须独立层，不能改为素材窗 `border`；否则素材宽度会被挤掉。
