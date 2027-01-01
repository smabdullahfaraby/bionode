> ✅ **This is the official BioNode repository** · [github.com/smabdullahfaraby/bionode](https://github.com/smabdullahfaraby/bionode) · Website: [smabdullahfaraby.github.io/bionode](https://smabdullahfaraby.github.io/bionode/)

<p align="center">
  <img src="photos/bionode_logo.png" alt="BioNode" height="110">
</p>

<h3 align="center">Waste in. Vehicle fuel and fertiliser out.</h3>

<p align="center">
  A containerised micro-refinery designed to turn six kinds of organic waste into vehicle-grade biomethane (BioCNG) and bio-fertiliser, with software doing the chemist's job.<br>
  Selected for the <b>Bangladesh Innovates pavilion at CES 2027</b> (Las Vegas, 6–9 January 2027) · Innovation 3 of 16 · BEAR Summit 2026, CES Pavilion Top 10
</p>

<p align="center">
  <a href="https://smabdullahfaraby.github.io/bionode/"><b>🌐 Document room</b></a> ·
  <a href="https://smabdullahfaraby.github.io/bionode/BioNode_OS_Dashboard.html"><b>📊 BioNode OS dashboard (live demo, simulated data)</b></a> ·
  <a href="https://smabdullahfaraby.github.io/bionode/usa/"><b>🇺🇸 BioNode for the USA</b></a> ·
  <a href="docs/BioNode_Project_Brief.pdf"><b>📄 Project brief</b></a> ·
  <a href="https://smabdullahfaraby.github.io/bionode/#film"><b>🎬 Film (2 min 27 s)</b></a>
</p>

![BioNode OS dashboard, running on simulated data](photos/BioNode_OS_dashboard.png)
<p align="center"><sub>BioNode OS dashboard. <b>Simulation only: not connected to real equipment.</b> No node has been built yet.</sub></p>

---

## The film

A 2-minute-27-second animated film explains BioNode: the waste problem, why biogas plants failed before, one two-container node taking about 2 tonnes of waste a day, the four steps (blend, digest, clean, compress) and the business model. Watch it on the [website](https://smabdullahfaraby.github.io/bionode/#film) or download [`video/BioNode_CES2027_film_v3_720p.mp4`](video/BioNode_CES2027_film_v3_720p.mp4). English subtitles: [`video/BioNode_CES2027_film_v3_EN.srt`](video/BioNode_CES2027_film_v3_EN.srt). The film is an animated illustration of the design; BioNode OS is shown on simulated data.

## The problem

Bangladesh imports more of its fuel every year, while the material to make fuel rots in markets and canals or is burned in fields.

| | |
|---|---|
| **36%** of the gas in the national grid was imported LNG in FY 2025-26 (provisional) | [Petrobangla, via Bonik Barta](https://en.bonikbarta.com/business/9FVioHqD7L1jXJe0) |
| **30%+** of inland waterways are choked by water hyacinth | Team estimate; source to be added |
| **Millions of tonnes** of rice straw are burned every season | Team estimate; source to be added |
| **Thousands of tonnes** of market waste rot in Dhaka every day | Team estimate; source to be added |

**Why biogas failed before:** plants were built for one kind of waste. When the season changed or a supplier left, the reactor's chemistry drifted, acid built up and the plant stopped.

## The solution

One machine that does not care what it is fed. BioNode blends whatever waste arrives that day, and its software, **BioNode OS**, re-tunes the blend so the reactor stays healthy.

![From six wastes to fuel and fertiliser](photos/BioNode_process_six_wastes_to_fuel.png)

## Features

- **Omnivorous:** six waste streams (market waste, rice straw, water hyacinth, banana stem, poultry litter and dung, agro-mill waste) in one reactor
- **Software replaces the chemist:** BioNode OS reads acidity, temperature, gas quality and flow continuously and adjusts the blend
- **Early warning:** spots a souring reactor before it fails, and corrects the feed
- **Vehicle-grade output:** gas upgraded to methane and compressed to 200 bar
- **Sited at the waste:** containerised and fabricated in Bangladesh, placed at a market gate, mill yard or terminal
- **Paid to take the waste:** markets and mills pay a collection fee, and the node sells fuel and fertiliser

## Design figures (estimates)

| | |
|---|---|
| Waste per node | about 2 tonnes a day, in about two shipping containers |
| BioCNG per node | about 80 Nm³ a day; up to about 29,200 Nm³ a year at 365 operating days, about 26,800 Nm³ at 335 days (Nm³ = at atmospheric pressure, before compression) |
| Fuel pressure | 200 bar |
| Co-product | Bio-fertiliser from the digestate |

These are engineering estimates from published co-digestion yields. They will be replaced with measured data from the prototype reactor.

## Working today vs. planned

| Part | Status |
|---|---|
| BioNode OS dashboard and control logic | ✅ **Working software**, on simulated data only |
| Process design for six feedstocks | 📐 **Design** |
| Node cost model | 📊 **Estimate** from published yields |
| Prototype (bench) reactor | 🔧 **Being built**; not finished |
| Full chain to a filled 200-bar cylinder | ⏳ **Planned** |
| Node-1 on a waste contract | ⏳ **Planned** |

Progress, test methods and results are tracked in **[EVIDENCE.md](EVIDENCE.md)**.

## Technology

| Part | Technology |
|---|---|
| **Process** | Collection and shredding (rice straw and banana stem) → blending → anaerobic digestion → gas upgrading → multi-stage compression to 200 bar |
| **BioNode OS** | Real-time sensing, edge control that keeps running through power cuts, early warning, blend optimisation, gas forecasting, energy management and predictive maintenance |
| **Dashboard demo** | A single HTML file that runs in any browser, on simulated reactor data |
| **Safety and licensing** | 200-bar gas under the Department of Explosives and BSTI licensing pathway |

## Try it

**Online:** open the [document room](https://smabdullahfaraby.github.io/bionode/) or the [BioNode OS dashboard](https://smabdullahfaraby.github.io/bionode/BioNode_OS_Dashboard.html).

### Demo guide (2 minutes)

1. Press **▶ Start simulation**. Simulated feed, digestion, gas cleaning and compression values begin to move.
2. Look at the **six-waste blend**: the planned control logic holds the carbon-to-nitrogen ratio as the simulated mix changes.
3. Press **Inject: pH drop (souring)**. The decision log shows how BioNode OS is designed to spot the problem, cut the feed and bring the reactor back.
4. Try the other faults: **H₂S surge**, **feed contamination** and **temperature spike**.

Everything on the dashboard is simulated. It is not connected to any reactor.

**Offline:** click **Code → Download ZIP**, unzip it, and open `index.html` or `BioNode_OS_Dashboard.html` in a browser. No installation is needed.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | Document room (published with GitHub Pages) |
| `BioNode_OS_Dashboard.html` | BioNode OS dashboard demo on simulated data |
| `docs/BioNode_US_Flyer.pdf` | Flyer for the USA, 2 pages (17 December 2026), offered on the USA page. Source in the Birikkhi repo: `ces27/v3/source/flyer-bionode-us-v4.html` |
| `docs/BioNode_Station_Card_A5_US.pdf` | CES station card for the USA, A5, with a QR code to the USA page (17 December 2026). Source in the Birikkhi repo: `ces27/v3/source/station-card-bionode-us-v4.html` |
| `usa/` | Page for US farms, food businesses and towns (17 December 2026): which US wastes fit (five of the six, banana stem swapped for fruit and vegetable culls), what changes for a US node, status. Linked as "USA" in the top menu. Nothing is running in the US yet |
| `story/` | Scroll story page (trial, 8 December 2026), linked as "Story" in the top menu. Built with ScrollCraft; source in the Birikkhi repo, `ces27/bionode_scroll_site/` |
| `docs/BioNode_CES2027_Product_Information.pdf` | CES 2027 product information sheet (2 pages) |
| `docs/BioNode_Project_Brief.pdf` | Project brief, version 3.1 (7 pages) |
| `docs/BioNode_Flyer.pdf`, `docs/BioNode_Flyer.png` | One-page flyer |
| `EVIDENCE.md` | Evidence log: milestones, test plan, measured results and what is not yet verified |
| `photos/` | Logos, process diagram and dashboard screenshot |
| `assets/` | Fonts and images used by the document room |

## Status

**Done:** the process design for six feedstocks, a node cost model built from published yields, and BioNode OS running on simulated reactor data.
**Next:** finishing the first prototype reactor, which is being built now. **No reactor has been built yet**, and nothing has been measured on a real reactor.

## Roadmap

| Years | Stage | What |
|---|---|---|
| 2027 | Prove | CES 2027; a bench reactor with measured data; the full chain to a filled 200-bar cylinder |
| 2028–2029 | Cluster | Node-1 on a waste contract; a Dhaka pilot |
| 2030–2032 | Fleet | Nodes across Bangladesh; BioNode OS licensed to other operators |
| 2033–2036 | Export | Nodes for countries with the same problem |

## Business model

About half from **BioCNG fuel**, sold on site at about 10% below the CNG pump price (planned), and about half from **waste-collection fees and bio-fertiliser**. Later: BioNode OS licensing, node export and carbon credits.

## Team

## Founding Team

- **Mohammed Towhiduzzaman** — Lead Founder, Managing Director & CTO
- **S.M. Abdullah** — Co-founder, Chairman & COO
- **Abir Chowdhury** — Co-founder & CPO (originator of the idea)
- **M K Fahim Shahariar** ([mkfahim](https://github.com/mkfahim)) — Founding Team Member
- **Nayeem** — Founding Team Member
- **Tanzil Ehsan** — US Representative
- **Kazi Riasat Alvee** — Founding Team Member
- **Md Tasfique Noor** — Founding Team Member
- **Zahid Hasan** — Founding Team Member

The founding team has academic backgrounds from **Aalborg University, KUET, AIUB, IIUC, and the University of Dhaka**.

A **CEO will be hired following the post-CES funding round**.

## Investors and partners

The investor deck, the node cost model and the prototype plan are shared on request under a short NDA. Write to bionodebd@gmail.com.

## Sources

- Share of imported LNG in Bangladesh's grid gas, FY 2025-26: [Bonik Barta, from Petrobangla figures](https://en.bonikbarta.com/business/9FVioHqD7L1jXJe0)
- Node yield and cost figures are engineering estimates from published co-digestion yields. They will be replaced with measured data; see [EVIDENCE.md](EVIDENCE.md).

## Contact

bionodebd@gmail.com · [smabdullahfaraby.github.io/bionode](https://smabdullahfaraby.github.io/bionode/)

## Who made these files

- **The idea:** Abir Chowdhury first had the BioNode idea and made its first file.
- **June to July 2026 (BEAR Summit 2026):** the BioNode pitch deck, one-page brief, investor Q&A, flyer, A2 poster, 10-year vision and strategy playbook were made by S.M. Abdullah with Claude (an AI assistant), with Abir Chowdhury. In September 2026 M K Fahim Shahariar and Md Tasfique Noor uploaded and organised copies in [mkfahim/BioNode](https://github.com/mkfahim/BioNode).
- **From November 2026:** S.M. Abdullah has uploaded the new BioNode files, and this website since December 2026, made with Claude. Commits written by Claude name S.M. Abdullah as co-author.

## Copyright

© 2026 the BioNode founders. All rights reserved. Published for viewing only; see [`LICENSE.md`](LICENSE.md). Some documents were prepared with the help of AI tools.
