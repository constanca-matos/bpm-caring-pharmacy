# Caring Pharmacy: Business Process Redesign (BPM)

> Redesigning a pharmacy's order-to-cash process with BPMN modelling, simulation and a financial case. Average order cycle time **172.4 → 3.6 min (−98%)** in simulation.

![AS-IS vs TO-BE](images/as-is-vs-to-be.png)

**Role:** process modelling, qualitative and quantitative analysis, TO-BE redesign · **Team:** Constança Matos, Gonçalo Lopes, Inês Maneta · **Type:** university project, simulated engagement (*InsightFlow Consulting* for *Caring Pharmacy*)
**Tools:** Bizagi Modeler (BPMN 2.0, simulation) · BPM heuristics (Devil's Quadrangle) · Value-added / waste analysis · Issue register · Why-why analysis

## The problem
The Lisbon branch of Caring Pharmacy handles about **220 customers per day** with **4 technicians and 3 pharmacists**. In the AS-IS simulation:

| Metric | AS-IS |
|---|---|
| Average cycle time per order | **172.44 min** (max 223.64) |
| Technician utilisation | **99.66%** (pharmacists 68.20%) |
| Total resource waiting time (220 orders) | **36,142.96 min** |

Technicians were saturated, orders queued behind manual prescription checks, and customers waited hours.

## Approach
1. **AS-IS modelling**: three BPMN levels in Bizagi (order-to-cash → receive client / enter & check prescription / fulfil order / delivery & payment → medicine replacement).
2. **Qualitative analysis**: value-added vs. non-value-added steps, waste classification (Lean), an issue register ranked by impact, and a why-why diagram.
3. **Quantitative analysis**: simulation with calibrated arrival rates and task durations, resource utilisation and what-if scenarios (+20% demand in flu season, technician absence, pharmacist absence).
4. **Redesign (TO-BE)**: applied BPR heuristics to the root causes: legacy IT and reactive inventory.
5. **Re-simulation and financial analysis.**

![Why-why root causes](images/why-why-root-causes.png)

## Redesign
- Barcode scanning and ERP integration with the national health service for instant prescription validation (no manual cross-referencing / double entry)
- Automatic drug-utilisation-review (DUR) triage so pharmacists only handle real alerts
- Payment and packaging run in parallel; automatic change dispensers at counters
- Asynchronous communication with prescribing doctors; pre-approved replacements for out-of-stock items
- Predictive inventory management to cut stock-outs
- Staffing re-balanced in the simulation (5 technicians, 2 pharmacists)

| AS-IS (Level 1) | TO-BE (Level 1) |
|---|---|
| ![AS-IS](images/as-is-level1-order-to-cash.png) | ![TO-BE](images/to-be-level1.png) |

## Results (simulation, 220 orders/day)

| Metric | AS-IS | TO-BE |
|---|---|---|
| Average cycle time | 172.44 min | **3.56 min** |
| Maximum cycle time | 223.64 min | **9.42 min** |
| Total process time | 37,936.11 min | **783.90 min** |
| Total resource waiting | 36,142.96 min | **381.69 min** |
| Technician utilisation | 99.66% (4 techs) | 87.90% (5 techs) |
| Prescription checking (avg) | 15.38 min | **1.14 min** |

**Financial case:** investment of about €38,650 against an estimated ~€86,800 monthly positive impact, giving **ROI ≈ 124%** as computed in the report.
*Caveat: costs and revenue figures are plausible industry-average assumptions stated in the report, not data from a real pharmacy. The process numbers come from simulation, not from live operations.*

## Repository
```
bpm-caring-pharmacy/
├── Assignment_Final.bpm              # Bizagi model (AS-IS and TO-BE, simulation set-up)
├── BPM Presentation.pdf              # project presentation
├── report/BPM-Project-Report.pdf     # full 40-page report
├── images/                           # BPMN diagrams, why-why, results chart
└── README.md
```
Open the `.bpm` file in [Bizagi Modeler](https://www.bizagi.com/en/products/bpm-suite/modeler) (free) to inspect the processes and re-run the simulation.

## Key insight
The why-why analysis traced the long waits to two root causes, **legacy IT** (manual data entry, no integration) and **reactive inventory management**. The redesign therefore targets information flow and stock availability first, rather than adding capacity alone.
