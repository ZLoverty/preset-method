# Introduction

This guide presents the exact experimental workflows we use at Polymaker to calibrate our official filament presets. Each topic below links to a dedicated document with the full procedure.

Our goal is not a permanent, unchangeable ruleset, but a rigorous, physics-driven baseline that you can use to unlock maximum speed, flawless surface finishes, and structural integrity from your materials.

## Calibration Pipeline

We enforce a sequential order because each completed test locks in a baseline variable for the next. Changing the sequence changes the output — polymer processing variables are deeply inter-related.

| Step | Topic | Description |
|------|-------|-------------|
| 0 | [Bed Temperature](bed-temperature.md) | Determine a bed temperature that minimizes warpage |
| 1 | [Cooling](cooling.md) | Establish part-cooling fan curve |
| 2 | [Temperature Tower](temperature-tower.md) | Determine the optimal nozzle temperature|
| 3 | [Max Volumetric Speed](max-volumetric-speed.md) | Find the maximum extrusion rate before under-extrusion |
| 4 | [Flow Ratio](flow-ratio.md) | Calibrate the extrusion multiplier for accurate output |
| 5 | [Pressure Advance](pressure-advance.md) | Compensate for melt-stream inertia at high acceleration |
| 6 | [Retraction](retraction.md) | Eliminate stringing without inducing jamming |

## Supporting Documents

- [Printer Calibration](printer-calibration.md) — mechanical and extrusion calibration before tuning
- [Base Preset Standard](base-preset-standard.md) — naming conventions and metadata requirements

## Starting Point & Evaluation Guide

All calibration starts from a baseline. Usually, the generic preset built into your slicer makes a good baseline (e.g., Generic PLA, Generic ABS). You will be using a slicer software to access the baseline preset, modify parameters and export standalone presets. See the Filament Preset Wiki for [a more detailed slicer operation guide](https://jfpolymers.feishu.cn/wiki/Oyy1wNEYJiN0UIkHT6ic8OB5nVd), 

In this test, you will be evaluating a number of printed models. See the Filament Preset Wiki for [a more detailed evaluation guide](https://jfpolymers.feishu.cn/wiki/A4U5w6rdhitZ8AkOvF2ckMrSnPg).
