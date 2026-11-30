# Remotion 组件骨架

> 只给结构与实现要点，不复制整段业务代码。所有路径都相对 `public/`，用 `staticFile()` 包一层。

## 1. 数据类型

```ts
export type Shot = {
  id: string;
  kind: "image" | "video";
  src: string;
  start: number;          // 全局帧
  end: number;            // 全局帧，不含
  tone?: "mono" | "paper" | "color";
  objectPosition?: string;
  zoom?: [number, number];
  pan?: [number, number, number, number];
  startFrom?: number;     // 视频从源素材第几帧开始
};

export type TransitionKind =
  | "fade" | "slideLeft" | "slideUp"
  | "wipeLeft" | "wipeUp" | "push" | "blur";

export type Transition = { kind: TransitionKind; frames: number };

export type Callout = {
  start: number;
  end: number;
  kicker: string;
  main: string;
  trail?: string;
  style?: "tag" | "date" | "statement";
  enter?: "mask" | "pop" | "slide" | "blur";
};

export type Caption = { start: number; end: number; text: string };

export type OralVideoProps = {
  titleLines: [string, string];
  shots: Shot[];
  transitions: Record<number, Transition>; // key = 切点帧
  callouts: Callout[];
  captions: Caption[];
  bgm?: string;
  sfx?: { frame: number; src: string; volume: number }[];
};
```

## 2. Root：时长取最后镜头

```tsx
import { Composition } from "remotion";
import { OralVideo } from "./OralVideo";
import data from "./data";
import type { OralVideoProps } from "./types";

const props = data as OralVideoProps;
const lastFrame = Math.max(...props.shots.map((s) => s.end));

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

不要写 `shots.length * 90`。

## 3. 镜头层：动态时长 + 转场延长

```tsx
import { AbsoluteFill, Img, OffthreadVideo, Sequence, staticFile } from "remotion";

const ShotLayer = ({ shot }: { shot: Shot }) => (
  <AbsoluteFill style={{ backgroundColor: "#0A0A0A" }}>
    {shot.kind === "video" ? (
      <OffthreadVideo
        src={staticFile(shot.src)}
        startFrom={shot.startFrom ?? 0}
        muted
        style={{
          width: "100%",
          height: "100%",
          objectFit: "cover",
          objectPosition: shot.objectPosition ?? "center",
        }}
      />
    ) : (
      <Img
        src={staticFile(shot.src)}
        style={{
          width: "100%",
          height: "100%",
          objectFit: "cover",
          objectPosition: shot.objectPosition ?? "center",
        }}
      />
    )}
  </AbsoluteFill>
);
```

渲染时给前一镜延长转场帧，当前镜从切点进入：

```tsx
{shots.map((shot, i) => {
  const next = transitions[shot.end];
  const extra = next?.frames ?? 0;
  return (
    <Sequence
      key={shot.id}
      from={shot.start}
      durationInFrames={shot.end - shot.start + extra}
    >
      <ShotLayer shot={shot} />
    </Sequence>
  );
})}
```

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

三套模板的精确坐标见：

- `references/tp01-amber-info.md`：黄纸底 + 深灰大卡 + 白色字幕条 + 底部大标题 + 时间轴
- `references/tp02-wine-card.md`：酒红底 + 双白框 + 奶白卡 + 红色字幕条 + 马克笔标题
- `references/tp03-grid-gray.md`：黑网格 + 灰卡 + 三层同心圆角 + 超大描边标题

骨架分两层即可：

```tsx
<AbsoluteFill style={{ backgroundColor: "底色" }}>
  {/* 背景层：网格/纹理/压暗 */}
  {/* 外卡 + 内卡 + 媒体窗 */}
  <CaptionBar text={caption} />
  <Title lines={titleLines} />
</AbsoluteFill>
```

- 嵌套圆角要同心：外卡半径最大，每向内缩一圈，半径同步减掉 inset。
- 媒体窗、信息卡、字幕条共用同一套半径规则，别各写一套。
- 标题左对齐、加粗，宽度铺满卡内安全区，不满行才缩字号。

## 6. 底部字幕：常驻底板

下面是中性占位实现，颜色、圆角、描边、字号都按新模板替换：

```tsx
const CAPTION_BOX = { left: 120, top: 1132, width: 840, height: 94 };

const CaptionBar = ({ text }: { text: string }) => (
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
        fontSize: 34,
        fontWeight: 700,
        lineHeight: 1.15,
        textAlign: "center",
        whiteSpace: "nowrap",
        overflow: "hidden",
      }}
    >
      {text}
    </div>
  </div>
);
```

主组件里只算当前字幕，**不要条件挂载整条字幕**：

```tsx
const caption = captions.find((c) => frame >= c.start && frame < c.end)?.text ?? "";
```

底部整句字幕**不要做透明度淡出/淡入**：`CaptionBar` 常驻，文字直接换。历史样例里做过“每条字幕 4 帧淡入、3 帧淡出”，结果每个句界空一帧；这是已知缺陷，不要复刻。需要入场动画时，只给素材内重点提示，不给底部整句字幕。

## 7. 素材内重点提示

```tsx
const CalloutLayer = ({ c, frame }: { c: Callout; frame: number }) => {
  if (frame < c.start || frame >= c.end) return null;
  const local = frame - c.start;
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
- 一次只渲染一条：`callouts.filter(c => frame >= c.start && frame < c.end).slice(-1)`。
- 位置按镜头主体避让；不要固定死在一个坐标。
- `statement` 样式可放大到 54–64px，加半透明底板。

## 8. 音频与音效

```tsx
<Audio src={staticFile("audio/voice.wav")} />
<Audio src={staticFile(bgm)} volume={0.2} />
{sfx.map((s, i) => (
  <Sequence key={i} from={s.frame} durationInFrames={30}>
    <Audio src={staticFile(s.src)} volume={s.volume} />
  </Sequence>
))}
```

- BGM 用抖音热门曲，不用 AI 生成。
- 音效只挂段落节点，不逐镜加。
- 人声轨道不要加 `volume` 压缩；需要时在音频处理阶段做。

## 9. 渲染命令

```bash
npx remotion render src/index.ts OralVideo out/master.mp4 \
  --codec=h264 --pixel-format=yuv420p \
  --video-bitrate=12M --audio-codec=aac --audio-bitrate=192k \
  --concurrency=4
```

渲染后先跑 `scripts/qc_video.py`，再做 `references/self-check.md` 的人工检查。
