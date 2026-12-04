# 口播视频制作 Skill

`oral-video-production`：从飞书脚本/配音到竖屏成片的可复用 Skill。包含 Remotion 工程骨架、七套已登记模板、字幕/转场实现、交付前自检脚本与抖音安全区参考。

> 版本：2026-12-04 规则同步版  
> 模板：TP01 明黄信息版 / TP02 酒红卡片版 / TP03 黑网格灰卡版 / TP04 白框压边版 / TP05 黑黄白卡版 / TP06 黑网格白卡版 / TP07 斜格白框版  
> 仓库：https://github.com/wuxi293-maker/oral-video-production-skill

## 这套 Skill 解决什么

- 口播不固定单镜 3 秒，按脚本语义和语音节奏切。
- 硬切为主，转场只放在章节/时空跳点，不逐切点堆；可用多种样式。
- 素材内重点提示按词级时间轴出现，入场用遮罩/弹入/上滑/模糊；同一时刻最多一条主提示。
- 底部整句字幕底板/背景层常驻，只换文字；文字匹配不到区间时可为空，但底板不能整条消失；一句可跨镜头。
- 标题只用脚本标题、全片固定、去标点，按语义分 2–3 行，不硬拆；居中或左对齐按模板，不强行互换。
- 普通画面 `cover`；地图/图表等必须完整读的信息型素材可 `contain`，黑底留边可接受，不拉伸、不裁主体。
- BGM 用抖音热门曲、不用 AI 生成；0.20 只是起调基准，按人声/BGM 响度实测，常见 0.08–0.20。
- 不做结尾卡：结尾收在素材/原片现场画面并淡化，不额外挂账号条、栏目条、标题卡。
- 制作完成后必须自检：素材—音频对应、素材异常、字幕闪动、抖音字幕和操作安全区；QC 脚本为 PASS/REVIEW/FAIL 三态。

## 模板

| 编号 | 名称 | 适用 | 说明卡 | 预览 |
|---|---|---|---|---|
| TP01 | 明黄信息版 | 资讯口播、数据解读、产业分析 | `references/tp01-amber-info.md` | https://aka.doubaocdn.com/s/g4wx45oPmB |
| TP02 | 酒红卡片版 | 叙事口播、历史对照、身份反转 | `references/tp02-wine-card.md` | https://aka.doubaocdn.com/s/fQl5RoB0cs |
| TP03 | 黑网格灰卡版 | 工业调查、产业对抗、事实核查 | `references/tp03-grid-gray.md` | https://aka.doubaocdn.com/s/RiAVW5WwjI |
| TP04 | 白框压边版 | 参考图改版、口播/访谈叙事、无圆角素材窗 + 压边白框 | `references/tp04-white-border.md` | https://aka.doubaocdn.com/s/Xn59w3DVx7 |
| TP05 | 黑黄白卡版 | 人物创业叙事、品牌故事、长口播；黑黄肌理 + 白卡 + 黑窗 + 互动标签 | `references/tp05-black-yellow-card.md` | https://aka.doubaocdn.com/s/UwxLwTBOYf |
| TP06 | 黑网格白卡版 | 口播/访谈叙事、品牌与产品解读、产业分析；黑网格 + 白卡 + 黑窗 + 左对齐标题 | `references/tp06-black-grid-white-card.md` | https://aka.doubaocdn.com/s/Dt6dAO2LZD |
| TP07 | 斜格白框版 | 口播/访谈叙事、历史对照、品牌与产业故事；斜格背景 + 白框画幅 + 白/黄多行标题 | `references/tp07-diagonal-frame.md` | https://aka.doubaocdn.com/s/ddZMUYJcwX |

- 每张说明卡都记了：版面坐标、圆角/字体/配色、动效与声音、**当初的原始要求**、**反复强调的硬约束**、复用清单、已知坑。
- 本机口播模板库是主库；Skill 内 `references/tpXX-*.md` 与 `assets/template-registry.json` 是镜像。版式坐标以模板库说明卡为准，内容/剪辑规则以 `SKILL.md` 与 `references/edit-logic.md` 为准。
- 模板说明卡里的历史参数（固定 1–2 行、素材不重复、固定 BGM 增益、默认结尾卡）只作登记摘要，不覆盖现行通用规则。
- 新模板从 TP08 起编号；用户给参考图/参考视频时，参考先作 `candidate`；建立模板和存入模板库前必须用户确认。

## 目录

```text
oral-video-production/
├── SKILL.md
├── agents/
│   ├── doubao.yaml
│   └── openai.yaml
├── references/
│   ├── edit-logic.md
│   ├── workflow.md
│   ├── remotion-patterns.md
│   ├── self-check.md
│   ├── samples.md
│   ├── tp01-amber-info.md
│   ├── tp02-wine-card.md
│   ├── tp03-grid-gray.md
│   ├── tp04-white-border.md
│   ├── tp05-black-yellow-card.md
│   ├── tp06-black-grid-white-card.md
│   ├── tp07-diagonal-frame.md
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

七套模板都有真实成片样片，登记在 `references/samples.md`：

- TP01：`03_AI攻克黎曼猜想_v9.mp4`（101.2s）
- TP02：`05_一百年_中国从求人变成被求_v2.mp4`（33.6s）
- TP03：`04_福特建得起厂，却等不来宁王一个点头_v3.mp4`（31.34s）
- TP04：`20261130_03_车企的两块硬骨头_v2.mp4`（35.434s）
- TP05：`20261201_04_从福建小厂到全球宁王_v3.mp4`（65.967s）
- TP06：`20261202_02_宁王的换电生意_v2.mp4`（23.253s）
- TP07：`20261201_02_孙中山没求来的_v2.mp4`（31.339s）

## 已知边界

- 仓库不保存样片、JPG 预览和 BGM/SFX 二进制，样片/预览用 CDN；音频资产库只保留索引，运行时从本地 `assets/audio/` 放文件。
- TP01 源工程已不在本机，坐标为成片反测（±3px）；TP02/TP03 有对应 Remotion 工程路径；TP04/TP05/TP06/TP07 源工程为会话路径，清理后不可用。
- TP02 历史样片的字幕带 4/3 帧淡入淡出，属已知缺陷；模板已改为常驻换字。
- TP04 白框 4px 必须独立层，不能改为素材窗 `border`；否则素材宽度会被挤掉。
