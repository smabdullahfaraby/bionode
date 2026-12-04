# BioNode · Evidence log

This page separates **what has been built and measured** from **what is designed or estimated**. A claim moves from "planned" to "done" only when its evidence is linked here: a date, the test method, the raw data and who checked it.

*Last updated: 28 November 2026*

**Status key:** ✅ done · 🔄 in progress · ⏳ planned

---

## 1. Milestones

| Date | Milestone | Status | Evidence |
|---|---|---|---|
| Nov 2026 | Process design for six feedstocks | ✅ Design only | Summary in the [project brief](docs/BioNode_Project_Brief.pdf) |
| Nov 2026 | Node cost model from published co-digestion yields | ✅ Estimate | Shared under NDA |
| Nov 2026 | BioNode OS dashboard and control logic on simulated data | ✅ Working software (simulated data) | [`BioNode_OS_Dashboard.html`](BioNode_OS_Dashboard.html) |
| 2027 | **Step 1:** bench reactor with sensors; a biochemist joins | ⏳ | Will add photos and daily data (B1–B3) |
| 2027 | Stable blend on changing feedstock for 28 days | ⏳ | Test B1 |
| 2027 | **Step 2 (MVP):** full chain to a filled 200-bar cylinder | ⏳ | Tests B4–B6 |
| 2028–2029 | Node-1 on a waste contract; licences filed | ⏳ | |

## 2. Test plan

Each test has a method and a pass rule written **before** the test is run.

| ID | What is tested | Method | Passes when | Status |
|---|---|---|---|---|
| B1 | Reactor stability on changing feedstock | Bench reactor fed a changing blend of the six wastes; daily pH, FOS/TAC, temperature and gas volume | Stable digestion for 28 days with no acid crash | ⏳ |
| B2 | Gas quality and yield | Gas analyser for methane, CO₂ and H₂S; gas volume per kg of volatile solids | Measured yield and composition, compared with the estimates | ⏳ |
| B3 | Early warning on real data | BioNode OS reads the real sensors; a souring event is induced or observed | The warning comes before the reactor fails, and the correction is logged | ⏳ |
| B4 | Upgrading | Methane content after upgrading | Meets the applicable vehicle-CNG quality standard | ⏳ |
| B5 | Compression and filling | Fill a 200-bar cylinder under the Department of Explosives and BSTI rules | Safe, legal filling, with the procedure recorded | ⏳ |
| B6 | Energy balance | Measure the energy used for heating, mixing and compression against the energy produced | Net energy and compressor cost measured | ⏳ |
| B7 | Bio-fertiliser | Laboratory analysis of the digestate | Nutrient content and safety are known | ⏳ |

## 3. Measured results

**None yet.** No reactor has been built and nothing has been measured. Each result will be added here with its date, method, a link to the raw data (in `evidence/data/`), photos, and who checked it.

## 4. Design figures and estimates (not measured)

| Figure | Type |
|---|---|
| About 2 tonnes of waste a day per node, in about two shipping containers | Design capacity |
| About 80 Nm³ of BioCNG a day per node (up to about 29,200 Nm³ a year at 365 operating days; about 26,800 at 335) | Estimate from published co-digestion yields |
| 200 bar | Design pressure |
| BioCNG sold at about 10% below the CNG pump price | Business plan |
| Waste fees and fertiliser cover most (over 80%) of a node's running cost | Cost model estimate |
| About 300 nodes of 2 tonnes → about 600 tonnes of waste and about 24,000 Nm³ of fuel a day | Scenario |
| Every value on the BioNode OS dashboard | Simulated |

## 5. Not yet verified

- Whether one reactor stays stable on a changing mix of the six wastes
- Real gas yield and methane content
- Whether BioNode OS detects and corrects a souring reactor on real data
- The energy balance and compressor cost
- Licensing timelines for 200-bar gas
- Fertiliser quality and its market price
