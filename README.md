# Open山水 · OpenShanshui

**English** · [中文](README.zh-CN.md)

<a href="https://github.com/flowith-ai/OpenShanshui/releases/download/v1/ink-then-mountains-en.mp4"><img src="docs/hero.webp" width="960" alt="Moments from Ink, Then Mountains: a drop of ink bursts into ink-wash peaks over a sea of cloud, the lens flies between blue-green mountains, a colossus rises, and night comes down with a moon"></a>

<a href="https://flowith.io/community/ink-then-mountains-570-painted-peaks-coded-in-bl?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=hero-button"><img src="docs/btn-remix.svg" height="48" alt="Remix on Flowith"></a>&nbsp;
<a href="https://flowith-ai.github.io/OpenShanshui/examples/web/"><img src="docs/btn-fly.svg" height="48" alt="Fly it in your browser"></a>&nbsp;
<a href="#quick-start"><img src="docs/btn-run.svg" height="48" alt="Run it yourself"></a>

**Ink becomes a 10 km world.** OpenShanshui is an open-source kit for making Chinese ink-landscape (山水, *shanshui*)
films, scenes and worlds in code. It comes with everything behind *Ink, Then Mountains* (墨落成山), a 26-second
2.39:1 short in which 570 painted peaks stand in a real 3D world and the camera flies about 10 km through them toward a
4.8 km colossus, while ink, blue-green, splashed colour and night spread through the world like ink soaking into silk.

**No AI video model made a single frame.** The mountains are Nano Banana 3 paintings. Blender Python builds the world
and path-traces it in Cycles, and Python composites the ink bursts, the silk weave and the night grade. Nobody opened
Blender's interface: every shot is a script. It cost under $45 in Flowith credits, trial rounds included.

Everything is here: the scene script, the compositor, every painting in four styles, the score, the tools that cleaned
the cut-outs, the whole world exported as JSON, and a three.js version you can fly through in your browser.

Full film: [English](https://github.com/flowith-ai/OpenShanshui/releases/download/v1/ink-then-mountains-en.mp4) ·
[Chinese end card](https://github.com/flowith-ai/OpenShanshui/releases/download/v1/ink-then-mountains-zh.mp4)
(MP4, 2560×1072, 24 fps, 30 s with the end card, 123 MB) · [In the Flowith community](https://flowith.io/community/ink-then-mountains-570-painted-peaks-coded-in-bl?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=intro)

| | |
|---|---|
| ![1.0 s: ink-wash peaks bursting out of a sea of cloud](docs/stills/still-1.0s.jpg) | ![9.5 s: blue-green mountains over the cloud sea](docs/stills/still-9.5s.jpg) |
| ![19.0 s: azurite and malachite pigment soaking into the colossus](docs/stills/still-19.0s.jpg) | ![23.5 s: night, the moon and an old pine](docs/stills/still-23.5s.jpg) |

## What you can build with it

- **Your own shanshui film.** Paint a new sheet of mountains (Nano Banana 3 or your own brush), cut it into peaks, run
  the cleaning tools, and the same world, flight and styles render with your paintings.
- **A music video or stage visual.** Every event sits on a beat of the score. Put in your track, move the beats
  (`T1`, `T2`, `T3`, the bursts in `comp.py`) and the styles spread on your music.
- **A browser game or an interactive page.** [`examples/web/`](examples/web/) is the same world in three.js, in one
  HTML file: the film's camera synced to the score, free flight with W A S D, and the four styles spreading in real
  time. Start your game from there. [Try it](https://flowith-ai.github.io/OpenShanshui/examples/web/).
- **A scene in Godot, Unity or Unreal.** [`layout/ink-then-mountains.json`](layout/) has every peak (position, size,
  paintings, when it rises), the camera for every frame, and how far each style has spread at every frame. Engine code
  for these is not included; the three.js example shows how to read the file.
- **Wallpapers, posters, key art.** Render any single frame of the flight, at the width you need.
- **A library of painted mountains.** 16 transparent peaks and a colossus, each in four styles (ink, blue-green,
  splashed colour, night) with smaller copies, plus clouds, a pine, a seal, a moon and a night sky. MIT licensed.
- **A remix without installing anything.** [Remix on Flowith](https://flowith.io/community/ink-then-mountains-570-painted-peaks-coded-in-bl?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=build-list)
  copies the whole project into a canvas. Ask the canvas's coding agent for a new flight, new paintings or a new score,
  and render it there.

<a href="https://flowith-ai.github.io/OpenShanshui/examples/web/"><img src="docs/web-demo.jpg" width="720" alt="The three.js version at 24.5 s: the colossus at night under the moon, with a timeline and a free-flight button"></a>

## How it works

```
 Nano Banana 3      the paintings: 16 peaks and a colossus, each in 4 styles; clouds, pine, seal, moon, night sky
      │             tools/defringe.py, tools/fix_remnants.py  ──► clean cut-outs, no white edge on a dark sky
      ▼
 Blender 5.3        flight.py: 570 upright painted cards in a 3D world over a sea of cloud, a 10 km camera path,
 (Python, Cycles)   the four styles spreading from points in 3D space  ──► frames/ (path-traced)
      ▼
 Python             comp.py: the ink drop, the ink and pigment bursts, the pine, the seal, silk weave, night grade
      │             endcard.py: watermark and end card
      ▼
 ffmpeg             + music/score.wav  ──► out/film.mp4, out/film-endcard.mp4
```

- **Paintings standing in 3D.** Each peak is a flat card that turns to face the lens, so from every angle it is still a
  painting, and the parallax between near and far peaks is real. Their feet melt into a 3D sea of cloud, and distant
  peaks fade toward the colour of the silk, as in a real shanshui scroll.
- **Styles that spread, not cut.** Each style starts from a point in the world and spreads outward with a ragged edge:
  blue-green from the path at 5.8 s, splashed colour from the colossus at 18.75 s, and night pouring down from its summit
  from 19.45 s. Every material reads how far each front has come at that spot.
- **On the beat.** The drop, the peak breaking the cloud at 3.1 s, the colossus at 11.9 s, the ink burst at 17.19 s, the
  pigment at 18.75 s and the seal at 23.95 s all land on beats of the score.
- **One frame at a time.** `flight.py` renders any frame on its own, so renders resume, split across machines, and a
  fix can be re-rendered for just the seconds it touches.

## Quick start

```bash
git clone https://github.com/flowith-ai/OpenShanshui.git && cd OpenShanshui    # about 170 MB

# 1. Fly through the world in your browser (no install)
python3 -m http.server 8000       # then open http://localhost:8000/examples/web/

# 2. Render the film (zsh; Blender 5.3 on PATH; Python 3 with numpy, opencv-python, pillow; ffmpeg)
./render.sh 960 24 METAL          # a preview: about 1 s a frame on an Apple M4 Pro
./render.sh 2560 64 OPTIX         # release resolution on a supported NVIDIA GPU
# On Apple silicon, use ./render.sh 2560 64 METAL instead.

# 3. One frame, or the world as JSON
VER=A blender -b -P flight.py -- peaks frames 960 24 300 METAL
VER=A blender -b -P tools/export_layout.py -- layout.json
```

On macOS, `blender` is `/Applications/Blender.app/Contents/MacOS/Blender`. `render.sh` takes
`[width] [samples] [METAL|OPTIX|CUDA|CPU] [first frame] [last frame]` and writes `frames/`, `out/film.mp4` and
`out/film-endcard.mp4`. Rerun the same command to resume an interrupted render. A custom frame range only limits
the Blender step; the compositor still needs the complete frame sequence (3–623). To render
just one frame without assembling the film, use the direct Blender command above. The end card uses macOS's
PingFang; elsewhere set `FONT` to any `.ttf` or `.ttc` you may use.

## Make your own

| Knob | Where |
|---|---|
| The flight | `flight.py`: `v` (the lens's speed, keyed to the score), `pz` (its height), `CURVE` and `SWERVE` (its line), `LT` (the lens). Peaks are placed along the path, so change the path and they follow. |
| The four styles | `T1, T2, T3` in `flight.py`, `ORG` (where each starts spreading), `bloomR()` (how fast), `PAL` (the colours each style washes toward). |
| The mountains | `peaks/<peak>_<ink\|qinglu\|pocai\|night>_L1.png` (with L2/L4/L8 smaller copies) and the colossus `zgiant_*`. Paint a sheet with a transparent background, cut it into peaks, then run `tools/defringe.py` and `tools/fix_remnants.py`. |
| The colossus | `GH` in `flight.py` (4,800 m); its night and splashed-colour versions come from its blue-green painting via `tools/giant_night2.py` and `tools/giant_styles.py`. |
| The night | `nb3/nightsky2.png`, `nb3/cloudsea_night*.png` (a painted cloud sea made seamless by `tools/cloudsea_tex.py`), `moon.png`. |
| The bursts and the ending | `comp.py`: `climax()`, `pine_in()`, `ending()`, `night_grade()`. |
| The end card | `endcard.json` (its two lines) and `endcard.py`. |
| The score | `music/score.wav`. Move a beat, move the event with it. |

## Layout

```
flight.py, comp.py, endcard.py, render.sh   the film: scene, compositor, end card, one-command render
peaks/       16 painted peaks + the colossus, 4 styles each, 4 sizes (L1 full, L2/L4/L8 smaller)
clouds/      cloud billows; nb3/ pigment, pine, seal, night sky, night cloud sea (+ nb3/source/, the original sheets)
moon.png, drop.png, splash.png, assets/silk.png
music/       score.wav (see NOTICE)
layout/      ink-then-mountains.json: the world, the camera and the styles, frame by frame
examples/web/  the world in three.js
tools/       defringe, fix_remnants, giant_night2, giant_styles, cloudsea_tex, export_layout
docs/        README images
```

## Credits

- Directed by DK.
- Paintings: Nano Banana 3 on [Flowith](https://flowith.io/?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=credits).
  Score: Seed Audio 1.5 on Flowith.
- Code: written by an AI coding agent from the director's notes, on a Flowith canvas and on a Mac. Rendering: Blender 5.3, Cycles.

## Licence

The code and the original assets (the paintings and the scene layout) are under the [MIT licence](LICENSE). The score
(`music/score.wav`) is not; it is included so the film can be rebuilt as released. The Flowith name and logo used by the
watermark and the end card are trademarks of Flowith. See [NOTICE](NOTICE).

Made on [Flowith](https://flowith.io/?utm_source=github&utm_medium=readme&utm_campaign=openshanshui&utm_content=footer).
