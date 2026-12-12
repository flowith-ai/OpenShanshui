# Open山水 · OpenShanshui

[English](README.md) · **中文**

<a href="https://github.com/flowith-ai/OpenShanshui/releases/download/v1/ink-then-mountains-zh.mp4"><img src="docs/hero.webp" width="960" alt="《墨落成山》片段：一滴墨炸开成云海上的水墨群山，镜头在青绿山水间穿行，巨峰立起，夜色和月亮降下"></a>

<a href="https://flowith.io/community/ink-then-mountains-570-painted-peaks-coded-in-bl?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=hero-button-zh"><img src="docs/btn-remix.zh.svg" height="48" alt="在 Flowith 做同款"></a>&nbsp;
<a href="https://flowith-ai.github.io/OpenShanshui/examples/web/"><img src="docs/btn-fly.zh.svg" height="48" alt="浏览器里飞一遍"></a>&nbsp;
<a href="#快速开始"><img src="docs/btn-run.zh.svg" height="48" alt="自己本地跑"></a>

**墨落十公里，开源一座真 3D 山水世界。** OpenShanshui 是一套用代码做山水画影片、场景和世界的开源工具包。
《墨落成山》（*Ink, Then Mountains*）背后的全部东西都在这里：一部 26 秒、2.39:1 宽银幕的短片，570 座画出来的山
立在真实的 3D 世界里，镜头穿行约 10 公里，飞向一座 4.8 公里高的巨峰；水墨、青绿、泼彩、夜四种画风，像墨在绢上
洇开一样在三维空间里扩散。

**没有一帧是 AI 视频模型生成的。** 山是 Nano Banana 3 画的；Blender Python 搭起整个世界，用 Cycles 路径追踪渲染；
墨爆、绢纹、夜色调色都由 Python 合成。没有人打开过 Blender 的界面，每个镜头都是一段脚本。连同前面所有试错的轮次，
在 Flowith 上花的积分不到 45 美元。

场景脚本、合成脚本、每张画的四种画风、配乐、清理抠图的工具、导出成 JSON 的整个世界，还有一个能在浏览器里飞的
three.js 版本，全部开源。

完整影片：[英文版](https://github.com/flowith-ai/OpenShanshui/releases/download/v1/ink-then-mountains-en.mp4) ·
[中文片尾版](https://github.com/flowith-ai/OpenShanshui/releases/download/v1/ink-then-mountains-zh.mp4)
（MP4，2560×1072，24 帧/秒，含片尾 30 秒，123 MB）· [Flowith 社区页](https://flowith.io/community/ink-then-mountains-570-painted-peaks-coded-in-bl?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=intro-zh)

| | |
|---|---|
| ![1.0 秒：水墨群山从云海里冲出来](docs/stills/still-1.0s.jpg) | ![9.5 秒：云海上的青绿山水](docs/stills/still-9.5s.jpg) |
| ![19.0 秒：石青石绿渗进巨峰](docs/stills/still-19.0s.jpg) | ![23.5 秒：夜、月亮和古松](docs/stills/still-23.5s.jpg) |

## 你可以拿它做什么

- **拍一部自己的山水片。** 画一张新的山（用 Nano Banana 3 或自己的笔），切成一座座山，跑一遍清理工具，同一个世界、
  同一条飞行路线、同样的画风扩散，就会用你的画渲出来。
- **做 MV 和演出背景。** 每个事件都踩在配乐的拍子上。换上你的曲子，挪动拍点（`T1`、`T2`、`T3` 和 `comp.py` 里的墨爆），
  画风就跟着你的音乐扩散。
- **做网页游戏或交互页面。** [`examples/web/`](examples/web/) 是同一个世界的 three.js 版本，只有一个 HTML 文件：
  影片机位跟着配乐走，按 W A S D 自由飞行，四种画风实时扩散。游戏可以从这里起步。[在线试一下](https://flowith-ai.github.io/OpenShanshui/examples/web/)。
- **搬进 Godot、Unity、Unreal。** [`layout/ink-then-mountains.json`](layout/) 里有每座山的位置、大小、用哪几张画、
  什么时候升起，每一帧的机位，以及每一帧每种画风扩散到了多远。这几个引擎的代码不在仓库里，three.js 示例演示了怎么读这个文件。
- **壁纸、海报、主视觉。** 飞行路线上任意一帧都能单独渲，宽度按你需要。
- **一套画好的山。** 16 座透明底的山和一座巨峰，每座都有水墨、青绿、泼彩、夜四种画风和几档小尺寸；还有勾云、古松、
  印章、月亮、夜空。MIT 协议。
- **什么都不装，直接改。** [在 Flowith 做同款](https://flowith.io/community/ink-then-mountains-570-painted-peaks-coded-in-bl?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=build-list-zh)
  会把整个工程复制进你的画布。让画布上的编程 Agent 改飞行路线、换画、换配乐，在那里直接渲。

<a href="https://flowith-ai.github.io/OpenShanshui/examples/web/"><img src="docs/web-demo.jpg" width="720" alt="three.js 版本的 24.5 秒：月下的夜色巨峰，下方是时间轴和自由飞行按钮"></a>

## 原理

```
 Nano Banana 3      画：16 座山和一座巨峰，各 4 种画风；勾云、古松、印章、月亮、夜空
      │             tools/defringe.py、tools/fix_remnants.py  ──► 干净的抠图，暗色天空上没有白边
      ▼
 Blender 5.3        flight.py：570 张立着的画放进 3D 世界、山脚是云海，10 公里的镜头路线，
 (Python, Cycles)   四种画风从三维空间里的点向外扩散  ──► frames/（路径追踪）
      ▼
 Python             comp.py：墨滴、墨爆和泼彩、古松、印章、绢纹、夜色调色
      │             endcard.py：水印和片尾卡
      ▼
 ffmpeg             + music/score.wav  ──► out/film.mp4、out/film-endcard.mp4
```

- **画立在 3D 里。** 每座山是一张始终转过来正对镜头的画，所以从任何角度看都还是画，近山远山的视差是真的。山脚融进
  3D 云海，远山向绢色褪去，就像真正的山水长卷。
- **画风是扩散过去的，不是转场。** 每种画风从世界里的一个点出发，边缘参差地向外洇开：青绿 5.8 秒从镜头路线上开始，
  泼彩 18.75 秒从巨峰开始，夜色 19.45 秒起从巨峰山顶往下铺。每个材质都知道每种画风此刻扩散到了自己这里没有。
- **踩在拍子上。** 墨滴、3.1 秒山破云、11.9 秒巨峰现身、17.19 秒墨爆、18.75 秒泼彩、23.95 秒印章，都对在配乐的重拍上。
- **一帧一帧来。** `flight.py` 可以单独渲任意一帧，所以中断能续渲、能分给多台机器，修一处只重渲受影响的那几秒。

## 快速开始

```bash
git clone https://github.com/flowith-ai/OpenShanshui.git && cd OpenShanshui    # 约 170 MB

# 1. 在浏览器里飞一遍（不用装任何东西）
python3 -m http.server 8000       # 然后打开 http://localhost:8000/examples/web/

# 2. 渲染影片（zsh；PATH 里有 Blender 5.3；Python 3 装好 numpy、opencv-python、pillow；ffmpeg）
./render.sh 960 24 METAL          # 预览：Apple M4 Pro 上约 1 秒一帧
./render.sh 2560 64 OPTIX         # 正式版分辨率：适用支持 OptiX 的 NVIDIA GPU
# Apple 芯片请改用 ./render.sh 2560 64 METAL。

# 3. 渲一帧，或者把世界导出成 JSON
VER=A blender -b -P flight.py -- peaks frames 960 24 300 METAL
VER=A blender -b -P tools/export_layout.py -- layout.json
```

macOS 上 `blender` 是 `/Applications/Blender.app/Contents/MacOS/Blender`。`render.sh` 的参数是
`[宽度] [采样数] [METAL|OPTIX|CUDA|CPU] [起始帧] [结束帧]`，输出 `frames/`、`out/film.mp4` 和 `out/film-endcard.mp4`；
中断后可用同一条命令继续。自定义帧范围只限制 Blender 渲染，合成仍需要完整的帧序列（第 3–623 帧）。
如果只想渲一帧、不合成影片，请用上面的 Blender 命令。片尾卡用 macOS 的苹方字体，其他系统把 `FONT` 设成你有权使用的 `.ttf` 或 `.ttc`。

## 改成你自己的

| 想改的 | 在哪里 |
|---|---|
| 飞行路线 | `flight.py`：`v`（镜头速度，按配乐逐秒设定）、`pz`（高度）、`CURVE` 和 `SWERVE`（走向）、`LT`（焦距）。山是沿路线摆的，改了路线山会跟着动。 |
| 四种画风 | `flight.py` 里的 `T1, T2, T3`，`ORG`（每种画风从哪里开始扩散），`bloomR()`（扩散多快），`PAL`（每种画风远处褪向的颜色）。 |
| 山 | `peaks/<山>_<ink\|qinglu\|pocai\|night>_L1.png`（L2/L4/L8 是小尺寸）和巨峰 `zgiant_*`。画一张透明底的山，切成一座座，再跑 `tools/defringe.py` 和 `tools/fix_remnants.py`。 |
| 巨峰 | `flight.py` 里的 `GH`（4,800 米）；夜版和泼彩版由它的青绿版经 `tools/giant_night2.py`、`tools/giant_styles.py` 生成。 |
| 夜 | `nb3/nightsky2.png`、`nb3/cloudsea_night*.png`（画出来的云海，`tools/cloudsea_tex.py` 做成无缝）、`moon.png`。 |
| 墨爆和结尾 | `comp.py`：`climax()`、`pine_in()`、`ending()`、`night_grade()`。 |
| 片尾卡 | `endcard.json`（两行字）和 `endcard.py`。 |
| 配乐 | `music/score.wav`。挪一个拍点，就把对应的事件一起挪。 |

## 目录

```
flight.py, comp.py, endcard.py, render.sh   影片：场景、合成、片尾卡、一条命令渲染
peaks/       16 座山 + 巨峰，各 4 种画风、4 档尺寸（L1 原尺寸，L2/L4/L8 更小）
clouds/      勾云；nb3/ 泼彩、古松、印章、夜空、夜里的云海（nb3/source/ 是原图）
moon.png, drop.png, splash.png, assets/silk.png
music/       score.wav（见 NOTICE）
layout/      ink-then-mountains.json：世界、机位和画风，逐帧
examples/web/  three.js 版本的世界
tools/       defringe, fix_remnants, giant_night2, giant_styles, cloudsea_tex, export_layout
docs/        README 用图
```

## 署名

- 导演：DK。
- 画：[Flowith](https://flowith.io/?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=credits-zh) 上的 Nano Banana 3。配乐：Flowith 上的 Seed Audio 1.5。
- 代码：AI 编程 Agent 按导演的意见写成，在 Flowith 画布上和一台 Mac 上。渲染：Blender 5.3，Cycles。

## 协议

代码和原创素材（画和场景布局）采用 [MIT 协议](LICENSE)。配乐（`music/score.wav`）不在 MIT 范围内，放在这里是为了
能按发布版原样重建影片。水印和片尾卡里的 Flowith 名称和 logo 是 Flowith 的商标。详见 [NOTICE](NOTICE)。

在 [Flowith](https://flowith.io/?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=footer-zh) 上做成。
