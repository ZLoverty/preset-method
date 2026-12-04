# Cooling

> Reference: [Bambu Studio Auto Cooling documentation (Bambu Wiki)](https://wiki.bambulab.com/en/software/bambu-studio/auto-cooling)

**Applicable to:**

- Rigid plastics (PLA, PETG, ABS, PA, etc.)
- Most FDM 3D printers

![Cooling tower (fillet) model. Left: model preview in slicer; right: printed model for reference.](assets/cooling-abstract.png){width=80%}

---

## Purpose

1. Find the shortest printable layer time at different fan speeds.
2. Use the result to set reasonable fan-threshold parameters ($Fan_{\text{min}}$, $Fan_{\text{max}}$, $Layer_{\text{min}}$, $Layer_{\text{max}}$) that reduce warping and improve accuracy and detail.

## Principle

1. A 45° overhang pyramid printed at 50 mm/s is used to create a range of layer times. Fan power is then varied to find the minimum and maximum fan speeds and their corresponding layer times for the material.
2. PLA (polylactic acid) is a semi-crystalline, low-glass-transition material ($T_g \approx 60^\circ C$). Unlike engineering plastics such as ABS or ASA, PLA needs rapid cooling after extrusion to solidify. Because PLA's $T_g$ is usually between 50 °C and 60 °C, insufficient cooling can soften the filament inside the heatbreak and cause a clog. At the same time, PLA keeps excellent interlayer bonding even with heavy cooling, so most manufacturers (including Bambu Lab) set the minimum fan speed to 100% or close to it by default. Therefore, cooling calibration for PLA only needs to find the maximum fan-speed threshold ($Layer_{\text{max}}$).

## Variable Definitions

![Cooling variable definitions.](assets\cooling_params_def.png){width=80%}

## Preparation

1. Dry the filament thoroughly.
2. Edit the filament profile: set the **nozzle temperature** to the recommended nozzle temperature for the material, enable **keep fan always on**, disable **slow down print for better cooling**, and disable **force cooling for overhangs/bridges**.

## Procedure

### PLA / TPU Procedure

1. **Model selection**: select the **100 cooling tower** model in **all-in-one.3mf**.
2. **Fan settings**: fix the fan at **100%** by setting both **maximum fan speed threshold** and **minimum fan speed threshold** to 100%.
3. **Preview check**: slice the plate, confirm that the **fan**, **layer time**, and **temperature** settings match the intended values.
4. **Observe and record**: find the **shortest printable layer time** that still prints without obvious curling (see example picture for reference), and record 
   - $Layer_{\text{max}} =$ shortest printable layer time
   - $Fan_{\text{max}} = 100\%$
   - $Fan_{\text{min}} = 100\%$
   - $Layer_{\text{min}} = 100\,\text{s}$ (standard value)

### Non-PLA Procedure

1. **Model selection**: select the **15-6 cooling tower** model in **all-in-one.3mf**.
2. **Preview check**: slice the plate, confirm that the **fan**, **layer time**, and **temperature** settings match the intended values. Fan speed should change every 25 layers. From bottom to top, the speed is 30, 20, 10, 0, 100, 80, 60, 50, 40, 30, 20 (11 steps in total).
3. **Observe and record**: the layer time is 15 seconds for the bottom 4 steps, and 6 seconds for the rest steps (the reason the model is named 15-6 cooling tower). Record:
   - $Layer_{\text{min}} = 15 \,\text{s}$ (standard value)
   - $Fan_{\text{min}}$ = the minimum fan speed that prints without obvious curling for the bottom 4 steps
   - $Layer_{\text{max}} = 6 \,\text{s}$ (standard value)
   - $Fan_{\text{min}}$ = the minimum fan speed that prints without obvious curling for the top 7 steps

## Process record

Mark fan speed at the bottom of each cooling tower printed. On each tower, mark the smallest printable layer. Put all printed towers together and take a picture. The following is .

![An example of a good cooling process record picture.](assets/cooling-record.png){width=80%}
