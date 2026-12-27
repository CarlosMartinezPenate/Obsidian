---
date: 2026-12-10
generation: S4
parent_generation: S3
strains:
  - SSA03
  - SSA01
  - SSB01
  - SSE01
medium: F2
status: planned
n_flasks_per_strain: 5
s3_nominal_volume_ml: 3000
s3_minimum_reserve_ml: 250
s4_final_volume_ml: 3000
s4_inoculum_ratio: 0.15
s4_vessel: 5 L Erlenmeyer
vessel_capacity_ml: 5000
temperature_c: 27
photoperiod_light_h: 12
photoperiod_dark_h: 12
irradiance_umol_m2_s: 100
agitation: static
f2_stock_concentration: 50
f2_safety_factor: 0.1
asw_salt_g_per_l: 37.1
target_salinity_ppt: 33
s3_reference_irradiance: 25
s3_reference_light_h: 16
s3_reference_inoculum_ratio: 0.2
harvest_target_od750: 0.6
harvest_rcf_g: 8000
harvest_time_min: 10
harvest_temperature_c: 4
s4_start_date:
s4_harvest_date:
ssa03_s3_actual_volume_ml:
ssa03_s3_od750:
ssa03_s3_cells_per_ml:
---

# Dino S4 Biomass Scale-Up Plan

> [!info] Dynamic multi-strain production plan
> Select one or more strain codes in Properties. The strain count, total flasks, recipes and labels are calculated automatically. Planned values update when Properties change; manually entered laboratory records below remain permanent.

## Goal

Establish one or more separate strain-specific production groups for preparative biochemical and structural characterization: PCP extraction, pigment and protein spectroscopy, ammonium sulfate fractionation, SEC purification, membrane and thylakoid isolation, acpPC-enriched complex isolation, photosystem–antenna complex isolation and structural characterization.

## Configure the campaign

- **strains:** add or remove strain codes in the list. Each selected strain has its own parent culture, flask IDs and harvest records.
- **n_flasks_per_strain:** default number of flasks for each selected strain, not the total.
- **s4_final_volume_ml:** default working volume per flask, not the batch volume.
- **s4_inoculum_ratio:** default decimal fraction (0.15 = 15%).
- **s3_nominal_volume_ml / s3_minimum_reserve_ml:** default parent volume and desired reserve for each strain.
- Shared light, temperature, ASW and stock settings apply to all selected strains.

### Optional strain-specific Properties

Add flat Properties named with the lowercase strain code and one of the suffixes below. Leave blank or omit to use the shared default, except measured values, which remain unmeasured until entered. Replace `ssa03` with the appropriate strain code.

| Property example | Purpose |
|---|---|
| `ssa03_n_flasks` | Override flask count |
| `ssa03_final_volume_ml` | Override volume per flask |
| `ssa03_inoculum_ratio` | Override inoculum fraction |
| `ssa03_s3_nominal_volume_ml` | Override nominal parent volume |
| `ssa03_s3_minimum_reserve_ml` | Override desired parent reserve |
| `ssa03_s3_actual_volume_ml` | Measured parent volume (mL) |
| `ssa03_s3_od750` | Measured parent OD750 |
| `ssa03_s3_cells_per_ml` | Measured parent cell concentration |

Example: to produce different amounts of two strains, edit the actual Properties with a list of both strains, set the default count and add a strain-specific override as required. Changing the plan never changes measured laboratory records below.

---

# Dynamic production plan

```dataviewjs
(() => {
    try {
        const p = dv.current();
        const errors = [];
        const species = {
            SSA01: "Symbiodinium linucheae",
            SSA02: "Symbiodinium necroappetens",
            SSA03: "Symbiodinium pilosum",
            SSB01: "Breviolum minutum",
            SSE01: "Effrenium voratum"
        };

        // Frontmatter is the only source of production settings.
        // Dataview may expose lists as normal arrays or DataArrays.
        const raw = p.strains;
        const entries = Array.isArray(raw) ? raw :
            raw && typeof raw.array === "function" ? raw.array() :
            typeof raw === "string" ? [raw] : [];
        const strains = entries.map(x => String(x).trim().toUpperCase());
        if (!strains.length) errors.push("Select at least one strain in the strains property.");
        if (new Set(strains).size !== strains.length) errors.push("Duplicate strain codes are not allowed.");
        for (const s of strains) {
            if (!Object.prototype.hasOwnProperty.call(species, s)) {
                errors.push("Unknown strain code: " + s);
            }
        }

        function number(key, rule, description, optional = false) {
            const x = p[key];
            if (optional && (x == null || x === "")) return null;
            if (typeof x !== "number" || !Number.isFinite(x) || !rule(x)) {
                errors.push(key + ": " + description);
                return null;
            }
            return x;
        }
        function word(key) {
            const x = p[key];
            if (typeof x !== "string" || !x.trim()) {
                errors.push(key + ": enter a non-empty text value.");
                return "";
            }
            return x.trim();
        }
        const pos = x => x > 0;
        const nonneg = x => x >= 0;
        const positiveInt = x => Number.isInteger(x) && x > 0;
        const fraction = x => x > 0 && x < 1;
        const hours = x => x >= 0 && x <= 24;
        const any = () => true;

        const generation = word("generation");
        const parentGeneration = word("parent_generation");
        const medium = word("medium");
        const vessel = word("s4_vessel");
        const agitation = word("agitation");
        const capacity = number("vessel_capacity_ml", pos, "enter a positive vessel capacity in mL.");
        const defaultCount = number("n_flasks_per_strain", positiveInt, "enter a positive integer.");
        const defaultVol = number("s4_final_volume_ml", x => x > 0 && x < capacity, "enter the working volume PER FLASK, below vessel capacity.");
        const defaultRatio = number("s4_inoculum_ratio", fraction, "enter a decimal fraction, e.g. 0.15 for 15%.");
        const defaultParent = number("s3_nominal_volume_ml", pos, "enter a positive nominal volume per strain.");
        const defaultReserve = number("s3_minimum_reserve_ml", nonneg, "enter a nonnegative reserve per strain.");
        const temp = number("temperature_c", any, "enter a numeric temperature.");
        const light = number("photoperiod_light_h", hours, "enter 0–24 hours.");
        const dark = number("photoperiod_dark_h", hours, "enter 0–24 hours.");
        if (light != null && dark != null && Math.abs(light + dark - 24) > 1e-8) {
            errors.push("Photoperiod must total 24 hours.");
        }
        const irradiance = number("irradiance_umol_m2_s", nonneg, "enter a nonnegative irradiance.");
        const stock = number("f2_stock_concentration", x => x > 1, "enter a stock dilution factor greater than 1.");
        const margin = number("f2_safety_factor", nonneg, "enter a nonnegative decimal fraction.");
        const salt = number("asw_salt_g_per_l", pos, "enter a positive salt mass per litre.");
        const salinity = number("target_salinity_ppt", pos, "enter a positive salinity.");
        const oldIrradiance = number("s3_reference_irradiance", nonneg, "enter a nonnegative reference irradiance.");
        const oldLight = number("s3_reference_light_h", hours, "enter 0–24 hours.");
        const oldRatio = number("s3_reference_inoculum_ratio", fraction, "enter a decimal fraction, e.g. 0.20 for 20%.");
        const harvestOD = number("harvest_target_od750", pos, "enter a positive provisional OD750 target.");
        const harvestRCF = number("harvest_rcf_g", pos, "enter a positive relative centrifugal force.");
        const harvestTime = number("harvest_time_min", pos, "enter a positive duration.");
        const harvestTemp = number("harvest_temperature_c", any, "enter a numeric temperature.");
        if (medium.toUpperCase() !== "F2") errors.push("This medium calculator is configured for F/2; medium must be F2.");

        // Optional flat properties are compatible with Obsidian's Properties editor.
        // E.g. ssa03_n_flasks overrides n_flasks_per_strain for SSA03 only.
        function override(s, field, fallback, rule, description) {
            const x = number(s.toLowerCase() + "_" + field, rule, description, true);
            return x == null ? fallback : x;
        }
        const configs = strains.map(s => ({
            strain: s,
            parentID: s + "_" + medium + "_" + parentGeneration,
            batchID: s + "_" + medium + "_" + generation,
            n: override(s, "n_flasks", defaultCount, positiveInt, "enter a positive integer."),
            vol: override(s, "final_volume_ml", defaultVol, x => x > 0 && x < capacity, "enter working volume per flask, below vessel capacity."),
            ratio: override(s, "inoculum_ratio", defaultRatio, fraction, "enter a decimal fraction between 0 and 1."),
            nominal: override(s, "s3_nominal_volume_ml", defaultParent, pos, "enter a positive nominal volume."),
            reserve: override(s, "s3_minimum_reserve_ml", defaultReserve, nonneg, "enter a nonnegative reserve."),
            actual: override(s, "s3_actual_volume_ml", null, nonneg, "enter measured volume in mL."),
            od: override(s, "s3_od750", null, nonneg, "enter measured OD750."),
            cells: override(s, "s3_cells_per_ml", null, nonneg, "enter measured cells per mL.")
        }));

        if (errors.length) {
            dv.header(2, "Production configuration error");
            dv.list(errors);
            return;
        }

        const fmt = x => x.toLocaleString("en-US", {maximumFractionDigits: 3});
        const ml = x => fmt(x) + " mL";
        const L = x => (x / 1000).toFixed(4) + " L";
        const pct = x => (x * 100).toFixed(2) + "%";
        const grams = x => x.toFixed(2) + " g";
        const sci = x => x == null ? "Not measured" : x.toExponential(3);
        const od = x => x == null ? "Not measured" : x.toFixed(3);
        const dateText = x => x == null ? "Not recorded" :
            typeof x.toISODate === "function" ? x.toISODate() : String(x);
        function suffix(i) {
            let s = "";
            for (let k = i + 1; k > 0; k = Math.floor((k - 1) / 26)) {
                s = String.fromCharCode(65 + (k - 1) % 26) + s;
            }
            return s;
        }

        const plans = configs.map(c => {
            const inoc = c.vol * c.ratio;
            const fresh = c.vol - inoc;
            const totalInoc = inoc * c.n;
            const totalFresh = fresh * c.n;
            const parent = c.actual == null ? c.nominal : c.actual;
            const remainder = parent - totalInoc;
            const maxFlasks = Math.floor(Math.max(0, parent - c.reserve) / inoc + 1e-9);
            const status = remainder < -1e-9 ? "INSUFFICIENT INOCULUM" :
                remainder + 1e-9 < c.reserve ? "BELOW RESERVE" :
                c.actual == null ? "PROVISIONAL — measure parent" : "Sufficient measured volume";
            return Object.assign({}, c, {
                inoc, fresh, totalInoc, totalFresh, parent, remainder, maxFlasks, status,
                totalFinal: c.vol * c.n,
                exactStock: totalFresh / stock,
                exactASW: totalFresh * (1 - 1 / stock),
                ids: Array.from({length: c.n}, (_, i) => c.batchID + "_" + suffix(i))
            });
        });

        const sum = key => plans.reduce((a, c) => a + c[key], 0);
        const totalFlasks = sum("n");
        const totalFinal = sum("totalFinal");
        const totalInoc = sum("totalInoc");
        const totalFresh = sum("totalFresh");
        const totalStock = totalFresh / stock;
        const totalASW = totalFresh - totalStock;
        const preparedFresh = totalFresh * (1 + margin);
        const preparedStock = preparedFresh / stock;
        const preparedASW = preparedFresh - preparedStock;
        const saltMass = preparedASW / 1000 * salt;
        const dli = irradiance * light * 3600 / 1000000;
        const oldDLI = oldIrradiance * oldLight * 3600 / 1000000;

        dv.header(2, "Production campaign");
        dv.paragraph("**" + strains.length + " selected strain(s) · " + totalFlasks + " flasks · " + L(totalFinal) + "**");
        dv.table(["Strain / batch", "Species", "Flasks", "Volume/flask", "Total culture", "Inoculum ratio"], plans.map(c => [
            c.batchID, species[c.strain], c.n, ml(c.vol), L(c.totalFinal), pct(c.ratio)
        ]));
        dv.paragraph("Status: " + (p.status || "Not recorded") + " | Planned start: " + dateText(p.s4_start_date) + " | Planned harvest: " + dateText(p.s4_harvest_date));

        dv.header(2, "Parent culture feasibility — check each strain");
        dv.table(["Parent", "Available", "Basis", "Required inoculum", "Reserve target", "Remainder", "Max flasks preserving reserve", "Assessment"],
            plans.map(c => [c.parentID, ml(c.parent), c.actual == null ? "Nominal" : "Measured",
                ml(c.totalInoc), ml(c.reserve), ml(c.remainder), c.maxFlasks, c.status]));
        const blocked = plans.filter(c => c.remainder + 1e-9 < c.reserve || c.remainder < -1e-9);
        const unmeasured = plans.filter(c => c.actual == null);
        if (blocked.length) {
            dv.paragraph("❌ **HOLD — revise the following strain plans before transfer:** " + blocked.map(c => c.strain).join(", "));
        }
        if (unmeasured.length) {
            dv.paragraph("⚠ **Provisional calculations:** measure actual parent volume for " + unmeasured.map(c => c.strain).join(", ") + ".");
        }
        if (!blocked.length && !unmeasured.length) dv.paragraph("✅ All measured parent volumes satisfy the planned inoculum and reserve.");
        dv.paragraph("Inocula are strain-specific and cannot be substituted between strains. The combined inoculum total is a logistical quantity only.");

        dv.header(2, "Working conditions");
        dv.table(["Parameter", "Condition"], [
            ["Medium", "F/2"], ["Vessel", vessel + " (" + ml(capacity) + " nominal)"],
            ["Temperature", temp + "°C"], ["Photoperiod", light + "L:" + dark + "D"],
            ["Irradiance", irradiance + " µmol photons m⁻² s⁻¹"], ["Agitation", agitation],
            ["ASW salinity target", salinity + " ppt"], ["Daily light integral", dli.toFixed(3) + " mol m⁻² d⁻¹"]
        ]);
        dv.table(["Strain", "Working volume/flask", "Nominal headspace", "Fill fraction", "Expansion factor"],
            plans.map(c => [c.strain, ml(c.vol), ml(capacity - c.vol), pct(c.vol / capacity), (1 / c.ratio).toFixed(2) + "×"]));

        dv.header(2, "Comparison with reference generation");
        dv.table(["Parameter", parentGeneration, generation], [
            ["Inoculum ratio", pct(oldRatio), plans.map(c => c.strain + ": " + pct(c.ratio)).join("; ")],
            ["Photoperiod", oldLight + "L:" + (24 - oldLight) + "D", light + "L:" + dark + "D"],
            ["Irradiance (µmol m⁻² s⁻¹)", oldIrradiance, irradiance],
            ["DLI (mol m⁻² d⁻¹)", oldDLI.toFixed(3), dli.toFixed(3)]
        ]);
        if (oldDLI > 0) dv.paragraph("Relative daily incident light exposure: **" + (dli / oldDLI).toFixed(2) + "×**.");
        if (dli > oldDLI) dv.paragraph("Monitor early pigmentation changes and possible bleaching after the increase in light exposure.");

        dv.header(2, "Per-strain production recipes");
        dv.table(["Strain", "Flasks", "Inoculum/flask", "Fresh F/2/flask", "ASW/flask", stock + "× stock/flask"],
            plans.map(c => [c.strain, c.n, ml(c.inoc), ml(c.fresh), ml(c.fresh * (1 - 1 / stock)), ml(c.fresh / stock)]));
        dv.table(["Strain", "Total inoculum", "Total fresh F/2", "ASW (exact)", stock + "× stock (exact)", "Total culture"],
            plans.map(c => [c.strain, ml(c.totalInoc), ml(c.totalFresh), ml(c.exactASW), ml(c.exactStock), L(c.totalFinal)])
              .concat([["ALL STRAINS", ml(totalInoc), ml(totalFresh), ml(totalASW), ml(totalStock), L(totalFinal)]]));
        dv.header(2, "Combined medium preparation");
        dv.table(["Component", "Exact requirement", "With " + pct(margin) + " preparation margin"], [
            ["ASW", ml(totalASW), ml(preparedASW)],
            [stock + "× F/2 stock", ml(totalStock), ml(preparedStock)],
            ["Fresh 1× F/2", ml(totalFresh), ml(preparedFresh)],
            ["Estimated sea salt", grams(totalASW / 1000 * salt), grams(saltMass)]
        ]);
        dv.paragraph("Salt estimate uses " + salt + " g/L ASW; measure salinity rather than assuming the salt mass achieves the target.");
        dv.list([
            "Prepare " + L(preparedASW) + " ASW with approximately " + grams(saltMass) + " sea salt; verify " + salinity + " ppt.",
            "Follow the established ASW preparation and sterilization procedure, including 0.22 µm filtration.",
            "Aseptically add " + ml(preparedStock) + " of " + stock + "× F/2 stock after filtration.",
            "Target fresh medium: " + L(preparedFresh) + ". Dispense only the planned exact amounts; retain the margin separately."
        ]);

        dv.header(2, "Culture architecture and flask distribution");
        const distribution = [];
        const labels = [];
        for (const c of plans) {
            dv.header(3, c.batchID);
            dv.paragraph(c.parentID + " → " + c.n + " × " + L(c.vol) + "; planned parent remainder: " + ml(c.remainder));
            for (const id of c.ids) {
                distribution.push([id, c.parentID, ml(c.inoc), ml(c.fresh), ml(c.vol)]);
                labels.push([id, c.parentID, dateText(p.s4_start_date), pct(c.ratio), ml(c.inoc), ml(c.fresh), ml(c.vol)]);
            }
        }
        dv.table(["Flask ID", "Parent ID", "Inoculum", "Fresh F/2", "Final volume"], distribution);
        dv.header(2, "Flask labels");
        dv.table(["Flask ID", "Parent", "Planned start", "Inoculum ratio", "Inoculum", "Fresh F/2", "Final volume"], labels);
        dv.paragraph("Shared label conditions: " + temp + "°C; " + light + "L:" + dark + "D; " + irradiance + " µmol photons m⁻² s⁻¹; " + agitation + ".");

        dv.header(2, "Starting biomass estimates");
        dv.table(["Strain", "Parent OD750", "Estimated start OD750", "Parent cells/mL", "Start cells/mL", "Cells transferred/flask"],
            plans.map(c => [c.strain, od(c.od), od(c.od == null ? null : c.od * c.ratio),
                sci(c.cells), sci(c.cells == null ? null : c.cells * c.ratio), sci(c.cells == null ? null : c.cells * c.inoc)]));
        dv.paragraph("Dilution estimates assume a representative, homogeneous inoculum. Verify Day 0 measurements.");

        dv.header(2, "Batch materials");
        dv.table(["Material", "Quantity"], [
            ["Culture vessels", totalFlasks + " × " + vessel], ["Closures", totalFlasks], ["Labels", totalFlasks],
            ["Parent inocula (separate strains)", ml(totalInoc)], ["ASW", L(preparedASW)],
            ["Estimated sea salt", grams(saltMass)], [stock + "× F/2 stock", ml(preparedStock)],
            ["Prepared 1× F/2", L(preparedFresh)]
        ]);

        dv.header(2, "Batch-specific transfer plan");
        if (blocked.length || unmeasured.length) dv.paragraph("**Planning only:** resolve the parent-volume checks above before transferring.");
        dv.list(plans.map(c => c.strain + ": verify at least " + ml(c.totalInoc + c.reserve) +
            " of " + c.parentID + " to preserve the reserve; prepare " + c.n +
            " labeled vessels and distribute " + ml(c.inoc) + " of its own parent plus " +
            ml(c.fresh) + " fresh F/2 per flask."));
        dv.paragraph("Handle strains independently; keep parent and production IDs separate, record actual transfers and incubate under the working conditions above.");

        dv.header(2, "Day 0 planned values");
        dv.table(["Flask ID", "Final volume", "Inoculum ratio", "Est. OD750", "Est. cells/mL"],
            plans.flatMap(c => c.ids.map(id => [id, ml(c.vol), pct(c.ratio),
                od(c.od == null ? null : c.od * c.ratio), sci(c.cells == null ? null : c.cells * c.ratio)])));

        dv.header(2, "Provisional harvest conditions");
        dv.table(["Parameter", "Condition"], [
            ["OD750 target", harvestOD], ["Relative centrifugal force", harvestRCF + " × g"],
            ["Duration", harvestTime + " min"], ["Temperature", harvestTemp + "°C"],
            ["Nominal volume across strains", L(totalFinal)]
        ]);
        dv.paragraph("Assess harvest readiness separately for each strain and flask. Do not pool different strains.");

        dv.header(2, "Production summary");
        dv.table(["Parameter", "Value"], [
            ["Selected strains", strains.join(", ")], ["Number of strains", strains.length], ["Total flasks", totalFlasks],
            ["Total culture volume", L(totalFinal)], ["Total separate parent inocula", L(totalInoc)],
            ["Fresh F/2 needed", L(totalFresh)], ["Fresh F/2 to prepare", L(preparedFresh)],
            ["ASW to prepare", L(preparedASW)], [stock + "× F/2 stock", ml(preparedStock)],
            ["Estimated salt", grams(saltMass)], ["Photoperiod", light + "L:" + dark + "D"],
            ["Irradiance", irradiance + " µmol photons m⁻² s⁻¹"], ["DLI", dli.toFixed(3) + " mol m⁻² d⁻¹"]
        ]);
    } catch (e) {
        dv.paragraph("DataviewJS execution error: " + String(e));
    }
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

Repeat this assessment for every selected strain before establishing its production group:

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

Duplicate this record for each selected strain; record its strain and parent ID.

| Parameter | Observation |
|---|---|
| Strain / parent ID | |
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

The available parent volume must be measured separately for each strain before transfer. Use only its own inoculum; do not pool or substitute parent cultures.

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

Repeat steps 3–9 independently for each selected strain.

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

Use the generated flask distribution table. Work with one parent strain at a time and prevent cross-contamination.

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

Duplicate the above establishment record for each selected strain.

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

Maintain individual flask identity until harvest characterization is completed. Pool only compatible flasks of the same strain; never combine different strains unless a separate mixed-strain experiment is explicitly intended.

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
    A[Select production strains] --> B[Update Properties]
    B --> C[Inspect each parent culture]
    C --> D[Measure available volume]
    D --> E[Update parent measurements]
    E --> F[Dynamic production calculator]

    F --> G{Each parent sufficient?}

    G -->|No| H[Reassess production scale]
    H --> B

    G -->|Yes| I[Prepare calculated medium]
    I --> J[Prepare culture vessels]
    J --> K[Resuspend each parent separately]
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
    V --> W[Pooling within each strain]

    W --> X[PCP isolation]
    W --> Y[Membrane and acpPC isolation]
    W --> Z[Structural characterization]
```

---

# Immediate work plan

## Preparation

- [ ] Select strain or strains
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

