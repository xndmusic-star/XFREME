# XFREME — 19" Pro-Audio Rack & Frame Modeler

**XFREME** is an open-source interactive modeling and layout planning tool for **19-inch (EIA-310-D)** frames, panels, and racks used in live sound, RF coordination, and studio audio systems.

## Overview
Designing custom 19-inch rack frames and touring cases requires precise alignment of rack units (`1U` = `44.45 mm`), chassis depths, rear connector panels, and total weight distribution. XFREME provides a browser-based visual modeler and structured JSON export to validate rack layouts before physical assembly.

## Key Features
- **EIA-310-D Standard Geometry:** Accurate `482.6 mm` (`19 in`) width and `44.45 mm` (`1U`) vertical pitch modeling.
- **Interactive Rack Builder (`index.html`):** Configure `2U` to `6U` frames, add pro-audio presets (wireless receivers, IEM transmitters, antenna combiners, stageboxes, power conditioners, custom connector panels), and prevent slot collisions.
- **Load & Depth Telemetry:** Real-time calculation of total rack weight (`kg`), occupied rack units (`U`), and maximum chassis depth (`mm`).
- **JSON Layout Export:** Export validated rack configurations for documentation and repeatable stage/studio builds.

## Project Structure
```text
XFREME/
├── index.html   # Interactive 19-inch rack frame builder & visualizer
└── README.md    # Technical documentation