---
date: 2026-12-10
generation: S4
parent_generation: S3
strain: SSA03
medium: F2
status: planned
n_strains: 1
n_flasks: 5
s3_nominal_volume_ml: 3000
s3_actual_volume_ml:
s3_minimum_reserve_ml: 250
s3_od750:
s3_cells_per_ml:
s4_final_volume_ml: 3000
s4_inoculum_ratio: 0.15
s4_vessel: 5 L Erlenmeyer
vessel_capacity_ml: 5000
temperature_c: 26
photoperiod_light_h: 12
photoperiod_dark_h: 12
irradiance_umol_m2_s: 80
agitation: static
f2_stock_concentration: 50
f2_safety_factor: 0.10
asw_salt_g_per_l: 37.1
target_salinity_ppt: 32
s3_reference_irradiance: 25
s3_reference_light_h: 16
s3_reference_inoculum_ratio: 0.20
harvest_target_od750: 0.6
harvest_rcf_g: 8000
harvest_time_min: 10
harvest_temperature_c: 4
s4_start_date:
s4_harvest_date:
---

# Dino S4 Biomass Scale-Up Plan

> [!info] Dynamic production plan
> All production parameters are controlled through the Properties section.
> Modify the properties to update the calculated production plan.
> Ratios are expressed as decimal fractions.
> For example, 0.15 represents 15%.
>
> Generated tables represent planned values, not measurements.

---

# Goal

Establish a strain-specific production generation of Symbiodiniaceae for preparative biochemical and structural characterization.

Unlike previous production generations, biomass production will focus on one strain at a time.

The primary downstream applications are:

- PCP extraction
- Pigment and protein spectroscopy
- Ammonium sulfate fractionation
- SEC purification
- Membrane and thylakoid isolation
- acpPC-enriched complex isolation
- Photosystem–antenna complex isolation
- Structural characterization
- Cryo-EM sample preparation

---

# Dynamic production plan

```dataviewjs
(() => {
const p = dv.current();
// ==========================================
// 1. PROPERTY VALIDATION
// ==========================================

const requiredNumeric = [
    "n_strains",
    "n_flasks",
    "s3_nominal_volume_ml",
    "s3_minimum_reserve_ml",
    "s4_final_volume_ml",
    "s4_inoculum_ratio",
    "vessel_capacity_ml",
    "temperature_c",
    "photoperiod_light_h",
    "photoperiod_dark_h",
    "irradiance_umol_m2_s",
    "f2_stock_concentration",
    "f2_safety_factor",
    "asw_salt_g_per_l",
    "target_salinity_ppt",
    "s3_reference_irradiance",
    "s3_reference_light_h",
    "s3_reference_inoculum_ratio",
    "harvest_target_od750",
    "harvest_rcf_g",
    "harvest_time_min",
    "harvest_temperature_c"
];

const requiredText = [
    "strain",
    "generation",
    "parent_generation",
    "medium",
    "s4_vessel",
    "agitation"
];

const errors = [];

for (const key of requiredNumeric) {
    if (
        p[key] == null ||
        typeof p[key] !== "number" ||
        !Number.isFinite(p[key])
    ) {
        errors.push(`Missing or invalid numeric property: ${key}`);
    }
}

for (const key of requiredText) {
    if (
        typeof p[key] !== "string" ||
        !p[key].trim()
    ) {
        errors.push(`Missing or invalid text property: ${key}`);
    }
}

if (errors.length > 0) {
    dv.header(2, "Property configuration error");
    dv.list(errors);
    return;
}

// ==========================================
// 2. READ YAML PROPERTIES
// ==========================================

const strain = p.strain;
const generation = p.generation;
const parentGeneration = p.parent_generation;
const medium = p.medium;

const nStrains = p.n_strains;
const n = p.n_flasks;

const nominalParent = p.s3_nominal_volume_ml;
const actualParent = p.s3_actual_volume_ml;
const minimumReserve = p.s3_minimum_reserve_ml;

const finalVol = p.s4_final_volume_ml;
const ratio = p.s4_inoculum_ratio;

const vessel = p.s4_vessel;
const vesselCapacity = p.vessel_capacity_ml;

const temp = p.temperature_c;
const light = p.photoperiod_light_h;
const dark = p.photoperiod_dark_h;
const irradiance = p.irradiance_umol_m2_s;
const agitation = p.agitation;

const stock = p.f2_stock_concentration;
const margin = p.f2_safety_factor;

const saltRatio = p.asw_salt_g_per_l;
const salinity = p.target_salinity_ppt;

const oldIrradiance = p.s3_reference_irradiance;
const oldLight = p.s3_reference_light_h;
const oldRatio = p.s3_reference_inoculum_ratio;

const harvestOD = p.harvest_target_od750;
const harvestRCF = p.harvest_rcf_g;
const harvestTime = p.harvest_time_min;
const harvestTemp = p.harvest_temperature_c;

const parentCells = p.s3_cells_per_ml;
const parentOD = p.s3_od750;

// ==========================================
// 3. VALIDATE PRODUCTION PARAMETERS
// ==========================================

if (nStrains !== 1) {
    errors.push("This template requires one strain per batch.");
}

if (!Number.isInteger(n) || n < 1) {
    errors.push("n_flasks must be a positive integer.");
}

if (ratio <= 0 || ratio >= 1) {
    errors.push("Inoculum ratio must be between 0 and 1.");
}

if (finalVol <= 0) {
    errors.push("Working volume must be greater than zero.");
}

if (finalVol >= vesselCapacity) {
    errors.push("Working volume must be below vessel capacity.");
}

if (light < 0 || dark < 0 || light + dark !== 24) {
    errors.push("Photoperiod must total 24 hours.");
}

if (stock <= 1) {
    errors.push("F/2 stock concentration must exceed 1×.");
}

if (margin < 0) {
    errors.push("Preparation margin cannot be negative.");
}

if (minimumReserve < 0 || nominalParent <= 0) {
    errors.push("Invalid parent culture volume or reserve.");
}

if (irradiance < 0 || saltRatio <= 0 || salinity <= 0) {
    errors.push("Invalid irradiance, salt ratio or salinity.");
}

if (
    oldIrradiance < 0 ||
    oldLight < 0 ||
    oldLight > 24 ||
    oldRatio <= 0 ||
    oldRatio >= 1
) {
    errors.push("Invalid reference generation conditions.");
}

if (harvestOD <= 0 || harvestRCF <= 0 || harvestTime <= 0) {
    errors.push("Invalid harvest parameters.");
}

if (
    actualParent != null &&
    (
        typeof actualParent !== "number" ||
        !Number.isFinite(actualParent) ||
        actualParent < 0
    )
) {
    errors.push("Invalid actual parent culture volume.");
}

for (const key of ["s3_od750", "s3_cells_per_ml"]) {
    if (
        p[key] != null &&
        (
            typeof p[key] !== "number" ||
            !Number.isFinite(p[key]) ||
            p[key] < 0
        )
    ) {
        errors.push(`Invalid measurement: ${key}`);
    }
}

if (errors.length > 0) {
    dv.header(2, "Production configuration error");
    dv.list(errors);
    return;
}

// ==========================================
// 4. CALCULATIONS
// ==========================================

const parentID =
    `${strain}_${medium}_${parentGeneration}`;

const batchID =
    `${strain}_${medium}_${generation}`;

const parentVol =
    actualParent ?? nominalParent;

const inocVol =
    finalVol * ratio;

const freshVol =
    finalVol - inocVol;

const stockPerFlask =
    freshVol / stock;

const aswPerFlask =
    freshVol - stockPerFlask;

const totalInoc =
    inocVol * n;

const totalFresh =
    freshVol * n;

const totalFinal =
    finalVol * n;

const totalStock =
    totalFresh / stock;

const totalASW =
    totalFresh - totalStock;

const preparedFresh =
    totalFresh * (1 + margin);

const preparedStock =
    preparedFresh / stock;

const preparedASW =
    preparedFresh - preparedStock;

const saltMass =
    preparedASW / 1000 * saltRatio;

const remainingParent =
    parentVol - totalInoc;

const usableParent =
    Math.max(0, parentVol - minimumReserve);

const maxFlasks =
    Math.floor(usableParent / inocVol);

const maxFlasksWithoutReserve =
    Math.floor(parentVol / inocVol);

const requiredParentWithReserve =
    totalInoc + minimumReserve;

const headspace =
    vesselCapacity - finalVol;

const fillFraction =
    finalVol / vesselCapacity;

const expansionFactor =
    totalFinal / totalInoc;

const dli =
    irradiance * light * 3600 / 1000000;

const oldDLI =
    oldIrradiance * oldLight * 3600 / 1000000;

const lightFactor =
    oldDLI > 0 ? dli / oldDLI : null;

// ==========================================
// 5. FORMATTING FUNCTIONS
// ==========================================

const ml = x =>
    `${x.toLocaleString("en-US", {
        maximumFractionDigits: 2
    })} mL`;

const L = x =>
    `${(x / 1000).toFixed(4)} L`;

const pct = x =>
    `${(x * 100).toFixed(2)}%`;

const grams = x =>
    `${x.toFixed(2)} g`;

const sci = x =>
    x.toExponential(3);

const measured = x =>
    x == null ? "Not measured" : x;

function suffix(index) {
    let label = "";
    let i = index + 1;

    while (i > 0) {
        i--;
        label =
            String.fromCharCode(65 + i % 26)
            + label;
        i = Math.floor(i / 26);
    }

    return label;
}

const flaskIDs = Array.from(
    {length: n},
    (_, i) => `${batchID}_${suffix(i)}`
);

// ==========================================
// 6. STRAIN IDENTIFICATION
// ==========================================

const species = {
    SSA01: "Symbiodinium linucheae",
    SSA02: "Symbiodinium necroappetens",
    SSA03: "Symbiodinium pilosum",
    SSB01: "Breviolum minutum",
    SSE01: "Effrenium voratum"
};

dv.header(2, "Selected production campaign");

dv.table(
    ["Parameter", "Value"],
    [
        ["Batch ID", batchID],
        ["Strain", strain],
        ["Species", species[strain] ?? "Not registered"],
        ["Parent culture", parentID],
        ["Status", p.status ?? "Not recorded"],
        ["Number of flasks", n],
        ["Volume per flask", L(finalVol)],
        ["Total production volume", L(totalFinal)],
        ["Inoculum ratio", pct(ratio)],
        ["Volume expansion factor", `${expansionFactor.toFixed(2)}×`]
    ]
);

// ==========================================
// 7. CULTURE ARCHITECTURE
// ==========================================

dv.header(2, "Culture architecture");

let architecture = [
    `${parentID}`,
    `Available volume: ${ml(parentVol)}`,
    "│"
];

for (const id of flaskIDs) {
    architecture.push(
        `├── ${id}`,
        `│   ${ml(inocVol)} inoculum`,
        `│   + ${ml(freshVol)} fresh medium`,
        `│   = ${L(finalVol)}`,
        "│"
    );
}

architecture.push(
    `└── Parent remainder: ${ml(remainingParent)}`
);

dv.el(
    "pre",
    architecture.join("\n")
);

// ==========================================
// 8. WORKING CONDITIONS
// ==========================================

dv.header(2, "Working conditions");

dv.table(
    ["Parameter", "Condition"],
    [
        ["Medium", medium],
        ["Vessel", vessel],
        ["Number of vessels", n],
        ["Working volume", L(finalVol)],
        ["Nominal headspace", L(headspace)],
        ["Vessel fill fraction", pct(fillFraction)],
        ["Parent culture", parentID],
        ["Inoculum ratio", pct(ratio)],
        ["Temperature", `${temp}°C`],
        ["Photoperiod", `${light}L:${dark}D`],
        ["Irradiance", `${irradiance} µmol photons m⁻² s⁻¹`],
        ["Agitation", agitation],
        ["Target ASW salinity", `${salinity} ppt`],
        ["Total culture volume", L(totalFinal)]
    ]
);

// ==========================================
// 9. REFERENCE GENERATION COMPARISON
// ==========================================

dv.header(2, "Comparison with reference generation");

dv.table(
    [
        "Parameter",
        parentGeneration,
        generation
    ],
    [
        [
            "Inoculum ratio",
            pct(oldRatio),
            pct(ratio)
        ],
        [
            "Light hours/day",
            oldLight,
            light
        ],
        [
            "Dark hours/day",
            24 - oldLight,
            dark
        ],
        [
            "Irradiance (µmol m⁻² s⁻¹)",
            oldIrradiance,
            irradiance
        ],
        [
            "DLI (mol m⁻² d⁻¹)",
            oldDLI.toFixed(3),
            dli.toFixed(3)
        ]
    ]
);

if (lightFactor != null) {
    dv.paragraph(
        `Relative daily incident light dose: **${lightFactor.toFixed(2)}×**`
    );
}

if (dli > oldDLI) {
    dv.paragraph(
        "⚠ Increased daily light exposure. Monitor early pigmentation changes and possible bleaching."
    );
}

// ==========================================
// 10. PRODUCTION RECIPE
// ==========================================

dv.header(2, "Production recipe");

dv.paragraph(
    `Inoculum per flask = ${ml(finalVol)} × ${ratio} = **${ml(inocVol)}**`
);

dv.paragraph(
    `Fresh medium per flask = ${ml(finalVol)} − ${ml(inocVol)} = **${ml(freshVol)}**`
);

dv.table(
    ["Component", "Per flask", "Total batch"],
    [
        [
            `${parentGeneration} inoculum`,
            ml(inocVol),
            ml(totalInoc)
        ],
        [
            "Sterile ASW",
            ml(aswPerFlask),
            ml(totalASW)
        ],
        [
            `${stock}× F/2 stock`,
            ml(stockPerFlask),
            ml(totalStock)
        ],
        [
            "Fresh 1× F/2",
            ml(freshVol),
            ml(totalFresh)
        ],
        [
            "Final culture",
            ml(finalVol),
            ml(totalFinal)
        ]
    ]
);

// ==========================================
// 11. MEDIUM PREPARATION
// ==========================================

dv.header(2, "Medium preparation");

dv.table(
    [
        "Component",
        "Exact requirement",
        `With ${pct(margin)} margin`
    ],
    [
        [
            "ASW",
            ml(totalASW),
            ml(preparedASW)
        ],
        [
            `${stock}× F/2 stock`,
            ml(totalStock),
            ml(preparedStock)
        ],
        [
            "Fresh medium",
            ml(totalFresh),
            ml(preparedFresh)
        ]
    ]
);

dv.header(3, "ASW preparation");

dv.table(
    ["Parameter", "Required amount"],
    [
        ["Final ASW volume", L(preparedASW)],
        ["Sea salt ratio", `${saltRatio} g/L`],
        ["Estimated sea salt mass", grams(saltMass)],
        ["Target salinity", `${salinity} ppt`]
    ]
);

dv.paragraph(
    "The sea salt mass is an estimate. Verify the actual salinity before use."
);

dv.header(3, "Bench preparation recipe");

dv.list([
    `Prepare ${L(preparedASW)} artificial seawater.`,
    `Use approximately ${grams(saltMass)} sea salt.`,
    `Adjust and verify salinity at ${salinity} ppt.`,
    "Sterilize according to the established ASW procedure.",
    "Filter through a 0.22 µm membrane.",
    `Aseptically add ${ml(preparedStock)} of ${stock}× F/2 stock.`,
    `Target prepared medium volume: ${L(preparedFresh)}.`,
    `Dispense only ${ml(freshVol)} into each production flask.`,
    "Retain surplus medium separately."
]);

// ==========================================
// 12. PARENT CULTURE VOLUME CHECK
// ==========================================

dv.header(2, "Parent culture volume assessment");

dv.table(
    ["Parameter", "Value"],
    [
        ["Parent culture", parentID],
        ["Nominal volume", ml(nominalParent)],
        [
            "Actual measured volume",
            actualParent == null
                ? "Not measured"
                : ml(actualParent)
        ],
        ["Volume used for calculation", ml(parentVol)],
        ["Total required inoculum", ml(totalInoc)],
        ["Minimum desired reserve", ml(minimumReserve)],
        [
            "Required parent volume including reserve",
            ml(requiredParentWithReserve)
        ],
        ["Expected remainder", ml(remainingParent)],
        ["Maximum flasks preserving reserve", maxFlasks],
        [
            "Maximum flasks without reserve",
            maxFlasksWithoutReserve
        ]
    ]
);

if (actualParent == null) {
    dv.paragraph(
        "⚠ **PROVISIONAL:** Actual parent culture volume has not been entered. The nominal volume is being used."
    );
}

if (remainingParent < 0) {
    dv.paragraph(
        `❌ **INSUFFICIENT INOCULUM:** Additional ${ml(-remainingParent)} required to establish the planned batch.`
    );
} else if (remainingParent < minimumReserve) {
    dv.paragraph(
        `⚠ **INSUFFICIENT RESERVE:** Expected remainder is below the minimum desired reserve of ${ml(minimumReserve)}.`
    );
} else {
    dv.paragraph(
        actualParent == null
            ? "The nominal volume is sufficient, subject to measurement."
            : "✅ Measured volume is sufficient to establish the batch while preserving the desired reserve."
    );
}

// ==========================================
// 13. PARENT VOLUME SENSITIVITY
// ==========================================

dv.header(2, "Parent volume scenarios");

const scenarios = Array.from(
    {length: 6},
    (_, i) => nominalParent * (1 - i * 0.05)
);

dv.table(
    [
        "Available volume",
        "Required inoculum",
        "Remainder",
        "Assessment"
    ],
    scenarios.map(vol => {
        const remainder = vol - totalInoc;

        let assessment = "Sufficient";

        if (remainder < 0) {
            assessment = "Insufficient inoculum";
        } else if (remainder < minimumReserve) {
            assessment = "Below reserve";
        }

        return [
            ml(vol),
            ml(totalInoc),
            ml(remainder),
            assessment
        ];
    })
);

// ==========================================
// 14. STARTING BIOMASS ESTIMATION
// ==========================================

dv.header(2, "Starting biomass estimation");

dv.table(
    ["Parameter", "Value"],
    [
        ["Parent OD750", measured(parentOD)],
        [
            "Estimated starting OD750",
            parentOD == null
                ? "N/A"
                : (parentOD * ratio).toFixed(3)
        ],
        [
            "Parent cells/mL",
            parentCells == null
                ? "N/A"
                : sci(parentCells)
        ],
        [
            "Starting cells/mL",
            parentCells == null
                ? "N/A"
                : sci(parentCells * ratio)
        ],
        [
            "Cells transferred per flask",
            parentCells == null
                ? "N/A"
                : sci(parentCells * inocVol)
        ],
        [
            "Total transferred cells",
            parentCells == null
                ? "N/A"
                : sci(parentCells * totalInoc)
        ]
    ]
);

dv.paragraph(
    "These estimates assume homogeneous inoculum distribution. Verify the actual starting biomass experimentally."
);

// ==========================================
// 15. MATERIALS
// ==========================================

dv.header(2, "Batch-specific materials");

dv.table(
    ["Material", "Quantity"],
    [
        ["Parent culture", parentID],
        ["Required parent inoculum", ml(totalInoc)],
        ["Sterile culture vessels", `${n} × ${vessel}`],
        ["Sterile closures", n],
        ["Flask labels", n],
        ["Estimated sea salt", grams(saltMass)],
        ["Prepared ASW", L(preparedASW)],
        [`${stock}× F/2 stock`, ml(preparedStock)],
        ["Prepared fresh medium", L(preparedFresh)]
    ]
);

// ==========================================
// 16. FLASK DISTRIBUTION
// ==========================================

dv.header(2, "Flask distribution");

dv.table(
    [
        "Flask ID",
        "Inoculum",
        "Fresh medium",
        "Final volume"
    ],
    flaskIDs.map(id => [
        id,
        ml(inocVol),
        ml(freshVol),
        ml(finalVol)
    ])
);

// ==========================================
// 17. PRINTABLE FLASK LABELS
// ==========================================

dv.header(2, "Flask labels");

for (const id of flaskIDs) {
    const label = [
        id,
        `Parent: ${parentID}`,
        `Date: ${p.s4_start_date ?? "__________"}`,
        `Inoculum: ${ml(inocVol)} (${pct(ratio)})`,
        `Fresh F/2: ${ml(freshVol)}`,
        `Final volume: ${L(finalVol)}`,
        `Temperature: ${temp}°C`,
        `Photoperiod: ${light}L:${dark}D`,
        `Irradiance: ${irradiance} µmol m⁻² s⁻¹`,
        `Agitation: ${agitation}`
    ];

    dv.el("pre", label.join("\n"));
}

// ==========================================
// 18. DYNAMIC TRANSFER INSTRUCTIONS
// ==========================================

dv.header(2, "Batch-specific transfer instructions");

const steps = [
    `Confirm the identity of ${parentID}.`,
    `Verify that at least ${ml(requiredParentWithReserve)} is available if the desired reserve is to be preserved.`,
    `Prepare ${L(preparedFresh)} fresh sterile medium.`,
    `Prepare ${n} sterile ${vessel} vessels.`,
    "Label all vessels according to the generated flask IDs.",
    "Assess and gently resuspend the parent culture.",
    `Transfer ${ml(inocVol)} parent culture into each flask.`,
    `Add ${ml(freshVol)} fresh medium to each flask.`,
    `Confirm a final volume of ${ml(finalVol)} per flask.`,
    "Gently swirl and apply sterile gas-exchange closures.",
    `Incubate at ${temp}°C.`,
    `Maintain a ${light}L:${dark}D photoperiod.`,
    `Maintain irradiance at ${irradiance} µmol photons m⁻² s⁻¹.`,
    `Maintain ${agitation} cultivation.`,
    `Record the actual parent remainder, expected to be ${ml(remainingParent)}.`,
    "Perform Day 0 measurements."
];

dv.list(
    steps.map(
        (step, i) => `${i + 1}. ${step}`
    )
);

// ==========================================
// 19. DAY 0 PLANNED VALUES
// ==========================================

dv.header(2, "Day 0 planned values");

dv.table(
    ["Parameter", ...flaskIDs],
    [
        [
            "Inoculum",
            ...flaskIDs.map(() => ml(inocVol))
        ],
        [
            "Fresh medium",
            ...flaskIDs.map(() => ml(freshVol))
        ],
        [
            "Final volume",
            ...flaskIDs.map(() => ml(finalVol))
        ],
        [
            "Inoculum ratio",
            ...flaskIDs.map(() => pct(ratio))
        ],
        [
            "Estimated starting OD750",
            ...flaskIDs.map(() =>
                parentOD == null
                    ? "N/A"
                    : (parentOD * ratio).toFixed(3)
            )
        ],
        [
            "Estimated starting cells/mL",
            ...flaskIDs.map(() =>
                parentCells == null
                    ? "N/A"
                    : sci(parentCells * ratio)
            )
        ]
    ]
);

// ==========================================
// 20. HARVEST PARAMETERS
// ==========================================

dv.header(2, "Planned harvest conditions");

dv.table(
    ["Parameter", "Planned condition"],
    [
        ["Provisional OD750 target", harvestOD],
        ["Relative centrifugal force", `${harvestRCF} × g`],
        ["Centrifugation time", `${harvestTime} min`],
        ["Temperature", `${harvestTemp}°C`],
        ["Nominal production volume", L(totalFinal)],
        ["Number of production flasks", n]
    ]
);

dv.paragraph(
    "Harvest readiness must be assessed experimentally. OD750 alone is not a sufficient criterion."
);

// ==========================================
// 21. FINAL PRODUCTION SUMMARY
// ==========================================

dv.header(2, "Production summary");

dv.paragraph(
    `**${batchID}** consists of ${n} production flasks, each containing ${L(finalVol)} culture, established using ${ml(inocVol)} (${pct(ratio)}) parent inoculum and ${ml(freshVol)} fresh medium per flask.`
);

dv.table(
    ["Parameter", "Value"],
    [
        ["Batch", batchID],
        ["Total culture", L(totalFinal)],
        ["Total inoculum", L(totalInoc)],
        ["Fresh medium required", L(totalFresh)],
        ["Fresh medium to prepare", L(preparedFresh)],
        ["ASW to prepare", L(preparedASW)],
        ["Estimated sea salt", grams(saltMass)],
        [`${stock}× F/2 stock`, ml(preparedStock)],
        ["Expected parent remainder", ml(remainingParent)],
        ["Temperature", `${temp}°C`],
        ["Photoperiod", `${light}L:${dark}D`],
        ["Irradiance", `${irradiance} µmol m⁻² s⁻¹`],
        ["Daily light integral", `${dli.toFixed(3)} mol m⁻² d⁻¹`]
    ]
);
})();
```

---

# Available strains

| Code | Species |
|---|---|
| SSA01 | *Symbiodinium linucheae* |
| SSA02 | *Symbiodinium necroappetens* |
| SSA03 | *Symbiodinium pilosum* |
| SSB01 | *Breviolum minutum* |
| SSE01 | *Effrenium voratum* |

---

# Culture line functions

| Line | Role |
|---|---|
| Maintenance | Preserve healthy strain lineages |
| Parent production generation | Provide representative inoculum |
| Current production generation | Preparative biomass production |
| Parent remainder | Retention, monitoring or biochemical harvest |

---

# Supporting protocols

- [[ASW recipe]]
- [[F2 Medium Preparation]]
- [[Cleaning Glassware]]
- [[Autoclaving Protocol]]

---

# Pre-scale parent culture assessment

Before establishing the production batch:

- [ ] Confirm strain identity
- [ ] Confirm healthy maintenance culture
- [ ] Measure actual available culture volume
- [ ] Measure OD750
- [ ] Measure cell concentration, if available
- [ ] Assess culture color
- [ ] Assess pigmentation
- [ ] Assess bottom coverage
- [ ] Assess attachment
- [ ] Assess clumping
- [ ] Assess extracellular material
- [ ] Inspect for visible contamination
- [ ] Photograph parent culture
- [ ] Update Properties
- [ ] Verify dynamic calculator output

## Parent culture observations

| Parameter | Observation |
|---|---|
| Establishment date | |
| Culture age | |
| Color | |
| Pigmentation | |
| Bottom coverage | |
| Attachment | |
| Clumping | |
| Extracellular material | |
| Visible contamination | |
| Microscopy | |
| Photograph | |
| Notes | |

---

# Critical volume decision

The available parent volume must be measured before transfer.

Previous generations have experienced evaporation, sampling losses and substantial biomass attachment.

Use the dynamic parent culture assessment to determine whether sufficient inoculum is available.

If insufficient:

- Reduce the planned number of production flasks.
- Reassess the available inoculum.
- Confirm that a healthy maintenance culture exists.
- Document any change in the inoculum ratio.

Do not silently change the inoculum ratio between individual production flasks.

---

# General materials

## Transfer materials

- Sterile transfer vessels
- Sterile graduated cylinders
- Sterile serological pipettes
- Pipette gun
- Labels
- Permanent marker
- Sterile closures
- Appropriate surface disinfectant
- Clean working area
- Culture record sheet

## Characterization equipment

- Spectrophotometer
- Suitable cuvettes
- Flow cytometer, if available
- Microscope
- Camera
- PAR sensor
- Temperature monitoring equipment

Use the dynamically generated materials table for batch-specific quantities.

---

# Transfer procedure

Use the calculated batch-specific quantities and conditions generated above.

## 1. Prepare medium

- [ ] Prepare calculated ASW volume
- [ ] Verify salinity
- [ ] Sterilize according to established procedure
- [ ] Filter through 0.22 µm
- [ ] Add calculated F/2 stock volume
- [ ] Record medium preparation batch
- [ ] Equilibrate medium to cultivation temperature

## 2. Prepare vessels

- [ ] Clean culture vessels
- [ ] Sterilize vessels
- [ ] Prepare sterile closures
- [ ] Apply generated flask labels
- [ ] Confirm incubation space
- [ ] Verify incubation conditions

## 3. Inspect parent culture

- [ ] Measure actual volume
- [ ] Record OD750
- [ ] Record phenotype
- [ ] Collect representative sample
- [ ] Confirm sufficient inoculum

## 4. Resuspend parent culture

Gently resuspend settled and attached biomass.

The objective is to obtain the most representative inoculum possible.

Avoid:

- Vortexing
- Vigorous shaking
- Excessive shear
- Unnecessary manipulation

Maintain a reasonably homogeneous suspension throughout inoculum distribution.

## 5. Distribute inoculum

Use the generated flask distribution table.

Gently resuspend the parent culture between transfers if substantial settling occurs.

Record actual transferred volumes separately.

## 6. Add fresh medium

Add the calculated fresh medium volume to each flask.

Verify the final working volume.

The preparation safety margin must not be added to the production cultures.

## 7. Mix and close

Gently swirl each flask.

Apply the established sterile gas-exchange closure.

## 8. Incubate

Use the cultivation conditions defined in Properties.

Record individual flask positions and actual measured irradiance.

## 9. Preserve parent culture identity

Do not automatically refill the remaining parent culture to its nominal volume.

Record:

- Volume before transfer
- Total inoculum removed
- Remaining volume
- Culture condition
- Intended subsequent use

---

# Establishment record

> [!important] Permanent laboratory record
> Enter actual measurements and transferred volumes manually.
> Unlike generated tables, these records should not change when planning properties are modified.

| Parameter | Actual observation |
|---|---|
| Establishment date | |
| Operator | |
| Strain | |
| Parent culture ID | |
| Parent volume before transfer | |
| Parent OD750 | |
| Parent cells/mL | |
| Actual inoculum removed | |
| Parent volume remaining | |
| Medium preparation batch | |
| Actual temperature | |
| Actual photoperiod | |
| Actual irradiance | |
| Deviations | |

## Individual flask establishment record

Add one row per established flask.

| Flask ID | Inoculum (mL) | Fresh F/2 (mL) | Final volume (mL) | OD750 | Cells/mL | Irradiance | Position | Notes |
|---|---:|---:|---:|---:|---:|---:|---|---|
| | | | | | | | | |

---

# Monitoring schedule

## Day 0 — Baseline

- [ ] OD750
- [ ] Cells/mL, if available
- [ ] Actual volume
- [ ] Color
- [ ] Pigmentation
- [ ] Settling
- [ ] Attachment
- [ ] Clumping
- [ ] Photograph

## Day 1–2 — Early response

Inspect cultures for:

- Bleaching
- Unusual color changes
- Excessive settling
- Clumping
- Attachment
- Visible contamination
- Temperature instability

## Day 3–4 — Establishment

- [ ] Inspect all production flasks
- [ ] Compare culture appearance
- [ ] Record differences between flasks
- [ ] Photograph abnormalities

## Day 7 — Quantitative assessment

- [ ] OD750
- [ ] Cells/mL
- [ ] Culture volume
- [ ] Phenotype
- [ ] Chlorophyll autofluorescence, if available
- [ ] Photograph

## Day 14 — Growth assessment

Repeat quantitative measurements.

Evaluate:

- Growth trajectory
- Differences between flasks
- Pigmentation stability
- Biomass accumulation

## After Day 14

Monitor approximately weekly unless culture behavior indicates that a shorter interval is necessary.

Document all changes to cultivation conditions.

---

# Routine monitoring record

Add one row per flask per monitoring date.

| Date | Flask ID | Age (d) | Volume (mL) | OD750 | Cells/mL | Total cells | Color | Coverage | Attachment | Clumping | Notes |
|---|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---|
| | | | | | | | | | | | |

---

# Culture phenotype scoring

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
| 0 | No visible coverage |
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

These scores are operational descriptions, not validated measurements of viability.

---

# Biomass calculations

## Total cells

$$
N = C \times V
$$

Where:

- $N$ = total cell number
- $C$ = cells/mL
- $V$ = actual culture volume in mL

## Specific growth rate

$$
\mu = \frac{\ln(X_2)-\ln(X_1)}{t_2-t_1}
$$

Use measurements from an approximately exponential growth interval.

## Doubling time

$$
t_d = \frac{\ln(2)}{\mu}
$$

Calculate only for a positive growth rate.

## Wet pellet mass

$$
m_{wet}=m_{tube+pellet}-m_{empty\ tube}
$$

## Wet biomass yield

$$
Y_{wet}=\frac{m_{wet}}{V_{harvested}}
$$

Report in g wet biomass/L harvested culture.

## Average volumetric productivity

$$
P_X=\frac{X_f-X_0}{t_f-t_0}
$$

Use consistent biomass concentration units.

Report OD-derived, cell-count-derived and gravimetric productivity separately.

---

# Harvest decision

Do not define harvest readiness using culture age or OD750 alone.

Evaluate:

- OD750 trajectory
- Cell concentration
- Total cell number
- Recoverable biomass
- Culture volume
- Pigmentation
- Chlorophyll autofluorescence
- Microscopy
- Growth phase
- Evidence of declining culture condition
- Intended downstream experiment

Use the dynamically generated harvest parameters as provisional operational conditions.

---

# Harvest record

Add one row per harvested flask.

| Flask ID | Date | Age (d) | Volume (L) | OD750 | Cells/mL | Wet biomass (g) | Yield (g/L) | Storage | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| | | | | | | | | | |

## Centrifugation record

| Parameter | Actual condition |
|---|---|
| Centrifuge | |
| Rotor | |
| Relative centrifugal force | |
| Time | |
| Temperature | |
| Tube type | |
| Number of cycles | |

## Pellet mass record

| Tube ID | Source flask | Empty tube (g) | Tube + pellet (g) | Wet pellet (g) |
|---|---|---:|---:|---:|
| | | | | |

---

# Batch pooling

Maintain individual flask identity until harvest characterization is completed.

Before pooling, evaluate:

- Culture health
- Final OD750
- Cell concentration
- Pigmentation
- Visible contamination
- Wet biomass recovery
- Pellet appearance

If a flask behaves abnormally, keep its biomass separate.

Parallel production flasks sharing a common parent inoculum should not automatically be interpreted as independent biological replicates.

## Pooling record

| Pooled sample ID | Source flasks | Volume harvested | Wet biomass | Intended use |
|---|---|---:|---:|---|
| | | | | |

---

# Production campaign tracker

| Strain | Batch ID | Establishment date | Harvest date | Volume produced | Wet biomass | Status |
|---|---|---|---|---:|---:|---|
| SSA01 | | | | | | |
| SSA02 | | | | | | |
| SSA03 | | | | | | |
| SSB01 | | | | | | |
| SSE01 | | | | | | |

---

# Production workflow

```mermaid
flowchart TD
    A[Select production strain] --> B[Update Properties]
    B --> C[Inspect parent culture]
    C --> D[Measure available volume]
    D --> E[Update parent measurements]
    E --> F[Dynamic production calculator]

    F --> G{Sufficient inoculum?}

    G -->|No| H[Reassess production scale]
    H --> B

    G -->|Yes| I[Prepare calculated medium]
    I --> J[Prepare culture vessels]
    J --> K[Resuspend parent culture]
    K --> L[Distribute calculated inoculum]
    K --> M[Retain parent remainder]

    L --> N[Add calculated fresh medium]
    N --> O[Incubate under defined conditions]
    O --> P[Day 0 measurements]
    P --> Q[Early establishment assessment]
    Q --> R[Quantitative monitoring]

    R --> S{Sufficient healthy biomass?}
    S -->|No| R
    S -->|Yes| T[Individual flask assessment]

    T --> U[Harvest]
    U --> V[Biomass quantification]
    V --> W[Pooling decision]

    W --> X[PCP isolation]
    W --> Y[Membrane and acpPC isolation]
    W --> Z[Structural characterization]
```

---

# Immediate work plan

## Preparation

- [ ] Select strain
- [ ] Confirm healthy maintenance culture
- [ ] Assess parent culture
- [ ] Update Properties
- [ ] Verify production calculator
- [ ] Confirm sufficient inoculum
- [ ] Prepare calculated ASW volume
- [ ] Prepare calculated F/2 medium
- [ ] Prepare culture vessels
- [ ] Prepare generated flask labels
- [ ] Verify incubation conditions

## Establishment

- [ ] Resuspend parent culture
- [ ] Distribute calculated inoculum
- [ ] Add calculated fresh medium
- [ ] Record actual transferred volumes
- [ ] Record actual parent remainder
- [ ] Perform Day 0 measurements
- [ ] Photograph production cultures
- [ ] Record establishment date

## Production

- [ ] Early light-response assessment
- [ ] Day 3–4 inspection
- [ ] Day 7 measurements
- [ ] Day 14 measurements
- [ ] Weekly monitoring
- [ ] Evaluate harvest readiness
- [ ] Prepare harvesting equipment
- [ ] Define downstream biomass allocation

---

# Deviations and observations

| Date | Deviation or observation | Reason | Corrective action |
|---|---|---|---|
| | | | |

---

# Final batch assessment

## Establishment performance

## Growth performance

## Harvest performance

## Biomass quality

## Downstream biochemical suitability

## Lessons for the next production campaign

