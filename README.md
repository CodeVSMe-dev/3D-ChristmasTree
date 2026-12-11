# 🎄 3D Christmas Tree in Python

A 3D **point-cloud Christmas tree** that builds itself step by step, then lets you orbit around it with the mouse.
Written in pure Python with **NumPy** (math + software renderer) and **pygame** . No OpenGL, no 3D engine.

<img width="621" height="1064" alt="View recent photos" src="https://github.com/user-attachments/assets/d171ae23-ed2b-4661-ad4e-fb17e2dd15cf" />


## ✨ Features

- **Step-by-step build animation:** snow → tree → snowy ground → star → red & gold garlands → ornaments → hanging decorations → gifts → figures → twinkling lights
- **Decorations:** nutcrackers, candy canes, angels, bells, snowflakes, gingerbread men, mini stars
- **Ornaments:** big shaded balls in red, silver, gold and green
- **30+ gift boxes** with ribbons and bows, in different sizes and colors
- **Figures:** teddy bears, Santa, snowmen and penguins hiding between the gifts
- **360° mouse orbit** once the tree is decorated, with zoom; it starts rotating again by itself after 10 seconds of no input
- Starry sky and falling snow around the scene
- Resizable window, fullscreen (`F11`), DPI-aware on Windows

Requires Python 3.9+ and pygame 2.x.

## 🎮 Controls

| Input | Action |
|---|---|
| Left mouse + drag | Rotate 360° / tilt (after the tree is decorated) |
| Mouse wheel | Zoom |
| `SPACE` | Toggle auto-rotation |
| `R` | Replay the build animation |
| `F11` | Fullscreen |
| `ESC` | Quit |

## 🧠 How it works

- Every object (leaves, balls, gifts, figures...) is a cloud of 3D points sampled on its surface.
- Figures are assembled from simple primitives: ellipsoids, cones, cylinders, rings.
- Each frame: rotate points → perspective projection → depth sort → write pixels into a NumPy framebuffer → blit to pygame.
- The build animation gives each point a start time, and points "grow" from an anchor to their final position.
- Gifts get simple per-face lighting; ornaments get a highlight.

## 🛠 Tweak it

All the knobs are constants at the top of `ChristmasTree.py`:

| Constant | What it does |
|---|---|
| `SPEED` | Overall animation speed |
| `T_TREE`, `T_GIFT`, `T_FIG`... | When each stage starts (seconds) |
| `IDLE_RESUME` | Seconds before auto-rotation resumes |
| `DENS` | Point density of figures and decorations |

Slow on your machine? Lower `DENS` and the `n = 16000 - k * 1400` line (tree leaves). Want more detail? Raise them.
