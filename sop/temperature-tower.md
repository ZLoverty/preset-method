# Temperature Tower

**Applicable to:**

- All materials
- Most FDM 3D printers

![Temperature tower slicer preview and printed.](assets/temperature-tower-ga.png){width=80%}

---

## Purpose

1. Find a reasonable print-temperature range for the filament.
2. Use the result to set a suitable **nozzle temperature** and **recommended nozzle-temperature range**, reducing stringing, cracking, and warping while improving accuracy and detail.

---

## Principle

A model containing stringing, bridge and overhang is printed repeatedly at different temperatures. `M104` commands are inserted between layers to change the nozzle temperature. By comparing the quality of various features, a optimal print temperature is selected.

---

## Preparation

1. Dry the filament thoroughly.
2. Slicer settings: set **fan thresholds** according to the results of the cooling calibration, and set **nozzle temperature** in the filament profile to the highest printable temperature for the material. 

---

## Procedure

### Rigid material procedure

1. **Model selection**: select **Temperature Tower (Rigid)** model in **all-in-one.3mf**.
2. **Slicer settings**: after slicing, insert an `M104 Sxx` command every 50 layers to lower the temperature by 10 °C. (For example, if the highest PLA print temperature is 250 °C, add `M104 S240` at layer Z=50, `M104 S230` at Z=100, and so on.)
3. **Preview check**: confirm that the **temperature**, **print speed**, and **cooling** settings match the intended values.
4. **Observe and record**: score the overhang, stringing and bridging qualities according to the [Test Model Evaluation Guide](https://jfpolymers.feishu.cn/wiki/A4U5w6rdhitZ8AkOvF2ckMrSnPg). Select the temperature with the highest overall score. If several temperatures perform equally well, choose the highest one to preserve mechanical strength and printing speed.

### Flexible material procedure

1. **Model selection**: select **Temperature Tower (Flexible)** model in **all-in-one.3mf**.
2. **Slicer settings**: 
   - (flexible only) Set retraction length at 0.8 mm.
   - After slicing, insert an `M104 Sxx` command every 50 layers to lower the temperature by 10 °C. 
3. **Preview check**: confirm that the **temperature**, **print speed**, and **cooling** settings match the intended values.
4. **Observe and record**: score the overhang, stringing and bridging qualities according to the [Test Model Evaluation Guide](https://jfpolymers.feishu.cn/wiki/A4U5w6rdhitZ8AkOvF2ckMrSnPg). Select the temperature with the highest overall score. If several temperatures perform equally well, choose the highest one to preserve mechanical strength and printing speed. If all temperature bands show equally bad stringing quality (or surface defects), adjust retraction length within 0.4-1.2 mm. Typically, by reducing retraction length, surface defects can be mitigated; by increasing retraction length, stringing can be mitigated.

## Process record

Mark the temperature value on the selected temperature band, and take a picture from the mark side.

![Temperature tower process record example picture.](assets/temperature-twoer.png){width=50%}