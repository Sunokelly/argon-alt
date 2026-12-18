# Argon Alt — a two-variant osu!lazer skin

An Argon-inspired layout rearranged around one centre axis: the health bar, the
song progress and the aim error meter share the top of the screen, the accuracy
and PP counters sit on that same axis on either side, and the key counter is
pulled out of the corner into a short set of beams.

Two variants ship together. They are the same skin in two layouts, and they are
aimed at two different play styles:

| file | what it is | made for |
| --- | --- | --- |
| `Argon-Alt-aim-v2.0.osk` | circles with an inner ring, thicker follow points, score bar panel | **HR / aim** — bigger, denser circles, easier to read at speed |
| `Argon-Alt-flow-v2.0.osk` | no inner ring, thinner follow points, no score bar | **read / HD** — cleaner, quieter playfield |

Both belong to the **Argon Alt** skin family — one design, two layouts.
Version 2.0. The earlier v1.0 packages are kept in the repository.

## Screenshots

All four are 1920×1080 stills from the v2.0 recordings.

| Song select | Spinner |
| --- | --- |
| ![Song select screen](screenshots/song-select.png) | ![Spinner with the curved meter](screenshots/spinner.png) |
| **aim** gameplay | **flow** gameplay |
| ![Aim variant gameplay](screenshots/aim.png) | ![Flow variant gameplay](screenshots/flow.png) |

## Highlights

**A seven-segment style font, drawn to look like Argon.**
Every number you see during play — score, combo, accuracy, the spinner's RPM —
is built from the classic 32-segment rounded frame, then given the Argon look:
a thin lit outline, a dimmed ghost frame inside it, and a soft blue glow that
only shows where it should. Because it is generated from geometry rather than
hand-drawn pixels, it stays crisp at any size and the @2x versions line up
exactly with the 1x ones.

**The aim error meter fused with the song progress.**
The error meter and the progress bar are laid out as one instrument at the top
of the screen instead of living in two corners. The progress bar runs through
the centre, the error meter sits directly under it on the same axis, and they
read as a single gauge: where you are in the song, and how far off your aim is,
without moving your eyes. As far as we can tell nobody has put these two
together before — the aim error meter only appeared in lazer, long after the
skin format was designed, so no stable-era skin could have done it.

## Install

1. Download the `.osk` you want.
2. Drag it onto the osu!lazer window, or drop it into `%APPDATA%\osu\`
   (`~/.local/share/osu` on Linux/macOS) and let lazer import it.
3. Pick the variant you imported in Settings → Skin.

Both packages contain an `extra/` folder used as a variant library. It is
organised by type and version (`followpoint-v1` … `followpoint-v4`, cursor and
hit-circle sets for both variants, and old spinner designs including the energy
slot and ticked versions). osu! does not read subfolders, so nothing in `extra/`
is active — copy files from a folder into the skin root to try that version.
See `extra/README.txt` inside either package for the full list.

## What changed from a plain Argon-style layout

- hit circles: 32-segment geometry with a dim "ghost" inner frame
- slider ball and follow circle rebuilt with a soft inner fade
- approach circle is one crisp white ring, no outer glow
- hit judgements recoloured (light blue 100, warm yellow 50, pink miss) with the
  glow dialled back
- follow points: 61-frame animation, one cycle per ~1 s
- reverse arrow redrawn (arc + chevron with a blue inner glow)
- every spinner element recoloured to `#7ED7FD`, CLEAR redrawn in Bahnschrift Light
- HUD layout rebuilt from scratch (`MainHUDComponents.json`), both variants

## Credits

Artwork, digits, HUD json, cursors, follow points, slider ball, reverse arrow,
approach circle, judgement colours and the spinner art were made for this skin.
A handful of sound files and invisible 1x1 placeholder images are inherited from
earlier skins — see [CREDITS.md](CREDITS.md) for the exact list.

## Preview

A 1080p60 demo is attached to the v1.0 release: eight takes of the same replay
under both early variants, wiped together so the skin changes mid-song.

---

# 中文说明

两个版本一起发布，同一套皮肤两种版式，面向两种打法：

- `Argon-Alt-aim-v2.0.osk`：带内环、跟随点更粗、带 score bar 面板 —— **偏 HR / aim**
- `Argon-Alt-flow-v2.0.osk`：无内环、跟随点更细、不带 score bar —— **偏 read / HD**

版本 2.0；旧的 v1.0 包也还留在仓库里。四张 1920×1080 预览图都在 `screenshots/`
里：选歌页、aim、flow 和 spinner，截自 v2.0 的 1080p60 录像。

## 两个主要亮点

**七段数码管样式的 Argon 风格字体。** 谱面里所有数字（分数、连击、准确率、转盘
RPM）都是 32 段圆角框画出来的，外面一圈细亮边，里面一层压暗的幽灵框，再加一层只在
该亮的地方亮的淡蓝光。它是几何生成的，不是手画像素，所以在任何尺寸都是清的，@2x
和 1x 也能完全对齐。

**和歌曲进度融合在一起的 aim error meter。** 误差条和进度条被排成一件仪器放在屏幕
正上方，而不是各占一个角：进度条走中间，误差条在同一轴线上压在它下面，一眼能看到
「歌走到哪」和「aim 偏多少」。按我们查到的资料，aim error meter 是 lazer 后期才加
的 HUD 组件，稳定版皮肤体系里没有它，所以老皮肤不可能这么做过。

安装：把 `.osk` 拖进 osu!lazer 导入，然后在 设置 → 皮肤 里选刚导入的那一版。

包内 `extra/` 是素材库，按种类和版本分了文件夹（`followpoint-v1`～`v4`、两版的
光标和判定圈、以及旧版能量槽和带刻度的 spinner 等）。osu 不读子目录，所以不会
生效；想试哪一版，把对应文件夹里的同名文件复制回皮肤根目录就行，完整清单见包内
`extra/README.txt`。
