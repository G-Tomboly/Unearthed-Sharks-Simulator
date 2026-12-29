# Unearthed Sharks Simulator

A visual trajectory planning and simulation tool for FIRST LEGO League teams. It helps students understand how straight movements and rotations affect a robot's position on the field before testing on a physical robot.

## Features

- Plot robot trajectories on a field image using centimeter coordinates.
- Define linear motion and angular motion with speed.
- Animate a planned route and inspect position and heading.
- Measure points on the field with a separate interactive tool.

## Getting started

The project requires Python, Tkinter (included with many desktop Python installations), Pillow, and a graphical desktop environment.

```bash
git clone https://github.com/G-Tomboly/Unearthed-Sharks-Simulator.git
cd Unearthed-Sharks-Simulator
python -m pip install Pillow
python track.py
```

Keep `estrategia_sem_caminho.png` in the working directory; it is used by both Python scripts. On Linux, install your distribution's Python Tk package if Tkinter is missing.

To open the coordinate measurement tool instead:

```bash
python measure.py
```

## Define a trajectory

In [track.py](track.py), edit the `movimentos` list near the top:

```python
movimentos = [
    ("giro", 90, 90),
    ("reto", 20, 50),
]
```

| Movement | Value | Speed |
| --- | --- | --- |
| `giro` | Degrees, positive clockwise | Degrees per second |
| `reto` | Distance in centimeters | Centimeters per second |

The initial position and field dimensions are configurable near the movement definitions. In `measure.py`, clicking the field adds points; R/B/Y/G/P switches the drawing color, E clears points and Esc closes the tool.

## Project files

- [track.py](track.py) — route animation and planning interface.
- [measure.py](measure.py) — coordinate measurement and drawing.
- `estrategia_sem_caminho.png` — field background.

This is a simplified geometry-based tool: it does not model wheel slip, collisions, drivetrain inertia or sensor error. Validate every planned route on the physical robot.

Developed for robotics education by the Sharks team.
