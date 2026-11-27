# Pen Plotter Simulator

A lightweight, browser-based simulator for previewing how an SVG design may be drawn by a pen plotter. Load an SVG, configure the paper bed and pen settings, then play the simulated drawing sequence to inspect drawing time, travel movement, and pen lifts before sending artwork to a machine.

![Pen Plotter Simulator preview](assets/preview.png)

## Features

- **Load SVG artwork** using the file picker or drag and drop.
- **Sample design** button to try the simulator without preparing an SVG first.
- **Paper bed presets** for A4 and A3 in landscape and portrait, plus custom dimensions in millimetres.
- **Placement controls** for source resolution, scale, X/Y offsets, vertical flipping, fitting to the bed, and centering.
- **Pen settings** for pen width, pen colour, SVG stroke colours, and outlining unstroked shapes.
- **Machine timing estimates** using configurable drawing speed, travel speed, and pen up/down delay.
- **Playback controls** with pause, reset, timeline scrubbing, and speed multipliers from 1× to 500×.
- **Visual diagnostics** for the full planned drawing, pen-up travel, grid, plotter head position, and designs extending beyond the bed.
- **Canvas navigation** with scroll-to-zoom and drag-to-pan.
- **Light and dark themes**, with a responsive layout for smaller screens.

## Getting started

No build tools, package installation, or server-side code are required.

1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser.
3. Select **Load SVG…** or drag an `.svg` file onto the canvas.
4. Choose the paper size and adjust scale or placement. Use **Fit to bed** to scale the design within the paper area.
5. Set the pen and machine timing values to reflect your setup.
6. Press **Play** to watch the simulated plot.

You can also click **Sample** to load a built-in demonstration drawing.

## Controls at a glance

| Section | Controls |
| --- | --- |
| Bed | A4/A3 presets, custom width and height, Flip Y |
| Placement | Source resolution, scale, X/Y offset, Fit to bed, Center, Reset |
| Pen | Pen width and colour, SVG stroke colours, outline unstroked shapes |
| Machine timing | Draw speed, travel speed, pen up/down delay |
| View | Full-plan ghost, pen-up travel, grid, reset view |
| Playback | Play/Pause, restart, playback speed, timeline slider |

## SVG support and current limitations

The simulator samples geometry from common SVG elements: `path`, `line`, `polyline`, `polygon`, `rect`, `circle`, and `ellipse`.

A few implementation details are important when interpreting the preview:

- Drawing order follows the order of elements in the SVG; paths are **not automatically reordered** to optimize travel.
- The preview simulates outlines. SVG stroke width is ignored; the configured pen width is used for the simulated pen display.
- SVG `<use>` instances are not simulated. Expand or ungroup them in your vector editor before loading the file.
- Unstroked shapes can optionally be outlined.
- The time shown is an estimate based on the configured draw speed, travel speed, and pen-lift delay. Actual machine time can vary with firmware, acceleration, motion planning, and hardware settings.
- Use **Source resolution** when the SVG does not include physical dimensions or when its apparent size needs adjustment. The automatic mode uses SVG dimensions when available and otherwise assumes 96 PPI.

This is a visual planning aid, not a machine controller. It does not connect to a plotter or send G-code.

## Privacy

The app runs locally in your browser. The SVG is read in the page for rendering and simulation; this project does not include an upload service or backend.

## Project structure

```text
pen-plotter-simulator/
├── index.html
├── README.md
└── assets/
    └── preview.png
```

## License

No license has been specified yet. Unless a license is added to this repository, the source remains subject to the author's copyright and is not automatically open source for reuse or redistribution.
