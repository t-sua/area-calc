# Floor Plan Measurement Tool

A single-file browser app for measuring distances and areas in floor plan images. Load any image, calibrate the scale against a known measurement, then click to measure.

## Features

- **Calibrate** — click two points and enter the real-world distance to set the scale
- **Measure Distance** — click two points; live label shows the distance as you move
- **Measure Area** — click corner points, double-click to close the polygon; area shown in sq ft
- **ft/in Calculator** — add or subtract two measurements in feet and inches
- Zoom (scroll wheel) and pan (right-click drag) for precision work
- Measurements display in feet and inches rounded to the nearest ¼"

## Usage

Open `index.html` in any modern browser — no install or build step needed.

1. Click **Load Image** and pick a floor plan (JPG, PNG, WEBP, BMP, GIF)
2. Click **Calibrate**, click two points on a feature with a known length, enter that length
3. Use **Measure Distance** or **Measure Area** to take measurements
4. Press `Esc` to cancel the current action, `R` to reset the view
