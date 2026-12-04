# 样片与源工程

> 2026-12-03 登记 TP07；TP05、TP06 于 2026-12-02 登记。样片都是真实交付过的成片，不是演示片。
> 表中的标题字号、BGM 增益等是**历史样片记录**，不是当前默认值；复用时以 `SKILL.md` 与 `edit-logic.md` 为准。

## 总览

| 模板 | 样片 | 时长 | 规格 | 预览 |
|---|---|---|---|---|
| TP01 明黄信息版 | `03_AI攻克黎曼猜想_v9.mp4` | 101.2s | 1080×1920 / 30fps / ~11.8Mbps | https://aka.doubaocdn.com/s/g4wx45oPmB |
| TP02 酒红卡片版 | `05_一百年_中国从求人变成被求_v2.mp4` | 33.6s | 1080×1920 / 30fps / ~11.9Mbps | https://aka.doubaocdn.com/s/fQl5RoB0cs |
| TP03 黑网格灰卡版 | `04_福特建得起厂，却等不来宁王一个点头_v3.mp4` | 31.34s | 1080×1920 / 30fps / ~11.7Mbps | https://aka.doubaocdn.com/s/RiAVW5WwjI |
| TP04 白框压边版 | `20261130_03_车企的两块硬骨头_v2.mp4` | 35.434s | 1080×1920 / 30fps / 12.2Mbps | https://aka.doubaocdn.com/s/Xn59w3DVx7 |
| TP05 黑黄白卡版 | `20261201_04_从福建小厂到全球宁王_v3.mp4` | 65.967s | 1080×1920 / 30fps / 12.40Mbps | https://aka.doubaocdn.com/s/UwxLwTBOYf |
| TP06 黑网格白卡版 | `20261202_02_宁王的换电生意_v2.mp4` | 23.253s | 1080×1920 / 30fps / 12.0Mbps | https://aka.doubaocdn.com/s/8ESir2Tp6p |
| TP07 斜格白框版 | `20261201_02_孙中山没求来的_v2.mp4` | 31.339s | 1080×1920 / 30fps / 11.87Mbps | https://aka.doubaocdn.com/s/suQqR0rU4W |

## TP01｜明黄信息版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/03_AI攻克黎曼猜想_v9.mp4`（143MB） |
| 预览 CDN | https://aka.doubaocdn.com/s/g4wx45oPmB |
| 规格 | 101.2s / 3036 帧 / 1080×1920 / 30fps / ~11.8Mbps / AAC 192k |
| 结构 | 口播片；硬切为主，章节点少量 fade/wipe/push；音效约 6–10 处/100s |
| 技术 QC | 交付时通过（时长、黑帧、冻结、音量；字幕条逐帧） |
| 源工程 | 本机已无；坐标为成片反测 |
| 已知差异 | 三处圆角同为 34px 但非同心；标题字号为自动收缩，不是固定值 |

## TP02｜酒红卡片版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/20261126_一百年，中国从求人变成被求/05_一百年_中国从求人变成被求_v2.mp4`（50MB） |
| 预览 CDN | https://aka.doubaocdn.com/s/fQl5RoB0cs |
| 规格 | 33.6s / 1008 帧 / 1080×1920 / 30fps / ~11.9Mbps / AAC 192k |
| 结构 | 24 个镜头 / 23 个切点 / 9 个转场 / 12 条重点提示 / 6 处音效 |
| 技术 QC | 交付时通过；字幕逐帧检查发现句界空帧（已在新规则中修正） |
| 源工程 | `/home/user/Doubao/chats/38456561376081154/ep05/remotion/src/Ep05.tsx` |
| 已知差异 | 字幕每条 4 帧淡入、3 帧淡出 → 句界空一帧；模板复用时改为常驻换字 |

## TP03｜黑网格灰卡版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/2026-11-27_04_福特建得起厂，却等不来宁王一个点头_v3/04_福特建得起厂，却等不来宁王一个点头_v3.mp4`（46MB） |
| 预览 CDN | https://aka.doubaocdn.com/s/RiAVW5WwjI |
| 规格 | 31.34s / 940 帧 / 1080×1920 / 30fps / ~11.7Mbps / AAC 192k |
| 结构 | 10 个镜头 / 9 个切点 / 4 个转场 / 8 条重点提示 / 9 处音效 |
| 技术 QC | 交付时通过（时长、黑帧、冻结、音量、字幕条） |
| 源工程 | `/home/user/Doubao/chats/38456561376081154/ep04_ford/remotion/src/Ep04Ford.tsx` |
| 已知差异 | BGM 增益 0.28（其余模板 0.20），因为片长更短、口播更密 |

## TP04｜白框压边版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/20261130_03_车企的两块硬骨头_v2/20261130_03_车企的两块硬骨头_v2.mp4`（52.5MB） |
| 预览 CDN | https://aka.doubaocdn.com/s/Xn59w3DVx7 |
| 规格 | 35.434s / 1063 帧 / 1080×1920 / 30fps / 12.2Mbps / AAC 192k |
| 结构 | 12 个镜头 / 全片硬切 / 4 条素材内重点提示 / 11 处音效 |
| 技术 QC | 交付时通过（时长、黑帧、冻结、音量、编码、字幕条）；14.8s「同一天」单帧低文字为 REVIEW，非 FAIL |
| 源工程 | `/home/user/Doubao/chats/38456561376081154/ep03_cheqi/remotion/src/OralVideo.tsx`（会话路径，清理后不可用） |
| 已知差异 | 素材窗无圆角、858 宽居中；4px 白框独立置顶；字幕条上方直角；BGM 0.20 + loop + 淡入淡出 |

## TP05｜黑黄白卡版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/20261201_04_从福建小厂到全球宁王_v3/20261201_04_从福建小厂到全球宁王_v3.mp4`（103.95MB） |
| 预览 CDN | https://aka.doubaocdn.com/s/UwxLwTBOYf |
| 规格 | 65.967s / 1979 帧 / 1080×1920 / 30fps / 12.40Mbps / AAC 192k |
| 结构 | 27 个镜头 / 3 个章节转场 / 20 条重点提示 / 7 处音效 |
| 技术 QC | 交付时通过（时长、黑帧、冻结、音量、编码、字幕条） |
| 源工程 | `/home/user/Doubao/chats/38456561376081154/ep03_zeng/remotion/src/OralVideo.tsx`（会话路径，清理后不可用） |
| 已知差异 | 非结尾重点提示全部居中裸字 88/112px；S15/S16 为避让居中大字，合影做 1.58→1.63 推近 + 固定 panY -240；BGM《蜉蝣志》0.085 为母带偏热时的样片值 |

## TP06｜黑网格白卡版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/20261202_02_宁王的换电生意_v2/20261202_02_宁王的换电生意_v2.mp4`（34MB） |
| 预览 CDN | https://aka.doubaocdn.com/s/8ESir2Tp6p |
| 模板预览图 | https://aka.doubaocdn.com/s/Dt6dAO2LZD |
| 规格 | 23.253s / 697 帧 / 1080×1920 / 30fps / 12.0Mbps / AAC 192k |
| 结构 | 11 个镜头 / 硬切为主 / 6 个章节转场 / 约 9 条重点提示 / 6 处音效 |
| 技术 QC | 交付时通过（时长、黑帧、冻结、音量、编码、字幕条） |
| 源工程 | `/home/user/Doubao/chats/38456561376081154/ep05_wuling`（会话路径，清理后不可用） |
| 已知差异 | 背景 blur 15（v1 为 30）；标题 Bold 700 / 2px（v3 候选曾为 Black 900 / 3px）；BGM 为舒缓纯音乐《幽静》0.20 |

## TP07｜斜格白框版

| 项目 | 内容 |
|---|---|
| 完整样片 | `dou_talk video/20261201_02_孙中山没求来的_v2/20261201_02_孙中山没求来的_v2.mp4`（45.1MB） |
| 完整样片 CDN | https://aka.doubaocdn.com/s/suQqR0rU4W |
| 模板预览图 | https://aka.doubaocdn.com/s/ddZMUYJcwX |
| 规格 | 31.339s / 940 帧 / 1080×1920 / 30fps / 11.87Mbps / AAC 192k |
| 结构 | 18 个镜头节点 / 4 个转场 / 11 条重点提示 / 11 处音效 |
| 技术 QC | 交付时通过（时长、黑帧、冻结、音量、编码、字幕条） |
| 源工程 | `/home/user/Doubao/chats/38456561376081154/ep02_ford_sun/remotion/src/OralVideo.tsx`（会话路径，清理后不可用） |
| 已知差异 | 标题 92/84px、900 字重、5px 黑描边；白色画框 840×1150，不是 TP04 的压边白框；BGM `bgm_closeup` 0.16 |
