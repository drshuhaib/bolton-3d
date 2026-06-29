<div align="center">

# Bolton 3D — STL Tooth-Size Analysis

**Measure Bolton tooth-size discrepancy directly on a 3D model. Click the mesial and distal contact points; the ratios compute themselves.**

![Field](https://img.shields.io/badge/Orthodontics-14B8A6?style=flat-square)
![3D](https://img.shields.io/badge/STL_·_Three.js-0A1F3D?style=flat-square)
![Single--file](https://img.shields.io/badge/Single--file-0A1F3D?style=flat-square)
![Privacy](https://img.shields.io/badge/Models_never_leave_your_browser-0A1F3D?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square)

</div>

---

Load an upper and lower arch as STL files, click the mesial then distal contact point of each tooth on the 3D model, and the **overall (12/12)** and **anterior (6/6)** Bolton ratios are calculated live — with the normal comparison and the location and amount of any tooth-material discrepancy in millimetres.

Because STL models are already in millimetres, the straight-line distance between two clicked points *is* the mesiodistal width — the same thing a caliper measures, with no calibration step.

### Why

Bolton analysis is run constantly in orthodontic diagnosis. Measuring each tooth with a caliper and tallying the ratios by hand is slow and error-prone. This does the measuring and the arithmetic in one place, on the digital model you already have.

### Features

- **Click-to-measure on the 3D model** — pick mesial then distal contact point; markers stay pinned to the teeth as you rotate
- **Free trackball rotation** — drag to tumble in any direction, scroll to zoom, shift-drag to pan, or use the on-screen arrow pads
- **Live Bolton ratios** — overall and anterior, updated as you measure
- **Discrepancy localisation** — names the arch carrying the excess and the amount in millimetres
- **Per-arch tooth list** with running widths and a clear measure/clear workflow
- **Runs entirely in the browser** — STL models are read locally and never uploaded

### Use it

Open `index.html` in a modern desktop browser (Chrome, Edge, Firefox). Load your upper and lower STLs with the buttons at the top, pick a tooth from the list, and click its mesial and distal contact points. Switch arches with the Maxillary / Mandibular tabs.

> Tip: rotate to a clear occlusal view before clicking, and verify a few widths against a caliper the first time to calibrate your point-picking.

### Method

| Ratio | Formula | Normal mean |
|---|---|---|
| Overall | (Σ mandibular 12 ÷ Σ maxillary 12) × 100 | 91.3% (SD 1.91) |
| Anterior | (Σ mandibular 6 ÷ Σ maxillary 6) × 100 | 77.2% (SD 1.65) |

A ratio above the mean indicates relative mandibular tooth-material excess; below it indicates relative maxillary excess. The excess in millimetres is the actual arch sum minus the sum required to meet the normal ratio.

> Reference: Bolton WA. *The clinical application of a tooth-size analysis.* Angle Orthod. 1958;28(3):113–130.

### Built with

Plain HTML, CSS, and JavaScript with [Three.js](https://threejs.org) for 3D rendering. No build step, no dependencies to install, no backend.

### Disclaimer

For clinical planning support only. Always verify measurements before making treatment decisions. This tool does not store, transmit, or process patient data; STL models are read in the browser and never leave the device.

---

<div align="center">

Built by **Dr. Shuhaibu Misfar** · [Digital Dentistry Pioneers](https://synergystrat.com/about-us/)

</div>
