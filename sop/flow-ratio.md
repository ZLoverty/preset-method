# Flow Ratio

> References: [Bambu Studio Flow Rate Calibration](https://wiki.bambulab.com/en/software/bambu-studio/calibration_flow_rate) | [Reddit Guide](https://www.reddit.com/r/BambuLab/comments/1astmkp/easy_to_follow_flow_ratio_calibration/)

**Applicable to:**

- All materials
- Most 3D printers

![Extrusion test result showing two patches. The left patch is labeled "Optimal" and has a smooth surface with no obvious defects. The right patch is labeled "Too large" and shows a larger extrusion shape with visible depressions.](assets/flow-ratio-test-samples.png){width=80%}
---

## Purpose

1. **Improve surface quality**: Remove top-surface ripples, blob protrusions, and nozzle drag marks caused by over-extrusion, and fix gaps, unclosed lines, and rough surfaces caused by under-extrusion.
2. **Maintain dimensional accuracy**: Keep solid infill density and wall thickness within specification and control dimensional error.
3. **Improve process stability**: Establish an accurate flow baseline, which is a necessary prerequisite for tuning advanced parameters such as Pressure Advance.

## Principle

A series of patches with increasing flow ratios is printed. By evaluating the top-surface quality, the best flow ratio can be chosen, thereby matching the difference between the slicer's theoretical extrusion and the actual physical extrusion.

- **Over-extrusion**: The surface looks rough; adjacent fill lines squeeze together and form ridges or waves.
- **Under-extrusion**: The surface looks loose; visible gaps remain between adjacent fill lines or the lines do not bond well.
- **Optimal**: The surface is flat and dense, with no obvious ridges or gaps, and feels smooth.

The test uses a two-step approach: a wide-range **Rough Tune** followed by a narrow-range **Fine Tune**, so the best flow ratio can be found efficiently and accurately.

## Variable Definitions

- $F_{\text{Default}}$: the initial flow ratio set for the filament (usually recommended as 1.0).
- $F_{\text{RoughTuned}}$: the intermediate flow ratio determined during the rough-tune stage.
- $F_{\text{FineTuned}}$: the final optimal flow ratio determined during the fine-tune stage.
- $\lambda$: the flow multiplier percentage marked on the test model (for example, 5 means +5%, i.e. 1.05×).

## Preparation

1. Dry the filament thoroughly.

## Procedure

### Non-Engineering Material Procedure

**Rough Tune Stage**

1. **Model selection**: select **Flow Ratio Rough Tune** model in **all-in-one.3mf**
2. **Flow ratio setting**: set the **global** filament flow ratio to 1.
3. **Preview check**: ensure that the **object flow ratio** of each patch is set as intended, and that **temperature**, **max volumetric speed** and **cooling parameters** match the intended values. 
   **NOTE**: in most slicers, object flow ratio would show up only if **Developer Mode** is on. 
4. **Observe and record**: check whether the top surface shows raised arcs:
   - If **all models show raised arcs**, the starting flow is too high. Reduce the flow by **16%** (i.e. $F_{\text{New Default}} = F_{\text{Default}} \times (100\% - 16\%)$) and repeat.
   - If **none of the models show raised arcs**, the flow is too low. Increase the flow by **4%** (i.e. $F_{\text{New Default}} = F_{\text{Default}} \times (100\% + 4\%)$) and repeat.
   - Continue until the result contains both blocks with raised arcs and blocks without raised arcs. 
      - Find the **first patch that shows raised arcs** and note its marked multiplier $\lambda_{\text{Rough}}$.
      - Calculate the rough-tuned flow ratio: $F_{\text{RoughTuned}} = F_{\text{Default}} \times \lambda_{\text{Rough}}$. Example: if $F_{\text{Default}} = 1.0$ and $\lambda_{\text{Rough}} = 1.05$ (marked as +5), then $F_{\text{RoughTuned}} = 1.05$.
      - Mark $F_{\text{RoughTuned}}$ value on the selected patch.

**Fine Tune Stage**

1. (IMPORTANT) **Update flow ratio parameter**: set the **global** filament flow ratio to $F_{\text{RoughTuned}}$.
2. **Model selection**: select **Flow Ratio Fine Tune** in **all-in-one.3mf**.
3. **Observe and record**: check the top surface for raised arcs:
   - Find the **first patch with no raised arcs** (the smoothest and most fully filled one) and note its marked multiplier $\lambda_{\text{Fine}}$.
   - Calculate the fine-tuned flow ratio: $F_{\text{FineTuned}} = F_{\text{RoughTuned}} \times \lambda_{\text{Fine}}$
   - Mark $F_{\text{FineTuned}}$ value on the selected patch.
   - **Save**: write $F_{\text{FineTuned}}$ into the filament profile.

### Engineering Material Procedure

![Flow ratio test model for engineering materials.](assets/flow-ratio-eng.png){width=50%}

1. **Model selection**: select **Flow Ratio (Engineering Materials)** in **all-in-one.3mf**.
2. **Flow ratio setting**: set the **global** filament flow ratio to 1.
3. **Preview check**: ensure all object flow ratios are set as intended.
4. **Observe and record**:  Find the largest flow ratio patch with no raised lines in the central region, and write the number on the patch into the filament profile.

## Process record

Mark $F_{\text{RoughTuned}}$ and $F_{\text{FineTuned}}$ clearly on the selected patches. Put all printed patches together, in order, and take a picture from the marked side. 

![Flow ratio process record example picture.](assets/flow-ratio-example.jpg){width=50%}


