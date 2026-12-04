<p align="center">
  <img src="docs/logo-mark.svg" width="96" height="96" alt="SpectraFree logo: three overlapping emission peaks">
</p>

<h1 align="center">SpectraFree</h1>

<p align="center"><strong>Open-source flow cytometry (FACS) analysis that runs in your web browser.</strong><br>
Gating, compensation, cell-cycle and TUNEL apoptosis analysis in a single HTML file. Your data never leaves your computer.</p>

<p align="center">
  <a href="LICENSE"><img alt="Licence: GPL v3" src="https://img.shields.io/badge/licence-GPL--3.0-6b33c4"></a>
  <img alt="No install, no build" src="https://img.shields.io/badge/install-none-1f9d6a">
  <img alt="Status: training and research use" src="https://img.shields.io/badge/status-training%20%26%20research-d99a12">
</p>

<p align="center">
  <a href="https://bezoon5.github.io/SpectraFree/"><img alt="Open SpectraFree in your browser" src="https://img.shields.io/badge/%E2%96%B6%20Open%20in%20your%20browser-6b33c4?style=for-the-badge"></a>
  &nbsp;
  <a href="https://bezoon5.github.io/SpectraFree/download.html"><img alt="Download SpectraFree" src="https://img.shields.io/badge/%E2%AC%87%20Download%20spectrafree.html-1f9d6a?style=for-the-badge"></a>
</p>

![SpectraFree showing an FSC/SSC dot plot with a lymphocyte gate and an FL1/FL2 plot with two gates](docs/screenshots/overview.png)

## Why SpectraFree

SpectaFree is an open source flow cytometry software. Open it, drop in FCS files, and analyse. It is built as a **training tool** first: it ships with synthetic example data, so new users can learn gating, compensation and cell-cycle analysis without needing access to an instrument.

SpectraFree was "vibe coded": it was designed and written in conversation with an AI assistant (Claude, by Anthropic), then tested with automated checks against synthetic data with known answers. Read [Validation](#validation) and [Limitations](#limitations) before you rely on it.

## Try it

- **[Open in your browser](https://bezoon5.github.io/SpectraFree/)**: runs straight away, nothing to install.
- **[Download spectrafree.html](https://bezoon5.github.io/SpectraFree/download.html)**: save the single file, then double-click it to use SpectraFree offline. You can also [download the whole project as a ZIP](https://github.com/Bezoon5/SpectraFree/archive/refs/heads/main.zip).

Online or offline with your own data. Export FCS files from your cytometer software (FCS 2.0, 3.0 or 3.1), then click **Open FCS files** or drag them onto the page. Files are read inside the browser. Nothing is uploaded anywhere.

## Features

### Plots and gating
- **Any number of plots** (up to 8), each a density dot plot or a histogram. **+ Add plot** opens a new plot on the selected gate's population.
- **Change channels from the axis**, as in desktop FACS software: right-click an axis title for every channel and the scale (Linear, Log, Biexponential).
- **Rectangle, polygon, quadrant and histogram range gates**, nested to any depth. Drawing a gate moves the next plot into that population.
- **Quadrant gates** split a plot into four populations (Q1 X− Y+, Q2 X+ Y+, Q3 X+ Y−, Q4 X− Y−) with one click. Drag the centre, either line, or anywhere inside to move the cross; the four quadrants always add up to the parent population.
- **Resize gates by their handles**: corners and sides for rectangles (they stay rectangular), corners for polygons, ends for ranges. Double-click a polygon edge to add a corner, or a corner to remove it.
- **Gates apply across samples** by channel name. Switch tubes with ‹ › or the arrow keys and every plot and percentage updates.
- **Population table** with events, % of parent, % of total, median, mean and CV. **Copy table** pastes straight into Excel.
- **Zoom and axis ranges**: drag with the Zoom tool or type exact limits; gates and counts are unaffected.
- **One-click gates**: right-click a plot for the main cell population (densest cluster) or singlets (area against height).
- **Your own channel names**: rename FL1-A to *CD45 RB545* from the axis menu or the **Channel names** table. Labels follow through to axes, tables, quadrant names and exports, while gates keep matching by channel.

![Three plots: an FSC/SSC plot with a selected lymphocyte gate showing resize handles, an FL1/FL2 plot, and an FL1 histogram with a FITC+ range gate](docs/screenshots/gating.png)

### Seeing your data
- **Histogram overlays**: draw other samples as coloured lines on any histogram, optionally normalised to mode.
- **Backgating**: highlight any population in colour on another plot, for example FL1+ cells on FSC/SSC.
- **Plot styles**: density (pseudocolour), contour, dots or greyscale.

![Plot A as a contour plot, Plot B with FL1+ cells backgated in orange, and a histogram overlaying three samples](docs/screenshots/styles-overlays.png)

![A quadrant gate on compensated FITC against PE data, shown on biexponential axes, with the percentage of each quadrant in the plot corners](docs/screenshots/quadrant.png)

### Compensation
- **Editable spillover matrix**, applied live to plots, gates and statistics. Compensated axes are labelled `Comp-`.
- **Auto-compensate**: one click finds the unstained tube and one single-stain tube per channel (by file name, or by brightness when the names give no clue), gates out debris and saturated events automatically, and calculates the matrix. It lists the tubes it used so you can check them.
- **Calculate from assignments** if you prefer to choose the tubes yourself, or **Use matrix from file** when an FCS file carries a `$SPILLOVER` keyword.

![The compensation section after Auto-compensate, showing the calculated spillover matrix and the tubes that were used](docs/screenshots/compensation.png)

### Cell-cycle analysis
- **One-click auto-gating** for DNA-content staining (PI, DAPI, 7-AAD, DRAQ5 and similar).
- **Doublet removal** from DNA area against height (or width).
- **Histogram model fit** in the Dean-Jett-Fox style: Gaussian G0/G1 and G2/M peaks, plus an S-phase component that extends under both peaks.
- **Results**: Sub-G1, G0/G1, S, G2/M and >4N percentages, quality checks (G2/G1 ratio, peak CVs), and a table comparing every loaded sample.
- **Adjustable gates**: auto-gating adds ordinary gates, so you can adjust them with the handles or re-run the fit.

![Cell-cycle plots: DNA area against height with a singlets gate, and a DNA histogram with the fitted G0/G1, S and G2/M components](docs/screenshots/cell-cycle-plots.png)

![Cell-cycle results for a G2/M-arrested sample, with quality checks and a comparison of two samples](docs/screenshots/cell-cycle-results.png)

### TUNEL apoptosis
- **Sample roles**: negative control (no TdT), positive control (DNase I), untreated and treated, guessed from file names and editable.
- **Automatic gating**: debris removed with a permissive, automatic FSC limit (apoptotic cells are smaller, so no tight cut-offs), then single cells from DNA area against height (or FSC when there is no DNA stain). Both limits can be typed in, and both are ordinary gates you can drag.
- **Threshold from the negative control**: the TUNEL+ gate starts at the 99th percentile (adjustable) of the negative control's single cells, computed in real units so negative compensated values count. Drag it on the histogram and the results follow.
- **Results for every sample**: single cells, TUNEL+ count, % TUNEL+, % above the negative control, fold change against untreated, and median TUNEL intensity of all single cells and of TUNEL+ cells. Checks flag a positive control that did not label.
- **Apoptosis by cell-cycle phase**: with PI or DAPI, the TUNEL+ cells are split into Sub-G1, G0/G1, S, G2/M and >4N using the cell-cycle fit of an untreated tube.
- **Plots**: TUNEL histogram with every sample overlaid, and DNA content against TUNEL with the threshold line (TUNEL against SSC without a DNA stain). Results export as CSV or JSON, and appear on report pages.

![TUNEL histogram overlaying the negative control, positive control, untreated and treated tubes with the TUNEL+ gate, and DNA content against TUNEL with the threshold line](docs/screenshots/tunel-plots.png)

![TUNEL results: per-sample table, quality checks, and TUNEL+ cells by DNA content](docs/screenshots/tunel-results.png)

### Absolute counts
- **Events per µL** in the population table and statistics export, from the file's `$VOL` keyword (FCS 3.1) or a volume you type in for each sample.

### Export and sharing
- **Batch reports**: one page per sample, with every plot and the population table, as a **PDF** or a **PowerPoint** file (editable slide titles).
- **Copy a plot for Microsoft Office**: right-click any plot and choose **Copy plot**, then paste into Word, PowerPoint or Excel. Plots are copied as high-resolution PNG on a white background with a caption (sample, population, event count). **Save plot as PNG** is in the same menu.
- **Export menu** (top of the page):
  - population statistics for **all samples** as CSV, with the median of every channel;
  - cell-cycle results for all samples as CSV;
  - the events in any gate as a new **FCS 3.1** file (channel labels kept) or as a CSV table;
  - all plots together as one PNG;
  - **workspaces**: save your gates, plots, channel names and compensation to a `.json` file and open it again later or on another computer.

![The Export menu, with statistics, events, reports, pictures and workspace options](docs/screenshots/export-menu.png)

![A PDF report page: header with sample details, three plots and the population table](docs/screenshots/report-page.png)

### Workspace layout
- **Sidebar** with the sample list (click to switch) and a collapsible **gate tree** with counts and percentages. Click a gate to select it; the eye shows that population in the active plot.
- **Tabs** for Populations, Compensation, Cell cycle, Channel names and File keywords.
- **Keyboard shortcuts**: V Select, R Rectangle, P Polygon, Q Quadrant, G Range, Z Zoom, 0 Reset zoom, H dot plot / histogram, ← → samples.
- **Autosave**: gates, plots and settings are kept in your browser as you work, and offered back next time you open SpectraFree.

### Everything else
- **Undo and Redo** for gates, plots, compensation and cell-cycle gating (Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y; ⌘ on a Mac).
- **Light and dark themes**: follows your system, or pick one with the button in the header. **Phone and tablet layouts** work too.
- **File keyword viewer** for every TEXT keyword in the FCS file.

| Dark mode | Phone |
|---|---|
| ![SpectraFree in dark mode](docs/screenshots/dark-mode.png) | ![SpectraFree on a phone-width screen](docs/screenshots/mobile.png) |

## Example data

Four synthetic experiments are built in, generated in the browser with known answers, so they double as teaching material. Switch between them with **Experiment files** at the top of the sidebar. The 4-colour experiment loads on first open.

**4-colour: FITC, PE, PerCP, APC** (6 tubes)

| Tube | What it teaches |
|---|---|
| Stained sample | Scatter gating, nested gates, FITC and PE populations, the effect of spillover |
| Unstained + four single stains (FITC, PE, PerCP, APC) | Building a compensation matrix by hand or with Auto-compensate |

**Cell cycle: PI** (2 tubes, opens on the Cell cycle tab, ready for Run auto-gating)

| Tube | What it teaches |
|---|---|
| Untreated | Doublet discrimination and a normal cell-cycle profile |
| G2/M arrest | A drug-arrested profile for comparison |

**TUNEL apoptosis: FITC-dUTP, PI** (4 tubes, opens on the TUNEL tab, ready for Run TUNEL analysis)

| Tube | What it teaches |
|---|---|
| Negative control, no TdT | Where the TUNEL+ threshold comes from: treated cells processed without the enzyme |
| Positive control, DNase I | Checking that the labelling worked (almost every cell TUNEL+) |
| Untreated | Background apoptosis (4% built in) |
| Etoposide-treated | Apoptosis (30% built in), with a G2/M block; about half of the dying cells have sub-G1 DNA |

**11-colour T-cell activation** (14 tubes) follows a typical 5-laser activation panel:

| Laser | Marker | Dye |
|---|---|---|
| UV 355 nm | HLA-DR, CD3, CD25 | BUV395, BUV496, BUV615 |
| Violet 405 nm | CD137 (4-1BB), CD69, CD8 | BV421, BV480, BV750 |
| Blue 488 nm | CD4, viability | FITC, 7-AAD |
| Yellow-green 561 nm | CD38, CD134 (OX40) | PE, PE-Cy7 |
| Red 640 nm | CD154 (CD40L) | APC |

It has a stimulated and an unstimulated tube (50,000 events each), an unstained control and 11 single stains, with a built-in 11 × 11 spillover matrix and photon-counting noise (so compensated populations spread, as on a real instrument). Eight plots come ready gated: lymphocytes → singlets → live CD3+ → CD4+ / CD8+ → CD69 × CD25, OX40 × CD40L, 4-1BB × CD69 and CD38 × HLA-DR quadrants. Stimulated CD4 T cells are about 65% CD69+ CD25+, against about 2% unstimulated.

![Activation-marker quadrants for the stimulated tube: CD69 against CD25 and OX40 against CD40L on CD4 T cells, 4-1BB against CD69 and CD38 against HLA-DR on CD8 T cells](docs/screenshots/tcell-panel.png)

The example tubes and their gates are removed as soon as you open your own files.

## Validation

The automated checks in [`tests/smoke.mjs`](tests/smoke.mjs) run the app in a headless browser and compare its answers with values built into the synthetic data:

| Check | Built into the data | SpectraFree |
|---|---|---|
| FITC → PE spillover | 12.0% | 12.3% |
| PE → PerCP spillover | 18.0% | 18.2% |
| PerCP → APC spillover | 8.0% | 8.6% |
| Control tubes found with meaningless file names | 5 of 5 | 5 of 5 |
| 11-colour panel: control tubes found | 12 of 12 | 12 of 12 |
| 11-colour panel: largest error in any of the 110 spillover values | — | 0.07 percentage points |
| Untreated cell cycle: G0/G1 / S / G2/M | 55.2 / 21.7 / 12.8% | 55.9 / 20.9 / 14.0% |
| Arrested cell cycle: G0/G1 / S / G2/M | 16.8 / 12.8 / 51.3% | 17.1 / 12.2 / 52.5% |
| TUNEL: untreated / treated apoptosis | 4 / 30% | 4.3 / 30.3% |
| TUNEL: positive control / negative control | about 100 / 1% (by design) | 99.9 / 1.0% |
| TUNEL: treated TUNEL+ cells with sub-G1 DNA | 55% | 53% |
| FCS reading: float, 16-bit integer, log-amplified, FCS 2.0, escaped delimiters | correct values | correct values |

**These checks use synthetic data only.** SpectraFree has not yet been compared against FlowJo, FCS Express, ModFit or instrument software on real samples. If you do that comparison, please share the results in an issue.

## Performance

Timings for 1 million events in headless Chromium on a cloud machine (`npm run bench`, synthetic data, 20 gates). Your computer will differ, but the proportions hold.

| 40 parameters, 1M events | 1.4.2 | 1.5.0 |
|---|---|---|
| Open two 160 MB files | 12.8 s, page frozen 11 s | 1.9 s, longest freeze 0.4 s |
| Turn compensation on (until the plots show it) | 2.9 s | 0.3 s |
| Compensate the two plotted channels | 2.7–3.4 s | 0.06–0.08 s |
| Move a gate | 0.25–0.3 s | 0.02–0.07 s |
| Switch to another tube (first visit) | 5.2 s | 0.3 s |
| Redraw two plots | 0.02 s | 0.02 s |

How:
- **Compensation is lazy and sparse.** A compensated channel is worked out the first time something reads it (a plot, a gate, a statistic), using only the non-zero terms of the inverse matrix.
- **Gates are incremental.** Moving a gate recalculates it and the gates inside it only. Rectangles and quadrants use a bounds test; polygons use a 256 × 256 grid so that only events near an edge need the exact test.
- **Files are read in a background worker**, so the page stays responsive while large files load.
- **Memory has a budget** (a quarter of the computer's memory, between 0.6 and 2.5 GB). Over it, the least recently used tubes are unloaded and read again from their files when you open them, overlay them or export them.

## Supported files

- FCS 2.0, 3.0 and 3.1, list mode
- Data types I (8, 16 and 32-bit integers), F (32-bit float) and D (64-bit float), little- or big-endian
- `$PnE` log amplification, `$PnG` gain, `$PnR` range masking
- `$SPILLOVER`, `$SPILL` and `SPILL` matrices
- Any number of parameters, with any cytometer's channel names: FL1-A style or fluorochrome-named detectors (BUV395-A, BV421-A, PE-Cy7-A…). Large compensation matrices get the full page width.

## Limitations

- **Not validated for clinical or diagnostic use.** Use it for training, teaching and exploratory research.
- **Autosave and workspaces keep the analysis, not the data.** Open your FCS files first, then restore the session or open the workspace. Autosave lives in one browser on one computer; use Export → Save workspace to move work elsewhere.
- **One compensation matrix** applies to all samples. Height (-H) channels are not compensated unless you tick them.
- **No dimensionality reduction (t-SNE/UMAP) or automated clustering** yet. Report pages are pictures (text in them is not selectable), apart from the editable slide titles in PowerPoint.
- **Very large files**: see [Performance](#performance). Data stays in the browser tab, so the practical limit is your computer's memory; tubes you are not using are unloaded and read again from the file when needed.
- **The cell-cycle model is a simplified Dean-Jett-Fox fit.** It expects a clear G0/G1 peak with a G2/M peak at about twice the DNA.

## How it works

Everything lives in [`index.html`](index.html): about 3,400 lines of plain HTML, CSS and JavaScript, with no framework, no build step and no external libraries. The only network request is for Google Fonts, and the app works without it.

- **FCS parsing** reads the HEADER, TEXT and DATA segments straight from the file's bytes.
- **Plots** are drawn on HTML canvas as binned density images with a pseudocolour scale. The **Biexponential** axis is an arcsinh transform whose linear zone around zero is sized from the data (how far it reaches below zero), so compensated populations spread out instead of piling up at zero.
- **Gates** are stored in data coordinates and tested in display space, so they stay correct when you change scales. Edges drawn on a plot border extend to infinity, so off-scale events stay inside.
- **Compensation** multiplies each event by the inverse of the spillover matrix.
- **Cell cycle** fits the DNA histogram as described above.

## Contributing

Bug reports, real-data comparisons and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to run the tests and learn how the code is organised. A step-by-step training walkthrough is in [docs/user-guide.md](docs/user-guide.md).

## Licence

SpectraFree is free software: you can redistribute it and/or modify it under the terms of the [GNU General Public License v3.0](LICENSE) or (at your option) any later version. It is distributed in the hope that it will be useful, but **without any warranty**; see the licence for details.

Copyright © 2026 Bezoon5.

FCS is a file standard of the International Society for Advancement of Cytometry (ISAC).
