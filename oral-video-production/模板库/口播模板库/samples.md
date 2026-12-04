# 口播模板库｜样片索引

> 用途：登记每个模板对应的最终成片，便于复用时直接找参考。
> 规则：同一模板有多版时，**只登记最后版本**；旧版本不写入索引。

## active 模板样片

| 编号 | 模板 | 来源成片 | 时长 | 本地路径 |
|---|---|---|---|---|
| TP01 | 明黄信息版 | 《03｜AI攻克黎曼猜想那天，宁德时代的海外储能大单已经在路上》v9 | 101.2s | `Movies/dou_talk video/03_AI攻克黎曼猜想_v9.mp4` |
| TP02 | 酒红卡片版 | 《05｜一百年，中国从求人变成被求》v2 | 33.6s | `Movies/dou_talk video/20261126_一百年，中国从求人变成被求/05_一百年_中国从求人变成被求_v2.mp4` |
| TP03 | 黑网格灰卡版 | 《04｜福特建得起厂，却等不来宁王一个点头》v3 | 31.34s | `Movies/dou_talk video/2026-11-27_04_福特建得起厂，却等不来宁王一个点头_v3/04_福特建得起厂，却等不来宁王一个点头_v3.mp4` |
| TP04 | 白框压边版 | 《20261130_03_车企的两块硬骨头》v2 | 35.434s | `Movies/dou_talk video/20261130_03_车企的两块硬骨头_v2/20261130_03_车企的两块硬骨头_v2.mp4` |
| TP05 | 黑黄白卡版 | 《20261201_04_从福建小厂到全球宁王》v3 | 65.967s | `Movies/dou_talk video/20261201_04_从福建小厂到全球宁王_v3/20261201_04_从福建小厂到全球宁王_v3.mp4` |
| TP06 | 黑网格白卡版 | 《20261202_02_宁王的换电生意》v2 | 23.253s | `Movies/dou_talk video/20261202_02_宁王的换电生意_v2/20261202_02_宁王的换电生意_v2.mp4` |
| TP07 | 斜格白框版 | 《20261201_02_孙中山没求来的》v2 | 31.339s | `Movies/dou_talk video/20261201_02_孙中山没求来的_v2/20261201_02_孙中山没求来的_v2.mp4` |

## 预览图

本地：`previews/TP01_明黄信息版.jpg` … `previews/TP07_斜格白框版.jpg`，总览 `previews/00_全部模板预览_TP01-TP07.jpg`。

线上（CDN）：

- TP01：https://aka.doubaocdn.com/s/g4wx45oPmB
- TP02：https://aka.doubaocdn.com/s/fQl5RoB0cs
- TP03：https://aka.doubaocdn.com/s/RiAVW5WwjI
- TP04：https://aka.doubaocdn.com/s/Xn59w3DVx7
- TP05：https://aka.doubaocdn.com/s/UwxLwTBOYf
- TP06：https://aka.doubaocdn.com/s/Dt6dAO2LZD
- TP07：https://aka.doubaocdn.com/s/ddZMUYJcwX
- 全模板总览：https://aka.doubaocdn.com/s/Vcbtxwjoe7

## 新增样片登记格式

```text
| TP08 | 模板名 | 《脚本名》v1 | 00.000s | `Movies/dou_talk video/日期_脚本名/成片.mp4` |
```

- 只登记最终版；修改版不覆盖旧行，直接替换成新版本。
- 路径写相对 `Movies` 的路径，便于换机时只改根目录。
- 预览图优先用 CDN；本地 JPG 只作备份，不入 Git。
