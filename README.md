# Argon Alt — a two-variant osu!lazer skin

An Argon-inspired layout with a different arrangement: the health bar, song
progress and aim error meter share one centred axis at the top, the accuracy and
PP counters sit on that same axis either side, and the key counter is moved out
of the corner into a short set of beams.

Two variants ship together, they differ in exactly one place: **the inner ring
on hit circles**.

| file | what it is |
| --- | --- |
| `Argon-Alt-flow-v1.0.osk` | no inner ring — cleaner circles, thinner follow points, no score bar |
| `Argon-Alt-aim-v1.0.osk` | inner ring on circles, thicker follow points, score bar panel included |

Both are named **Argon Alt** in-game (that is intentional — they are one skin in
two layouts). Version 1.0.

## Install

1. Download the `.osk` you want.
2. Drag it onto the osu!lazer window, or drop it into `~/.local/share/osu` /
   `%APPDATA%\osu\` and let lazer import it.
3. Pick **Argon Alt** in Settings → Skin.

Both packages also contain an `extra/` folder with the files that make the two
variants different. osu! does not read subfolders, so nothing in `extra/` is
active — it is there so you can copy a cursor, a follow point set or a sound out
of the other variant and drop it into the skin root if you want to mix.

## What changed from vanilla Argon-style layouts

- hit circles: 32-segment geometry with a dim "ghost" inner frame
- slider ball and follow circle rebuilt with a soft inner fade
- approach circle is a single crisp white ring, no outer glow
- hit judgements recoloured (light blue 100, warm yellow 50, pink miss) with the
  glow dialled back
- follow points: 61-frame animation, kept at one cycle per ~1 s
- reverse arrow redrawn (arc + chevron with a blue inner glow)
- all spinner elements recoloured to #7ED7FD, CLEAR redrawn in Bahnschrift Light
- HUD layout rebuilt (`MainHUDComponents.json`), both variants

## Credits / assets

Layout, digits, spinner art, cursors, follow points, slider ball, reverse arrow,
approach circle, hit judgements and the HUD json are original work for this skin.

The packages still contain a few sound files and a couple of interface images
inherited from earlier skins; those are listed in `CREDITS.md`. If you are the
author of one of them and want it removed or credited differently, open an issue.

## Preview

A 1080p60 demo is attached to the latest release: eight takes of the same replay
under both variants, wiped together so the skin changes mid-song.

---

# 中文说明

两个版本一起发布，唯一差别是**打击圈有没有内环**：

- `Argon-Alt-flow-v1.0.osk`：无内环，跟随点更细，不带 score bar
- `Argon-Alt-aim-v1.0.osk`：带内环，跟随点更粗，带 score bar 面板

安装：把 `.osk` 拖进 osu!lazer 窗口导入，然后在 设置 → 皮肤 里选 **Argon Alt**。

包内的 `extra/` 是两版不同的那部分文件，osu 不读子目录，所以它不会生效；想把
另一版的光标、跟随点或音效混进来，把对应文件复制到皮肤根目录即可。
