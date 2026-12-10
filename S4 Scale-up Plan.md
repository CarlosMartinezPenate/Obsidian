---
date: 2026-12-10
generation: S4
strain: SSA03
medium: F2
status: planned
n_strains: 1
n_flasks: 5
s3_nominal_volume_ml: 3000
s3_actual_volume_ml:
s3_od750:
s3_cells_per_ml:
s4_final_volume_ml: 3000
s4_inoculum_ratio: 0.1725
s4_vessel: 5 L Erlenmeyer
temperature_c: 26
photoperiod_light_h: 12
photoperiod_dark_h: 12
irradiance_umol_m2_s: 80
agitation: static
f2_stock_concentration: 50
f2_safety_factor: 0.10
s4_start_date:
s4_harvest_date:
---
# Dino S4 Biomass Scale-Up Plan

## Goal

Establish the **S4 production generation** of a single F/2 dinoflagellate strain at:

- **5 × 3 L production cultures**
- **17.25% S3 inoculum**
- **5 L Erlenmeyer flasks**
- **15 L total S4 culture**
- **One strain per production batch**

Unlike S3, where five different strains were cultivated simultaneously, S4 will concentrate biomass production on one strain at a time.

The primary objective is to generate sufficient biomass for:

- PCP extraction
- Pigment and protein spectroscopy
- Ammonium sulfate fractionation
- SEC purification
- Membrane / thylakoid isolation
- acpPC-enriched complex isolation
- Photosystem–antenna complex isolation
- Structural characterization
- Cryo-EM sample preparation

---

# Culture architecture

| Line | Role |
|---|---|
| **M / maintenance line** | Preserve healthy strain lineages |
| **S3** | Established production culture and source of S4 inoculum |
| **S4** | Strain-specific large-scale biomass production |
| **S3 remainder** | Retained parent culture and potential near-term harvest material |

```text
MAINTENANCE LINE
│
├── Healthy lineage preservation
├── Microscopy and staining
├── Flow cytometry
└── Small-scale experiments


SSX0X_F2_S3 (~3 L)
│
├── 517.5 mL → S4_A + 2482.5 mL F/2
├── 517.5 mL → S4_B + 2482.5 mL F/2
├── 517.5 mL → S4_C + 2482.5 mL F/2
├── 517.5 mL → S4_D + 2482.5 mL F/2
├── 517.5 mL → S4_E + 2482.5 mL F/2
│
└── Remaining S3
    │
    └── Retain and monitor


S4_A–E
│
├── 15 L total culture
├── Growth monitoring
├── Biomass characterization
└── Biochemical harvest
```

---

# Strains

| Code | Species | S4 target volume |
|---|---|---:|
| SSA01 | *Symbiodinium linucheae* | 15 L |
| SSA02 | *Symbiodinium necroappetens* | 15 L |
| SSA03 | *Symbiodinium pilosum* | 15 L |
| SSB01 | *Breviolum minutum* | 15 L |
| SSE01 | *Effrenium voratum* | 15 L |

Only one strain will be selected for each S4 production campaign.

## Production campaign tracker

| Strain | Establishment date | Harvest date | Volume produced | Wet biomass | Status |
|---|---|---|---:|---:|---|
| SSA01 | | | | | Pending |
| SSA02 | | | | | Pending |
| SSA03 | | | | | Planned |
| SSB01 | | | | | Pending |
| SSE01 | | | | | Pending |

---

# S4 working conditions

| Parameter | Condition |
|---|---|
| Medium | **F/2** |
| Vessel | **5 L Erlenmeyer** |
| Final working volume | **3 L per flask** |
| Approximate headspace | **2 L per flask** |
| Number of flasks | **5** |
| Inoculum source | **S3** |
| Inoculum ratio | **17.25% v/v** |
| Temperature | **26°C** |
| Photoperiod | **12L:12D** |
| Irradiance | **80 µmol photons m⁻² s⁻¹** |
| Agitation | Static |
| Total culture volume | **15 L** |
| Culture purpose | Preparative biomass production |

---

# Changes relative to S3

| Parameter | S3 | S4 |
|---|---:|---:|
| Inoculum ratio | 20% | 17.25% |
| Photoperiod | 16L:8D | 12L:12D |
| Irradiance (µmol m⁻² s⁻¹) | 25 | 80 |
| Daily light integral (mol m⁻² d⁻¹) | 1.440 | 3.456 |
| Strains per production batch | 5 | 1 |
| Flasks per strain | 1 | 5 |
| Volume per strain | 3 L | 15 L |

The S4 daily incident light dose is approximately **2.4 times greater** than that of S3.

The purpose of this change is to establish new biomass-production conditions, not to perform a controlled light-acclimation experiment.

Monitor the initial response to the new light conditions carefully.

---

# S4 calculations

## Per flask

Final S4 volume:

**3,000 mL**

Inoculum ratio:

**17.25%**

S3 inoculum:

**3,000 × 0.1725 = 517.5 mL**

Fresh F/2:

**3,000 − 517.5 = 2,482.5 mL**

### Per-flask recipe

| Component | Volume |
|---|---:|
| S3 inoculum | 517.50 mL |
| Sterile ASW | 2,432.85 mL |
| 50× F/2 stock | 49.65 mL |
| Fresh 1× F/2 | 2,482.50 mL |
| Final S4 volume | **3,000.00 mL** |

---

# Total requirement for five flasks

| Component | Per flask | Total batch |
|---|---:|---:|
| S3 inoculum | 517.50 mL | 2,587.50 mL |
| Sterile ASW | 2,432.85 mL | 12,164.25 mL |
| 50× F/2 stock | 49.65 mL | 248.25 mL |
| Fresh 1× F/2 | 2,482.50 mL | 12,412.50 mL |
| Final culture | 3,000 mL | 15,000 mL |

---

# F/2 preparation requirement

Exact fresh F/2 required:

**12,412.5 mL**

With 10% preparation margin:

**12,412.5 × 1.10 = 13,653.75 mL**

## Medium preparation recipe

| Component | Exact requirement | Including 10% margin |
|---|---:|---:|
| ASW | 12,164.25 mL | 13,380.675 mL |
| 50× F/2 stock | 248.25 mL | 273.075 mL |
| Final fresh F/2 | 12,412.50 mL | 13,653.75 mL |

### Prepare approximately

- **13.381 L sterile ASW**
- **273.08 mL of 50× F/2 stock**

The preparation margin applies only to the fresh medium, not to the final culture volume or inoculum.

See:

- [[ASW recipe]]
- [[F2 Medium Preparation]]
- [[Cleaning Glassware]]
- [[Autoclaving Protocol]]

---

# Dynamic S4 calculator

```dataviewjs
const p = dv.current();

const strain = p.strain ?? "SSX0X";
const generation = p.generation ?? "S4";

const finalVol = p.s4_final_volume_ml ?? 3000;
const inocRatio = p.s4_inoculum_ratio ?? 0.1725;
const n = p.n_flasks ?? 5;

const nominalS3 = p.s3_nominal_volume_ml ?? 3000;
const actualS3 = p.s3_actual_volume_ml;
const parentVol = actualS3 ?? nominalS3;

const margin = p.f2_safety_factor ?? 0.10;
const stock = p.f2_stock_concentration ?? 50;

const lightHours = p.photoperiod_light_h ?? 12;
const darkHours = p.photoperiod_dark_h ?? 12;
const irradiance = p.irradiance_umol_m2_s ?? 80;

const inocVol = finalVol * inocRatio;
const freshVol = finalVol - inocVol;

const stockPerFlask = freshVol / stock;
const aswPerFlask = freshVol - stockPerFlask;

const totalInoc = inocVol * n;
const totalFresh = freshVol * n;
const totalFinal = finalVol * n;

const totalStock = totalFresh / stock;
const totalASW = totalFresh - totalStock;

const totalFreshMargin = totalFresh * (1 + margin);
const stockMargin = totalFreshMargin / stock;
const aswMargin = totalFreshMargin - stockMargin;

const remainingS3 = parentVol - totalInoc;

const maxFlasks = inocVol > 0
    ? Math.floor(parentVol / inocVol)
    : 0;

const dli = irradiance * lightHours * 3600 / 1000000;
const s3DLI = 25 * 16 * 3600 / 1000000;

const ml = x => `${x.toFixed(2)} mL`;
const litres = x => `${(x / 1000).toFixed(3)} L`;

dv.header(2, "Production batch");

dv.paragraph(
    `**${strain}_F2_${generation} — ${n} flasks**`
);

dv.table(
    ["Parameter", "Value"],
    [
        ["Strain", strain],
        ["Number of flasks", n],
        ["Working volume", litres(finalVol)],
        ["Inoculum ratio", `${(inocRatio * 100).toFixed(2)}%`],
        ["Total culture", litres(totalFinal)]
    ]
);

dv.header(2, "S4 working calculation");

dv.table(
    ["Component", "Per flask", `Total (${n} flasks)`],
    [
        ["S3 inoculum", ml(inocVol), litres(totalInoc)],
        ["ASW", ml(aswPerFlask), litres(totalASW)],
        [`${stock}× F/2 stock`, ml(stockPerFlask), ml(totalStock)],
        ["Fresh F/2", ml(freshVol), litres(totalFresh)],
        ["Final culture", ml(finalVol), litres(totalFinal)]
    ]
);

dv.header(2, "Fresh F/2 preparation");

dv.table(
    ["Component", "Exact", `With ${(margin * 100).toFixed(0)}% margin`],
    [
        ["ASW", ml(totalASW), ml(aswMargin)],
        [`${stock}× F/2 stock`, ml(totalStock), ml(stockMargin)],
        ["Fresh F/2", litres(totalFresh), litres(totalFreshMargin)]
    ]
);

dv.header(2, "S3 parent culture");

dv.table(
    ["Parameter", "Value"],
    [
        ["Nominal S3 volume", ml(nominalS3)],
        ["Actual S3 volume", actualS3 != null ? ml(actualS3) : "Not measured"],
        ["Required inoculum", ml(totalInoc)],
        ["Expected S3 remainder", ml(remainingS3)],
        ["Maximum possible flasks without reserve", maxFlasks]
    ]
);

if (actualS3 == null) {
    dv.paragraph(
        "> [!warning] Actual S3 volume not measured\n" +
        "> Calculations currently use the nominal S3 volume."
    );
}

if (remainingS3 < 0) {
    dv.paragraph(
        "> [!danger] Insufficient inoculum\n" +
        `> Additional S3 required: **${ml(Math.abs(remainingS3))}**`
    );
} else {
    dv.paragraph(
        "> [!info] Parent culture remainder\n" +
        `> Expected remaining S3: **${ml(remainingS3)}**`
    );
}

dv.header(2, "Light conditions");

dv.table(
    ["Parameter", "Value"],
    [
        ["Photoperiod", `${lightHours}L:${darkHours}D`],
        ["Irradiance", `${irradiance} µmol photons m⁻² s⁻¹`],
        ["Daily light integral", `${dli.toFixed(3)} mol m⁻² d⁻¹`],
        ["Relative to S3", `${(dli / s3DLI).toFixed(2)}×`]
    ]
);

dv.header(2, "Flask labels");

const flaskRows = [];

for (let j = 0; j < n; j++) {
    const suffix = String.fromCharCode(65 + j);

    flaskRows.push([
        `${strain}_F2_${generation}_${suffix}`,
        ml(inocVol),
        ml(freshVol),
        ml(finalVol)
    ]);
}

dv.table(
    ["Flask ID", "S3 inoculum", "Fresh F/2", "Final volume"],
    flaskRows
);

dv.header(2, "Starting biomass estimation");

const parentCells = p.s3_cells_per_ml;
const parentOD = p.s3_od750;

if (parentCells != null && parentCells > 0) {
    const cellsPerFlask = parentCells * inocVol;
    const startingCells = parentCells * inocRatio;
    const totalCells = parentCells * totalInoc;

    dv.table(
        ["Parameter", "Value"],
        [
            ["S3 cells/mL", parentCells.toExponential(3)],
            ["Starting S4 cells/mL", startingCells.toExponential(3)],
            ["Transferred cells per flask", cellsPerFlask.toExponential(3)],
            ["Total transferred cells", totalCells.toExponential(3)]
        ]
    );
} else {
    dv.paragraph("S3 cell concentration: **N/A**");
}

if (parentOD != null && parentOD > 0) {
    dv.paragraph(
        `Estimated starting OD750: **${(parentOD * inocRatio).toFixed(3)}**`
    );

    dv.paragraph(
        "This is a dilution-based estimate, not a substitute for measured Day 0 OD750."
    );
}
```

---

# Pre-scale S3 assessment

Before establishing S4, characterize the selected S3 parent culture.

## Parent culture record

| Parameter | Observation |
|---|---|
| Strain | |
| Parent culture ID | |
| Establishment date | |
| Culture age | |
| Nominal volume | 3,000 mL |
| Actual volume | |
| OD750 | |
| Cells/mL | |
| Culture color | |
| Pigmentation | |
| Bottom coverage | |
| Attachment | |
| Clumping | |
| Extracellular material | |
| Visible contamination | |
| Photograph | |
| Microscopy | |
| Notes | |

## Pre-transfer checklist

- [ ] Measure actual S3 culture volume
- [ ] Measure OD750
- [ ] Record culture color
- [ ] Assess bottom coverage
- [ ] Assess attachment
- [ ] Assess clumping
- [ ] Assess extracellular material
- [ ] Photograph culture
- [ ] Measure cells/mL if available
- [ ] Measure chlorophyll autofluorescence if available
- [ ] Perform microscopy if abnormalities are observed
- [ ] Confirm healthy maintenance culture is available

---

# Critical volume check

S3 was established at a nominal volume of **3 L**.

However, previous generations have experienced evaporation, sampling losses and biomass attachment.

Total inoculum required for five S4 flasks:

**2,587.5 mL**

Expected S3 remainder:

**Measured S3 volume − 2,587.5 mL**

## Examples

| Actual S3 volume | S4 inoculum required | S3 remainder |
|---|---:|---:|
| 3,000 mL | 2,587.5 mL | 412.5 mL |
| 2,900 mL | 2,587.5 mL | 312.5 mL |
| 2,800 mL | 2,587.5 mL | 212.5 mL |
| 2,700 mL | 2,587.5 mL | 112.5 mL |
| 2,600 mL | 2,587.5 mL | 12.5 mL |
| 2,500 mL | 2,587.5 mL | Insufficient |

## Decision rule

If insufficient S3 culture is available:

- Do not automatically sacrifice the entire parent culture.
- Confirm that a healthy maintenance culture exists.
- Reassess the number of S4 flasks.
- Record any deviation from the planned inoculum ratio.

Do not silently change the inoculum ratio between flasks.

---

# Flow-cytometry integration

S4 is operationally defined using a:

> **17.25% v/v inoculum**

When cell concentration is available:

**Transferred cells per flask = S3 cells/mL × 517.5 mL**

**Starting S4 cells/mL = S3 cells/mL × 0.1725**

**Total transferred cells = S3 cells/mL × 2,587.5 mL**

A volume-based inoculum does not necessarily represent an equivalent biomass inoculum between strains or production campaigns.

Record the actual starting cell concentration whenever possible.

---

# Materials

## Biological material

- Selected SSX0X_F2_S3 parent culture
- Corresponding healthy maintenance culture

## Medium

- Approximately 13.654 L sterile 1× F/2
- Approximately 13.381 L sterile ASW
- Approximately 273.08 mL 50× F/2 stock

## Culture vessels

- 5 × 5 L Erlenmeyer flasks
- Established sterile gas-exchange closures

## Transfer materials

- Sterile transfer vessels
- Sterile graduated cylinders or suitable volumetric equipment
- Sterile serological pipettes
- Pipette gun
- Labels
- Permanent marker
- Clean working area
- Appropriate surface disinfectant
- Culture record sheet

## Characterization equipment

- Spectrophotometer for OD750
- Suitable cuvettes
- Flow cytometer, if available
- Microscope, if required
- Camera
- PAR sensor
- Temperature monitoring equipment

---

# Flask labels

```text
SSX0X_F2_S4_A
SSX0X_F2_S4_B
SSX0X_F2_S4_C
SSX0X_F2_S4_D
SSX0X_F2_S4_E
```

Include:

```text
Strain:
Generation: S4
Establishment date:

Medium: F/2
Inoculum source: S3
Inoculum: 517.5 mL
Inoculum ratio: 17.25%
Fresh F/2: 2482.5 mL
Final volume: 3000 mL

Vessel: 5 L Erlenmeyer
Temperature: 26°C
Photoperiod: 12L:12D
Irradiance: 80 µmol photons m⁻² s⁻¹
```

---

# S4 transfer procedure

## 1. Prepare artificial seawater

Prepare approximately:

**13.381 L ASW**

According to:

[[ASW recipe]]

- [ ] Dissolve sea salts
- [ ] Verify salinity
- [ ] Sterilize according to established procedure
- [ ] Filter through 0.22 µm
- [ ] Record final available volume

---

## 2. Prepare F/2 medium

Add approximately:

**273.075 mL of 50× F/2 stock**

to the prepared sterile ASW under aseptic conditions.

Target total fresh medium:

**13,653.75 mL**

According to:

[[F2 Medium Preparation]]

Ensure all medium is available before manipulating the parent culture.

---

## 3. Prepare S4 vessels

- [ ] Prepare five sterile 5 L Erlenmeyer flasks
- [ ] Confirm flask integrity
- [ ] Label flasks A–E
- [ ] Prepare sterile closures
- [ ] Confirm incubation space is available
- [ ] Confirm temperature
- [ ] Confirm photoperiod
- [ ] Measure irradiance at flask positions

---

## 4. Inspect S3

Before transfer:

- Photograph culture.
- Record actual available volume.
- Measure OD750.
- Record culture phenotype.
- Measure cells/mL if available.
- Confirm sufficient inoculum is available.

---

## 5. Resuspend S3

Gently resuspend the parent culture.

The objective is to obtain a representative inoculum despite:

- Cell settling
- Bottom attachment
- Clumping
- Uneven biomass distribution

Avoid:

- Vortexing
- Vigorous shaking
- Excessive shear
- Unnecessary manipulation

Use gentle swirling.

Maintain a reasonably homogeneous suspension throughout inoculum distribution.

---

## 6. Distribute S3 inoculum

Transfer:

**517.5 mL S3 culture per flask**

into each of the five sterile 5 L Erlenmeyer flasks.

| Flask | Planned inoculum | Actual inoculum |
|---|---:|---:|
| S4_A | 517.5 mL | |
| S4_B | 517.5 mL | |
| S4_C | 517.5 mL | |
| S4_D | 517.5 mL | |
| S4_E | 517.5 mL | |
| Total | 2,587.5 mL | |

Gently resuspend the parent culture between transfers if substantial settling occurs.

---

## 7. Add fresh F/2

Add:

**2,482.5 mL sterile 1× F/2 per flask**

Final volume:

**3,000 mL per flask**

| Flask | Planned fresh F/2 | Actual fresh F/2 |
|---|---:|---:|
| S4_A | 2,482.5 mL | |
| S4_B | 2,482.5 mL | |
| S4_C | 2,482.5 mL | |
| S4_D | 2,482.5 mL | |
| S4_E | 2,482.5 mL | |

---

## 8. Mix

Gently swirl each flask to distribute the inoculum.

Avoid vigorous shaking.

---

## 9. Close and incubate

Apply the established sterile gas-exchange closure.

Incubate under:

- **26°C**
- **12L:12D**
- **80 µmol photons m⁻² s⁻¹**
- **Static cultivation**

Record flask positions and actual irradiance if measured.

---

## 10. Preserve S3 identity

The remaining parent culture retains its original S3 designation.

Do not automatically refill S3 to 3 L.

Record:

- Measured volume before transfer
- Total inoculum removed
- Remaining volume
- Culture condition after transfer
- Intended use of remaining culture

The remaining S3 may be used for:

- Continued monitoring
- Microscopy
- Flow cytometry
- Preliminary biochemical extraction
- Near-term harvest

---

# S4 Day 0 record

## Batch information

| Parameter | Value |
|---|---|
| Strain | |
| Establishment date | |
| Parent culture | |
| Parent OD750 | |
| Parent cells/mL | |
| Parent actual volume | |
| Total inoculum transferred | |
| Remaining S3 volume | |
| Medium preparation batch | |
| Operator | |

## Individual flask record

| Parameter | S4_A | S4_B | S4_C | S4_D | S4_E |
|---|---|---|---|---|---|
| S3 inoculum (mL) | 517.5 | 517.5 | 517.5 | 517.5 | 517.5 |
| Fresh F/2 (mL) | 2482.5 | 2482.5 | 2482.5 | 2482.5 | 2482.5 |
| Final volume (mL) | 3000 | 3000 | 3000 | 3000 | 3000 |
| OD750 | | | | | |
| Cells/mL | | | | | |
| Color | | | | | |
| Clumping | | | | | |
| Attachment | | | | | |
| Irradiance | | | | | |
| Flask position | | | | | |
| Photograph | | | | | |
| Notes | | | | | |

---

# S4 monitoring schedule

## Day 0

Establish baseline:

- OD750
- Cells/mL, if available
- Actual volume
- Culture color
- Pigmentation
- Settling
- Attachment
- Clumping
- Photograph

---

## Day 1–2

Primary objective:

**Evaluate immediate response to increased irradiance.**

Check:

- Unusual bleaching
- Color changes
- Excessive settling
- Clumping
- Attachment
- Visible contamination
- Temperature stability

Avoid unnecessary sampling if cultures appear normal.

---

## Day 3–4

Primary objective:

**Confirm successful establishment.**

- Inspect all five flasks.
- Compare culture appearance.
- Record differences between flasks.
- Photograph any abnormalities.

---

## Day 7

Perform quantitative assessment:

- OD750
- Cells/mL, if available
- Actual volume or volume estimate
- Culture phenotype
- Chlorophyll autofluorescence, if available
- Photograph

---

## Day 14

Repeat quantitative assessment.

Begin evaluating:

- Growth trajectory
- Differences between flasks
- Pigmentation stability
- Biomass accumulation
- Response to S4 light conditions

---

## After Day 14

Monitor approximately weekly unless culture behavior indicates that a shorter interval is necessary.

Do not change cultivation conditions without documenting the reason and date.

---

# Routine S4 monitoring table

| Date | Flask | Age (d) | Volume (mL) | OD750 | Cells/mL | Total cells | Color | Attachment | Clumping | Notes |
|---|---|---:|---:|---:|---:|---:|---|---|---|---|
| | S4_A | | | | | | | | | |
| | S4_B | | | | | | | | | |
| | S4_C | | | | | | | | | |
| | S4_D | | | | | | | | | |
| | S4_E | | | | | | | | | |

---

# Culture phenotype scoring

For consistent visual monitoring, use the following descriptive categories.

## Color

- Pale yellow
- Light amber
- Deep amber
- Brown
- Deep brown
- Reddish brown
- Bleached

## Bottom coverage

| Score | Description |
|---:|---|
| 0 | No visible bottom coverage |
| 1 | Less than 25% |
| 2 | 25–50% |
| 3 | 50–75% |
| 4 | More than 75% |

## Attachment after gentle swirling

| Score | Description |
|---:|---|
| 0 | No visible attachment |
| 1 | Minor attachment |
| 2 | Moderate attachment |
| 3 | Extensive attachment |
| 4 | Nearly complete persistent coverage |

## Clumping

| Score | Description |
|---:|---|
| 0 | No visible clumps |
| 1 | Few small clumps |
| 2 | Moderate clumping |
| 3 | Extensive clumping |
| 4 | Large persistent aggregates |

These scores are operational visual descriptors, not validated measurements of viability.

---

# Biomass calculations

## Total cells per flask

**Total cells = cells/mL × actual culture volume**

## Total cells per batch

**Total batch cells = sum of total cells in S4_A–E**

## Specific growth rate

During an approximately exponential growth interval:

$$
\mu = \frac{\ln(X_2)-\ln(X_1)}{t_2-t_1}
$$

Where:

- $X_1$ = initial cell concentration
- $X_2$ = final cell concentration
- $t_2-t_1$ = elapsed time in days
- $\mu$ = specific growth rate in d⁻¹

## Doubling time

$$
t_d = \frac{\ln(2)}{\mu}
$$

## Wet biomass yield

$$
Y_{wet} = \frac{m_{wet}}{V_{harvested}}
$$

Expressed as:

**g wet biomass/L harvested culture**

## Average volumetric biomass productivity

$$
P_X = \frac{X_f-X_0}{t_f-t_0}
$$

Where biomass concentrations are expressed in consistent units.

OD750-derived productivity should be reported separately from cell-count or gravimetric biomass productivity.

---

# Harvest logic

Do not define harvest by culture age alone.

Evaluate harvest readiness based on:

- OD750 trajectory
- Cell concentration
- Total recoverable biomass
- Culture volume
- Pigmentation
- Chlorophyll autofluorescence
- Microscopy
- Evidence of stationary phase
- Evidence of declining culture condition
- Intended downstream biochemical experiment

## Preliminary operational harvest target

OD750 approximately **0.6**, subject to the observed growth trajectory and culture condition.

This is a provisional operational target, not a universal harvest threshold.

The objective is:

> **Recover sufficient physiologically useful biomass for biochemical and structural characterization.**

---

# S4 harvest record

| Parameter | S4_A | S4_B | S4_C | S4_D | S4_E |
|---|---|---|---|---|---|
| Harvest date | | | | | |
| Culture age (d) | | | | | |
| Actual volume (mL) | | | | | |
| Final OD750 | | | | | |
| Final cells/mL | | | | | |
| Total cells | | | | | |
| Wet pellet mass (g) | | | | | |
| Wet biomass (g/L) | | | | | |
| Pellet color | | | | | |
| Pellet consistency | | | | | |
| Storage location | | | | | |
| Notes | | | | | |

---

# Batch pooling

The five S4 flasks belong to the same strain-specific production batch.

Nevertheless, maintain individual flask identity until harvest characterization is completed.

Before pooling, evaluate:

- Culture health
- Final OD750
- Cell concentration
- Pigmentation
- Visible contamination
- Wet biomass recovery

If one flask behaves abnormally, keep its biomass separate until the cause is investigated.

Record all pooled flask IDs.

| Pooled sample ID | Source flasks | Total volume | Total wet biomass | Intended use |
|---|---|---:|---:|---|
| | | | | |

The five flasks are parallel production vessels sharing a common parent inoculum. They should not automatically be treated as five independent biological replicates.

---

# S4 production workflow

```mermaid
flowchart TD
    A[Select one strain] --> B[Inspect S3 parent culture]
    B --> C[Measure actual volume]
    C --> D[OD750 and phenotype]
    D --> E[Cell concentration if available]
    E --> F{Sufficient inoculum?}

    F -->|No| G[Reassess production scale]
    F -->|Yes| H[Prepare fresh F/2]

    H --> I[Prepare five sterile flasks]
    I --> J[Gently resuspend S3]

    J --> K[Distribute 517.5 mL per flask]
    J --> L[Retain remaining S3]

    K --> M[Add 2482.5 mL fresh F/2]
    M --> N[Five 3 L S4 cultures]
    N --> O[12L:12D and 80 umol irradiance]

    O --> P[Day 0 characterization]
    P --> Q[Day 1-2 light response]
    Q --> R[Day 3-4 establishment]
    R --> S[Day 7 measurements]
    S --> T[Day 14 measurements]
    T --> U[Weekly monitoring]

    U --> V{Sufficient healthy biomass?}
    V -->|No| U
    V -->|Yes| W[Individual flask assessment]

    W --> X[Harvest]
    X --> Y[Wet biomass quantification]
    Y --> Z[Pooling decision]

    Z --> AA[PCP isolation]
    Z --> AB[Membrane and acpPC isolation]
    Z --> AC[Spectroscopy]
    Z --> AD[Structural characterization]
```

---

# Immediate work plan

## Before establishment

- [ ] Select production strain
- [ ] Confirm healthy maintenance culture
- [ ] Measure actual S3 volume
- [ ] Measure S3 OD750
- [ ] Assess S3 phenotype
- [ ] Update YAML properties
- [ ] Verify dynamic calculator output
- [ ] Prepare ASW
- [ ] Prepare F/2 medium
- [ ] Clean and sterilize five 5 L flasks
- [ ] Verify incubation temperature
- [ ] Verify photoperiod
- [ ] Verify irradiance
- [ ] Prepare flask labels

## Establishment

- [ ] Resuspend S3
- [ ] Distribute inoculum
- [ ] Add fresh F/2
- [ ] Record actual transferred volumes
- [ ] Record remaining S3 volume
- [ ] Complete Day 0 measurements
- [ ] Photograph all five flasks
- [ ] Place cultures in incubator
- [ ] Record establishment date

## Production

- [ ] Day 1–2 inspection
- [ ] Day 3–4 inspection
- [ ] Day 7 measurements
- [ ] Day 14 measurements
- [ ] Weekly growth monitoring
- [ ] Evaluate harvest readiness
- [ ] Prepare harvesting equipment
- [ ] Define downstream biomass allocation

---

# Key S4 definition

> **S4 = five 3 L F/2 production cultures of a single strain, grown in 5 L Erlenmeyer flasks and established using 517.5 mL (17.25%) S3 inoculum plus 2,482.5 mL fresh F/2 per flask.**

## Production summary

| Parameter | Value |
|---|---:|
| Strains per production batch | 1 |
| Number of flasks | 5 |
| Final volume per flask | 3 L |
| Total S4 volume | 15 L |
| Total S3 inoculum | 2.5875 L |
| Exact fresh F/2 | 12.4125 L |
| Fresh F/2 with 10% margin | 13.65375 L |
| Nominal S3 remainder | 412.5 mL |
| Temperature | 26°C |
| Photoperiod | 12L:12D |
| Irradiance | 80 µmol photons m⁻² s⁻¹ |
| Daily light integral | 3.456 mol m⁻² d⁻¹ |
