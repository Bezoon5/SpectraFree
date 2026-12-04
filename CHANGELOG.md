# Changelog

All notable changes to SpectraFree are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [semantic versioning](https://semver.org/).

## [1.6.1] - 2026-12-04

### Changed
- The example picker is now called **Experiment files** and sits at the top of the sidebar, above the sample list.

## [1.6.0] - 2026-12-04

### Added
- **TUNEL tab** for apoptosis by DNA strand-break labelling: sample roles (negative control without TdT, positive control with DNase I, untreated, treated, leave out), guessed from file names; automatic debris gate (permissive FSC limit) and singlets gate (DNA or FSC area against height), each overridable; TUNEL+ threshold at a chosen percentile (99th by default) of the pooled negative-control single cells, as a range gate that can be dragged.
- TUNEL results per sample: single cells, TUNEL+ count and %, % above the negative control, fold change against untreated, median TUNEL intensity (all single cells and TUNEL+); quality checks for the positive control and the negative-control event count.
- TUNEL+ cells by DNA content (Sub-G1, G0/G1, S, G2/M, >4N), using the cell-cycle fit of an untreated tube.
- TUNEL plots: histogram with every included tube overlaid (normalised), and DNA content against TUNEL (or SSC against TUNEL) with a dashed threshold line on any dot plot that shows the TUNEL channel.
- TUNEL export as CSV and JSON, Copy results, and a TUNEL block on PDF and PowerPoint report pages. TUNEL set-up is kept in undo history and workspaces.
- **TUNEL apoptosis: FITC-dUTP, PI** example set: no-TdT negative control, DNase I positive control, untreated (4% apoptotic) and etoposide-treated (30% apoptotic, G2/M block) tubes.
- Singlets gates can use a fixed area/height tolerance (for example ±15%) instead of the automatic one.
- 12 smoke checks for the TUNEL analysis.

### Changed
- Histogram legends start below range-gate labels and drop "Example:" from sample names.

## [1.5.0] - 2026-11-19

### Performance (1M events, 40 parameters)
- Compensation is lazy and sparse: compensated channels are worked out when first read, from the non-zero terms of the inverse matrix only. Compensating the plotted channels: 2.7–3.4 s → 0.06–0.08 s.
- Gates are recalculated incrementally: moving a gate updates it and the gates inside it only (0.25–0.3 s → 0.02–0.07 s), so live updates while dragging now work on large files.
- Faster gate tests: bounds test for rectangles and quadrants; a 256 × 256 grid for polygons, exact against a brute-force check on 30 million points.
- Faster scale transforms (biexponential about twice as fast).
- FCS files are parsed in a background worker (falls back to the page when workers are unavailable).
- Opening files no longer freezes the page during control-tube detection: the "cells only" mask is cached per tube, its saturation check runs one pass per channel, and detection waits until the first plots appear. Opening two 1M × 40 files: 12.8 s (frozen 11 s) → 1.9 s (longest freeze 0.4 s).

### Added
- Memory budget: tubes opened from files that are not in use are unloaded when memory runs short, and read again from the file when needed (switching tubes, overlays, exports, reports, compensation controls, cell-cycle comparison).
- `npm run bench`: a 1-million-event benchmark at 10, 20 and 40 parameters, which can also time another build for comparison.
- Smoke checks for lazy compensation, incremental gates, background parsing and unloading.

## [1.4.2] - 2026-11-19

### Changed
- Singlets gates made by cell-cycle auto-gating, the Singlets auto-gate and the T-cell example now have five corners instead of three: the tip at zero, the two far corners, and a corner halfway along each long side, so either edge can be bent by dragging. Results are unchanged.

## [1.4.1] - 2026-11-19

### Changed
- The original example data is now two experiments: **4-colour: FITC, PE, PerCP, APC** (stained, unstained and four single stains; loads on first open) and **Cell cycle: PI** (untreated and G2/M arrest). The cell-cycle set opens on the Cell cycle tab with ungated DNA area/height and histogram plots, which auto-gating then reuses.

## [1.4.0] - 2026-11-19

### Added
- 11-colour T-cell activation example: stimulated and unstimulated tubes, unstained and 11 single stains (BUV395, BUV496, BUV615, BV421, BV480, BV750, FITC, 7-AAD, PE, PE-Cy7, APC), a built-in 11 × 11 spillover matrix stored as `$SPILLOVER`, photon-counting noise (spreading error), and an 8-plot gating strategy. Choose it from **Example data** in the sidebar.
- Example data picker in the sidebar to switch between the 4-colour and 11-colour sets (asks first if your own files are open).

### Changed
- With more than six compensated channels, the spillover matrix gets the full width of the Compensation tab.

### Fixed
- Control-tube detection by file name tries longer channel names first, so a PE-Cy7 single stain is no longer taken for PE (and APC-Cy7 for APC).

## [1.3.0] - 2026-11-19

### Added
- Workspace layout: a sidebar with the sample list and a collapsible gate tree (counts, % of parent; click to select, the eye shows a population in the active plot), and tabs for Populations, Compensation, Cell cycle, Channel names and File keywords.
- Zoom: a Zoom tool (drag a box), Reset zoom, and Set range… / Reset range in the axis menu. Ticks, density binning, histograms and gates follow the zoom; gates drawn on a zoomed border keep finite edges. Saved in undo history and workspaces.
- Histogram overlays: other samples drawn as coloured lines in the same population, with a legend and Normalise to mode.
- Backgating: highlight any population on any plot (the rest of the plot turns grey).
- Plot styles: density, contour (marching squares on smoothed density, outliers as dots), dots and greyscale.
- One-click gates: main cell population (densest cluster, outlined at 12% of peak density) and singlets (area/height wedge).
- Absolute counts: events per µL from `$VOL` or a volume typed per sample, in the population table and statistics export. Example tubes carry `$VOL` (25 µL).
- Batch reports: one page per sample as PDF or PowerPoint (.pptx, 16:9, editable slide titles), with plots, the population table and cell-cycle results when available.
- Keyboard shortcuts: V, R, P, Q, G, Z for tools on the active plot, 0 to reset zoom, H to switch dot plot / histogram, ← → for samples.
- Light/dark theme button (remembered in the browser; choosing the system's theme goes back to following the system).
- Autosave of gates, plots and settings in the browser, with a Restore bar next time.

### Changed
- The page is wider (up to 1,600 px) to fit the sidebar; on narrow screens the sidebar moves below the plots.
- Each plot's remove button sits next to its name.

## [1.2.0] - 2026-11-19

### Added
- Channel names: give any channel your own label (for example FL1-A → CD45 RB545) from the axis menu or the new Channel names table. Labels appear on axes, menus, tables, quadrant names and exports; gates still match by channel. Undoable.
- Export menu: population statistics for all samples (CSV, with every channel's median), cell-cycle results (CSV), the events in a gate as FCS 3.1 or CSV, all plots as one PNG.
- Workspaces: save gates, plots, channel names, compensation and cell-cycle set-up to JSON and open them again. Workspace files are validated before use.
- Right-click a plot to copy it as a high-resolution PNG (white background, caption) for Word, PowerPoint or Excel, or to save it as PNG; a fallback window appears when the browser blocks copying images.
- In the claude.ai viewer, files are saved through the viewer's download prompt; FCS exports are wrapped in a ZIP there because the viewer does not save `.fcs` files directly.

## [1.1.0] - 2026-11-19

### Added
- Quadrant gates: one click creates four linked gates (Q1–Q4) named from the dye or channel; move the centre, either line, or the whole cross; delete and undo as one.
- Warning when an FCS file holds more than one data set (the first is shown).
- Plot descriptions for screen readers (channels, population and event count).

### Changed
- Biexponential axes size their linear zone from the data (spread below zero) instead of from the channel range, so compensated Accuri-range data spreads out instead of collapsing at zero.
- Plot controls: "Show events in" has its own row, so channel and scale pickers have room for full names.

### Performance
- Population medians use selection instead of a full sort: the population table is about 7× faster on 1 million events (138 → 20 ms), and a full refresh about 3× faster (184 → 55 ms).
- Channel statistics use a native numeric sort: opening a 1-million-event, 10-channel file is about a third faster (≈155 → ≈100 ms of processing).
- Theme colours and fonts are cached instead of being read for every axis label: plot redraws are about 2× faster.
- Cell-cycle fits are cached per sample until gates, compensation or the set-up change: refreshing with cell cycle on is about 4× faster (37 → 9 ms) and switching samples about 2× faster.
- The off-screen density canvas and its pixel buffer are reused between redraws.

### Fixed
- Switching a plot from Histogram back to Dot plot could crash the overlay when a quadrant was on that plot.

### Removed
- The old name-only control-tube matcher, superseded by Auto-compensate's detection; three duplicated population pickers merged into one helper.

## [1.0.0] - 2026-11-19

First public release.

### Added
- FCS 2.0 / 3.0 / 3.1 reader (list mode; integer, float and double data; `$PnE`, `$PnG`, `$PnR` masking; `$SPILLOVER`).
- Density dot plots and histograms on Linear, Log and Biexponential (arcsinh) axes.
- Up to 8 plots, added and removed from the page; right-click axis titles to change channel and scale.
- Rectangle, polygon and range gates, nested to any depth, applied across samples by channel name.
- Gate resize handles, polygon corner editing, and open-ended edges for gates drawn on a plot border.
- Population statistics (events, % of parent, % of total, median, mean, CV), copied as tab-separated text.
- Compensation: editable spillover matrix, calculation from single-stain controls, and one-click **Auto-compensate** with automatic tube detection and debris exclusion.
- Cell-cycle auto-gating: singlet gating on DNA area against height, Dean-Jett-Fox-style histogram fit, Sub-G1 / G0/G1 / S / G2/M / >4N results, quality checks and a sample comparison table.
- Undo and Redo for gates, plots, compensation and cell-cycle gating.
- Synthetic training data: a stained sample, unstained and four single-stain controls, and two PI cell-cycle tubes.
- Light and dark themes, phone layout, and the SpectraFree logo.
- Automated browser checks (`npm test`).
