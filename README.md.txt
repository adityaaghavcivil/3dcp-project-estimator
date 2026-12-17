# 3DCP Project Estimator

A lightweight, single-file web calculator for **3D Concrete Printing (3DCP)** operations. It estimates total print time, fresh concrete mass/volume, required pump flow rate, pan-mixer batch count, and approximate material cost—all in the browser.

**Live Demo:** `https://adityaaghavcivil.github.io/3dcp-project-estimator/`

## Key Features
- **3 Geometry Input Modes:**
  - **Toolpath Length:** Direct extrusion length input + drag-and-drop **`.gcode` / `.nc` parser**.
  - **Wall Footprint (CAD):** Hollow-wall aware calculation (single-shell, double-shell, or double-shell + infill bracing).
  - **Structure Volume (Revit):** Converts gross wall envelope volume to net printable shell concrete based on wall thickness and shell count.
- **Process & Bead Controls:** Supports `mm/min` print/travel speeds and toggles between **Rectangular** and **Stadium/Oval** bead cross-sections.
- **Site & Mix Telemetry:** Accounts for wastage/hose-priming buffer, non-print travel overhead, layer cooling dwell time, mixer batch capacity, open-time alerts, and ₹/m³ cost estimation.
- **Zero Dependencies:** Single `index.html` file. Works offline and deploys directly on GitHub Pages.

## How to Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

## Tech Stack
- HTML5, CSS3 (Responsive Grid, Industrial Dark UI), Vanilla JavaScript
