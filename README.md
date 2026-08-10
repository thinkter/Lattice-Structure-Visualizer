# Lattice Structure Visualizer

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OpenGL](https://img.shields.io/badge/rendering-PyOpenGL-5586A4?logo=opengl&logoColor=white)
![Pygame](https://img.shields.io/badge/UI-Pygame-2C2D72)

An interactive 3D visualizer for face-centred cubic (FCC) and body-centred cubic (BCC) crystal lattices.

</div>

Built as a Grade 12 CBSE computer science project, the application combines Pygame input/UI, PyOpenGL rendering, and CSV/text-backed radius settings.

```mermaid
flowchart LR
  UI["Lattice picker"] --> FCC["FCC renderer"]
  UI --> BCC["BCC renderer"]
  DATA["Radius and CSV data"] --> FCC
  DATA --> BCC
  FCC --> GL["Interactive OpenGL scene"]
  BCC --> GL
```

## Features

- Switch between FCC and BCC lattice visualizations.
- Rotate and move through the 3D scene from the keyboard.
- Adjust the rendered atom radius.
- Persist simple settings and output through text/CSV helpers.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install pygame pygame_gui PyOpenGL PyOpenGL_accelerate
```

## Run

Launch a renderer directly:

```bash
python FCC.py
# or
python BCC.py
```

`ui.py` contains the project launcher UI, but it expects a `data/themes/theme_1.json` theme file that is not currently checked in. Run the FCC/BCC entry points directly unless that asset is restored.

## Controls

- `W` / `S` and arrow keys move or rotate the scene.
- `P` pauses the renderer.
- `Esc` or `Enter` exits the current visualization.

See the source for the complete key mapping and radius controls.
