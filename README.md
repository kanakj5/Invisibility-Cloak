# Invisibility Cloak

A real-time webcam effect that makes a solid-colored cloth disappear by replacing it with a saved view of the room. Built with Python, OpenCV, and NumPy. No model training, cloud services, or downloaded model weights are required.


## Requirements

- Python 3.12
- A webcam
- A plain, matte, strongly saturated cloth (red in this version)
- A fixed camera position and steady, even lighting
- A room and outfit without other objects matching the cloth's color

## Installation

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

**Windows (Command Prompt)**

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

> In VS Code, select the `.venv` interpreter with `Ctrl+Shift+P` > **Python: Select Interpreter**.

## Usage

```bash
python invisibility_cloak.py
```

1. A seven-second countdown starts. Leave the camera's view **and take the cloth with you**.
2. Stay out while **KEEP ROOM EMPTY** is shown. The app captures 20 background frames and combines them with a pixel-wise median.
3. When **READY** appears, return and hold up the cloth.

Keep the camera still. Each launch captures a fresh background; nothing is saved or uploaded.

### Controls

Click the preview window before using keyboard shortcuts.

| Key | Action |
| --- | --- |
| `B` | Recapture the background |
| `M` | Show or hide the detection mask |
| `Q` / `Esc` | Quit |

### Command-line options

```bash
python invisibility_cloak.py --camera 1
python invisibility_cloak.py --countdown 10 --samples 30
python invisibility_cloak.py --width 640 --height 480
python invisibility_cloak.py --no-mirror
python invisibility_cloak.py --help
```

## How it works

1. **Capture:** OpenCV reads webcam frames and mirrors the preview.
2. **Background:** NumPy takes the median of several empty-room frames to reduce noise.
3. **Detection:** frames are converted to HSV and pixels in the cloth's color range are selected.
4. **Cleanup:** morphological opening removes speckles, closing fills small gaps, and a Gaussian blur softens the mask edge.
5. **Compositing:** the mask blends the saved background into the cloth area.

In the mask preview, white means replacement and black means the original camera image.

## Changing the cloth color

The color range lives in `cloth_alpha()` in `invisibility_cloak.py`. OpenCV hue runs from 0 to 179.

**Yellow (change the Hue)**

```python
mask = cv2.inRange(hsv, (22, 120, 80), (35, 255, 255))
```

**Red** (Default in this version)

```python
mask = cv2.bitwise_or(cv2.inRange(hsv, (0, 200, 25), (3, 255, 255)),
                      cv2.inRange(hsv, (175, 200, 25), (179, 255, 255)))
```

If you change the color, also update the test rectangle in `self_test()` (BGR order; yellow is `(0, 220, 220)`, red is `(0, 0, 220)`) and any color checks in `tests/`.

Press `M` while running and adjust the numbers until only the cloth is white.

## Troubleshooting

- **Cloth doesn't disappear:** make sure the chip says **READY**. If the cloth was in view during capture, press `B` and step fully out of frame with it.
- **Camera unavailable:** close other camera apps (Zoom, Teams), try `--camera 1`, and check camera permissions (Windows: Settings > Privacy & security > Camera; macOS: System Settings > Privacy & Security > Camera).
- **Parts of the cloth stay visible:** use more even lighting and a more saturated fabric, or loosen the HSV range.
- **Other objects disappear:** detection is color-based, not fabric recognition. Remove similarly colored objects or tighten the HSV range.
- **Background looks misaligned:** keep the camera fixed and recapture with `B` after moving it.
- **A frozen person appears inside the cloth:** recapture with the room completely empty.

## Tests

These checks do not open a camera:

```bash
python invisibility_cloak.py --self-test
python -m unittest discover -s tests -v
```

## Project files

- `invisibility_cloak.py`: the complete live app
- `requirements.txt`: runtime dependencies

## Limitations

The app provides a live preview only; use screen recording to record it. The saved background cannot follow changes to objects hidden behind the cloth.
