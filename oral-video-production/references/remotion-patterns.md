# Remotion 组件骨架

> 只给结构与实现要点，不复制整段业务代码。所有路径都相对 `public/`，用 `staticFile()` 包一层。

## 1. 数据类型

```ts
export type Shot = {
  id: string;
  kind: "image" | "video";
  src: string;
  start: number;          // 秒
  end: number;            // 秒，不含
  tone?: "mono" | "paper" | "color";
  objectPosition?: string;
  fit?: "cover" | "contain";   // 普通画面 cover；地图/图表等信息型素材可 contain
  zoom?: [number, number];
  pan?: [number, number, number, number];
  startFrom?: number;     // 源素材起始秒；ShotLayer 内 ×30 转帧
};

export type TransitionKind =
  | "fade" | "slideLeft" | "slideUp"
  | "wipeLeft" | "wipeUp" | "push" | "blur";

export type Transition = { kind: TransitionKind; frames: number };

export type Callout = {
  start: number;          // 秒
  end: number;            // 秒
  kicker: string;
  main: string;
  trail?: string;
  style?: string;         // 不设固定数量：tag/date/statement/metric/模板自定义
  enter?: string;         // 不设固定数量：mask/pop/slide/blur/模板自定义
  label?: string;         // metric 用
  value?: string | number;
  unit?: string;
};

export type Caption = { start: number; end: number; text: string };

export type OralVideoProps = {
  titleLines: string[];       // 2–3 行，按脚本语义分
  shots: Shot[];
  transitions: Record<number, Transition>; // key = 切点秒
  callouts: Callout[];
  captions: Caption[];
  bgm?: string;
  sfx?: {
    start: number;        // 秒
    src: string;
    volume: number;
    duration: number;     // 帧；必填，按音频实际长度
    fadeOut?: number;     // 帧
  }[];
};
```

## 2. Root：时长取最后镜头

```tsx
import { Composition } from "remotion";
import { OralVideo } from "./OralVideo";
import data from "./data";
import type { OralVideoProps } from "./types";

const props = data as OralVideoProps;
const lastFrame = Math.max(1, Math.ceil(Math.max(...props.shots.map((s) => s.end)) * 30));

export const Root = () => (
  <Composition
    id="OralVideo"
    component={OralVideo}
    durationInFrames={lastFrame}
    fps={30}
    width={1080}
    height={1920}
    defaultProps={props}
  />
);
```

不要写 `shots.length * 90`。最后镜头必须覆盖到 `lastFrame`，否则末帧可能黑。

## 3. 镜头层：动态时长 + 转场延长

```tsx
import { AbsoluteFill, Img, OffthreadVideo, Sequence, staticFile } from "remotion";

const ShotLayer = ({ shot }: { shot: Shot }) => (
  <AbsoluteFill style={{ backgroundColor: "#0A0A0A" }}>
    {shot.kind === "video" ? (
      <OffthreadVideo
        src={staticFile(shot.src)}
        startFrom={Math.round((shot.startFrom ?? 0) * 30)}
        muted
        style={{
          width: "100%",
          height: "100%",
          objectFit: shot.fit ?? "cover",
          objectPosition: shot.objectPosition ?? "center",
        }}
      />
    ) : (
      <Img
        src={staticFile(shot.src)}
        style={{
          width: "100%",
          height: "100%",
          objectFit: shot.fit ?? "cover",
          objectPosition: shot.objectPosition ?? "center",
        }}
      />
    )}
  </AbsoluteFill>
);
```

- 普通画面 `fit` 用 `cover`；地图/图表等必须完整读的信息型素材用 `contain`，黑底留边可以接受，不拉伸、不裁主体。

渲染时给前一镜延长转场帧，当前镜从切点进入：

```tsx
{shots.map((shot, i) => {
  const next = transitions[shot.end];
  const extra = next?.frames ?? 0;
  const from = Math.round(shot.start * 30);
  const dur = Math.max(1, Math.round((shot.end - shot.start) * 30));
  return (
    <Sequence
      key={shot.id}
      from={from}
      durationInFrames={dur + extra}
    >
      <ShotLayer shot={shot} />
    </Sequence>
  );
})}
```

数据层统一用秒；只在 `Sequence` / `OffthreadVideo` 这里 ×30 转帧，不要在 `data.ts` 里混写帧号。

当前镜的入场动画用 `useCurrentFrame()` 的局部帧：

```tsx
const frame = useCurrentFrame();
const t = transitions[shot.start]; // 本镜起点若是切点
const p = t ? Math.min(1, frame / t.frames) : 1;
```

## 4. 转场函数

```tsx
import { interpolate, Easing } from "remotion";

const clamp = { extrapolateLeft: "clamp", extrapolateRight: "clamp" } as const;
const ease = Easing.bezier(0.4, 0, 0.2, 1);

export const enterStyle = (kind: TransitionKind, p: number) => {
  switch (kind) {
    case "fade":
      return { opacity: interpolate(p, [0, 1], [0, 1], clamp) };
    case "slideLeft":
      return {
        opacity: 1,
        transform: `translateX(${interpolate(p, [0, 1], [100, 0], clamp)}%)`,
      };
    case "slideUp":
      return {
        opacity: 1,
        transform: `translateY(${interpolate(p, [0, 1], [100, 0], clamp)}%)`,
      };
    case "wipeLeft":
      return {
        clipPath: `inset(0 ${interpolate(p, [0, 1], [100, 0], clamp)}% 0 0)`,
      };
    case "wipeUp":
      return {
        clipPath: `inset(${interpolate(p, [0, 1], [100, 0], clamp)}% 0 0 0)`,
      };
    case "push":
      return {
        transform: `translateX(${interpolate(p, [0, 1], [100, 0], clamp)}%) scale(${interpolate(p, [0, 1], [1.08, 1], clamp)})`,
      };
    case "blur":
      return {
        opacity: interpolate(p, [0, 0.4, 1], [0, 1, 1], clamp),
        filter: `blur(${interpolate(p, [0, 1], [14, 0], clamp)}px)`,
      };
  }
};
```

- `p` 用 `interpolate(frame, [0, t.frames], [0, 1], {...clamp, easing: ease})`。
- `wipe` 的 `clipPath` 要作用在包住当前镜头的 `AbsoluteFill` 上。
- `slide` 不叠透明度，避免双曝光。
- `push` / `blur` 的缩放不要超过 1.08，防止边缘露黑。

## 5. 标题与卡片

各模板的精确坐标见对应说明卡（本文件不复制模板坐标）：

- `references/tp01-amber-info.md`：黄纸底 + 深灰大卡 + 白色字幕条 + 底部大标题 + 时间轴
- `references/tp02-wine-card.md`：酒红底 + 双白框 + 奶白卡 + 红色字幕条 + 马克笔标题
- `references/tp03-grid-gray.md`：黑网格 + 灰卡 + 三层同心圆角 + 超大描边标题
- `references/tp04-white-border.md`：蓝白红渐变 + 无圆角素材窗 + 4px 白框置顶压边 + 上方直角字幕条

骨架分两层即可：

```tsx
<AbsoluteFill style={{ backgroundColor: "底色" }}>
  {/* 背景层：网格/纹理/压暗 */}
  {/* 外卡 + 内卡 + 媒体窗 */}
  <CaptionBar text={caption} />
  <Title lines={titleLines} />
</AbsoluteFill>
```

- 同一容器体系内，嵌套圆角要同心：外卡半径最大，每向内缩一圈，半径同步减掉 inset。
- 媒体窗、信息卡、字幕条共用同一套半径规则，别各写一套；**贴合接缝/分段圆角**（如 TP02 的 38/0、0/34）、**模板明确无圆角/直角/独立压边框**（TP04、TP05、TP06、TP07 的外框裁切）是明确例外，按模板说明卡处理，不强行套同心。
- 标题按模板选择居中或左对齐；加粗，宽度铺满卡内安全区，不满行才缩字号，不强行把左对齐/居中互换。

## 6. 底部字幕：常驻底板

下面是中性占位实现，颜色、圆角、描边、字号都按新模板替换：

```tsx
const CAPTION_BOX = { left: 120, top: 1132, width: 840, height: 94 };

// 近似宽度：中文/全角按 1em，英文/数字按 0.56em；上线前用实际字体再量一次
const textWidth = (text: string, fontSize: number) => {
  let units = 0;
  for (const ch of text) {
    units += /[\u3000-\u9fff\uff00-\uffef]/.test(ch) ? 1 : 0.56;
  }
  return units * fontSize;
};

const fitFontSize = (text: string, base: number, maxWidth: number, min = 24) => {
  let size = base;
  while (size > min && textWidth(text, size) > maxWidth) size -= 1;
  return size;
};

const CaptionBar = ({ text }: { text: string }) => {
  const fontSize = fitFontSize(text, 34, CAPTION_BOX.width - 60);
  return (
    <div
      style={{
        position: "absolute",
        ...CAPTION_BOX,
        borderRadius: 18,
        background: "rgba(0,0,0,.55)",
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        overflow: "hidden",
      }}
    >
      <div
        style={{
          width: CAPTION_BOX.width - 60,
          color: "#fff",
          fontFamily: "Noto Sans CJK SC, sans-serif",
          fontSize,
          fontWeight: 700,
          lineHeight: 1.15,
          textAlign: "center",
          whiteSpace: "nowrap",
        }}
      >
        {text}
      </div>
    </div>
  );
};
```

上面是中性占位实现，颜色、圆角、描边、字号都按新模板替换。`fitFontSize` 是近似测量，不能保证所有字体完全一致；交付前用 `qc_captions.py` 的低文字帧/边缘检查兜底，不要用 `overflow:hidden` 静默裁字。

主组件里只算当前字幕，**不要条件挂载整条字幕**：

```tsx
const t = frame / 30;
const caption = captions.find((c) => t >= c.start && t < c.end)?.text ?? "";
```

底部整句字幕**不要做透明度淡出/淡入**：`CaptionBar` 常驻，文字直接换。历史样例里做过“每条字幕 4 帧淡入、3 帧淡出”，结果每个句界空一帧；这是已知缺陷，不要复刻。需要入场动画时，只给素材内重点提示，不给底部整句字幕。

## 7. 素材内重点提示

```tsx
const CalloutLayer = ({ c, frame }: { c: Callout; frame: number }) => {
  const t = frame / 30;
  if (t < c.start || t >= c.end) return null; // 仅重点提示层可整条返回 null；CaptionBar 不能
  const local = Math.round((t - c.start) * 30);
  const p = interpolate(local, [0, 10], [0, 1], {
    ...clamp,
    easing: Easing.out(Easing.cubic),
  });

  const enter =
    c.enter === "mask"
      ? { clipPath: `inset(0 ${100 - p * 100}% 0 0)` }
      : c.enter === "pop"
      ? { transform: `scale(${0.92 + p * 0.08})`, opacity: p }
      : c.enter === "slide"
      ? { transform: `translateY(${12 - p * 12}px)`, opacity: p }
      : { filter: `blur(${10 - p * 10}px)`, opacity: p };

  return (
    <div style={{ position: "absolute", left: 38, bottom: 40, ...enter }}>
      <div style={{ fontSize: 20, letterSpacing: 2, color: "#FFE9A8" }}>{c.kicker}</div>
      <div style={{ fontSize: 48, fontWeight: 900, color: "#fff" }}>{c.main}</div>
      {c.trail ? <div style={{ fontSize: 22, color: "rgba(255,255,255,.82)" }}>{c.trail}</div> : null}
    </div>
  );
};
```

- 放在媒体窗容器内，坐标按当前版式取，不要用全屏绝对坐标硬套旧值。
- 一次只渲染一条：`const t = frame / 30; callouts.filter(c => t >= c.start && t < c.end).slice(-1)`。
- 位置按镜头主体避让；不要固定死在一个坐标。
- 样式不设固定数量：`tag` / `date` / `statement` / `metric`（label + value + unit）/ 模板自定义都可；入场也可按模板加 `slam`/`punch`/`flip`/`zoom`。
- `statement` 样式可放大到 54–64px，加半透明底板；`metric` 用大数字 + 小单位，数字必须和脚本/素材核对。

## 8. 音频与音效

```tsx
const {durationInFrames} = useVideoConfig();
// 占位值：按 BGM 与人声响度实测，0.20 只是起调基准，不是固定值
const bgmVolume = 0.14;

<Audio src={staticFile("audio/voice.wav")} />
{bgm ? (
  <Audio
    src={staticFile(bgm)}
    loop
    volume={(f) =>
      interpolate(f, [0, 12, durationInFrames - 28, durationInFrames], [0, bgmVolume, bgmVolume, 0], {
        extrapolateLeft: "clamp",
        extrapolateRight: "clamp",
      })
    }
  />
) : null}
{sfx?.map((s, i) => (
  <Sequence key={i} from={Math.round(s.start * 30)} durationInFrames={s.duration}>
    <Audio
      src={staticFile(s.src)}
      volume={(f) =>
        s.fadeOut
          ? interpolate(f, [Math.max(0, s.duration - s.fadeOut), s.duration], [s.volume, 0], {
              extrapolateLeft: "clamp",
              extrapolateRight: "clamp",
            })
          : s.volume
      }
    />
  </Sequence>
))}
```

- BGM 用抖音热门曲，不用 AI 生成；`loop` 必须开，避免片子比 BGM 长时中途静音。
- SFX 的 `duration` 按音频实际长度写，不要固定 30 帧；长音效（如 1.65s 铃铛）会被截断。`fadeOut` 用 6–12 帧，避免尾音硬切。
- 音效只挂段落节点，不逐镜加；优先从 `assets/audio/sfx/` 选。
- 人声轨道不要加 `volume` 压缩；需要时在音频处理阶段做。

## 9. 渲染命令

```bash
npx remotion render src/index.ts OralVideo out/master.mp4 \
  --codec=h264 --pixel-format=yuv420p \
  --video-bitrate=12M --audio-codec=aac --audio-bitrate=192k \
  --concurrency=4
```

渲染后先跑 `scripts/qc_video.py`，再做 `references/self-check.md` 的人工检查。
