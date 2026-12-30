# Rust-Switched Iron-Copper Bead Converter That Meters Its Own Air for Stripped Petrol Cars

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Advanced Catalysts](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=advanced-catalysts)

---

### Why We Invented This Technology
Drivers, roadside traders, traffic police and children in fast-growing low-income cities breathe raw petrol exhaust because the converter has been cut out of the car for its platinum-group metals. At least 23 million used vehicles went to poorer countries in 2015-2022, about a third of them to Africa. One study citing tests on 160 Africa-bound EU vehicles found about 10% had the converter cut out, with roughly tenfold higher NOx and CO. By extrapolation, that means hundreds of thousands to a few million cars, and tens of millions of people living or working beside busy roads. The harm is mostly chronic: asthma, heart and lung disease, and lost earnings. I found no death toll specific to missing converters, so none is claimed. It multiplies other harms because NOx and unburned hydrocarbons also form ozone that damages lungs and crops, the scrap value funds theft, and each stripped car can pollute for another decade or more. The best current options are a new platinum-group converter, which is costly and worth stealing again, or a cheap aftermarket unit of uncertain durability. Many owners simply fit an empty pipe. The problem is more addressable now because perovskite, spinel and copper- or manganese-based catalysts have advanced, and West African rules set a 50 ppm sulfur limit for imported fuel from 2021 and for local refineries from 2025. Real-world compliance is unconfirmed, and sulfur tolerance, heat ageing and cold-start activity remain the hard gaps. My single search found one patented platinum-free converter but no low-cost retrofit on sale or in field trials.

### The Innovation
## Abstract

This retrofit converter replaces platinum, palladium and rhodium with about 3.6 kg of iron-copper ceramic beads that alternate between two forms of rust. Hematite (Fe₂O₃) gives up oxygen to burn carbon monoxide and hydrocarbons; magnetite (Fe₃O₄) and reduced copper strip oxygen from nitrogen oxides. The new element is the switch. A small "witness" plate of the same iron oxide, buried 60% of the way through the bed, changes electrical resistance by orders of magnitude as it changes phase. That change opens or closes a motorcycle air valve, trapping the reaction front inside the bed. The estimated parts cost is $40, and the recoverable metal is worth only a few dollars.

## Background & Prior Work

Copper-based and tandem base-metal three-way catalysts are published ([CuO/LaCoO₃](https://www.sciencedirect.com/science/article/abs/pii/S0926337318300699), [MnFe₂O₄/CuCo₂O₄](https://www.researchsquare.com/article/rs-2016115/v1), [US 8,685,352](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8685352)). Washcoat conductivity as an oxygen-loading signal is also known ([Catalysts as Sensors](https://www.researchgate.net/publication/51873052_Catalysts_as_Sensors-A_Promising_Novel_Approach_in_Automotive_Exhaust_Gas_Aftertreatment)). [US 8,887,490](https://patents.google.com/patent/US8887490B2/en) places an O₂ sensor inside a catalyst brick to set air-fuel ratio. None of these, as seen in search excerpts, uses the carrier's own phase change to switch air into a single bed.

The incumbents are an empty pipe (no treatment) or a replacement precious-metal converter; expected margin: about one-fifth of the replacement's price, with little left to steal.
*Basis: replacement about $300 (recalled, varies widely); this design about $60 retail (estimated from $40 parts); 60 ÷ 300 = 0.20. After one theft: $600 versus $60.*

## Competitive Landscape & Strategic Edge

Major catalyst makers optimise thin washcoats for new cars with tight electronic mixture control. Cheap imported converters can approach this design's price, but they generally contain little precious metal, still look worth stealing, and depend on a mixture that worn engines cannot hold. The missed opportunity is mass. A stripped car has room for kilograms of cheap oxygen carrier, whereas a conventional converter stores roughly a gram of oxygen (recalled order of magnitude). A bed holding tens of grams turns a chemistry problem into a buffering problem. Network engineers solve such problems routinely: a large queue, a simple threshold and an intermittent server tolerate erratic arrivals without needing precise control.

## Core Concept

**Architecture.** Exhaust crosses a rectangular bed sideways. The bed is 300 mm long, 100 mm high and 100 mm deep in the flow direction (3 L), held between perforated 409 stainless plates. A spring-loaded top plate takes up settling, and 10 mm baffle lips stop gas bypassing over the beads. The can sits where the original converter was, ideally where inlet gas is 450–650 °C. A motorcycle-type reed valve with solenoid cut-off admits air upstream of the bed. On fuel-injected cars, air enters downstream of the engine's front oxygen sensor so that it does not corrupt fuelling.

**Bead composition.** By fired weight: 45% Fe₂O₃ (roasted mill scale or high-grade ochre), 4% CuO, and 51% alumina-silica binder from kaolin with 10–15% boehmite. Add 5–8% starch or fine sawdust as pore former, roll to 4 mm, and fire in air at 950–1000 °C for 3 h. Acceptance targets are crush strength of at least 40 N and reversible oxygen capacity of at least 1.2 wt% (theoretical iron-only value 1.5 wt%). Manganese, lanthanum, cerium, barium and calcium are deliberately excluded because their sulfates are harder to decompose at bed temperature.

**The trapped front.** The engine is set slightly rich. The cycle has two phases:

1. *Air closed.* The inlet reduces to magnetite, and this reduced zone grows downstream. Nitric oxide reacts there: 2Fe₃O₄ + NO → 3Fe₂O₃ + ½N₂, alongside CO + NO on copper. Remaining CO and hydrocarbons meet hematite further on: 3Fe₂O₃ + CO → 2Fe₃O₄ + CO₂.
2. *Air open.* Oxygen burns CO and hydrocarbons at the inlet and re-oxidises magnetite. The oxygen front advances, but gas beyond it is oxygen-free and still crosses magnetite, so NO reduction continues while air is flowing.

When the oxidation front reaches the witness plate, air closes. The last 40% of the bed is normally kept as hematite, forming a guard zone. It catches CO breakthrough and is intended to oxidise ammonia formed upstream using lattice oxygen, which should favour N₂ over NO. In older dual-bed converters, by contrast, air injected between beds turned ammonia back into NO.

**The witness switch.** The witness is a porous plate, 10 × 5 × 3 mm, containing 80 wt% iron oxide so that conducting grains percolate. Two 0.5 mm nickel-alloy wires are co-fired into its ends. Its length-to-area ratio is about 670 m⁻¹. Assuming about 10³ S/m for porous magnetite and 0.1–5 S/m for hot hematite, resistance is about 1 Ω reduced and above 100 Ω oxidised. These conductivities are estimates to be confirmed on fired parts. A 30 Ω threshold therefore needs no precision electronics. Two plates at the same depth are wired in parallel for redundancy.

**Control rule** (comparator plus an 8-bit microcontroller):

1. If witness resistance is below 30 Ω, open air and start timer *t*.
2. When resistance exceeds 30 Ω, keep air open for a further 0.15*t* to replenish the guard zone, then close.
3. Enforce a 5 s minimum dwell in each state.
4. If a bimetal switch senses a bed-equivalent temperature of 850 °C, close air.
5. If air stays open for 10 min without a flip, close it and flash a fault lamp.

**Sizing as a network buffer.** Treat oxygen demand as traffic, the bed as a queue and air as an intermittent server. Net demand per mole of exhaust is:

*d* = CO + H₂ + 9·C₃H₆ − 2·O₂ − NO

Air added at fraction *a* supplies 0.42*a*. Two conditions must hold:

- **Stability:** average *d* < 0.42*a*. At *a* = 0.08 the limit is 3.4%, or roughly 2.5% CO.
- **Burst capacity:** usable oxygen ahead of the witness must exceed the worst demand burst σ, borrowed from the (σ, ρ) traffic bounds of network calculus.

The bed contains 1.62 kg Fe₂O₃, which can release 54 g or 3.4 mol of oxygen atoms. Sixty percent lies ahead of the witness; assuming 45% is kinetically usable gives about 0.9 mol. At 10 g/s exhaust (0.35 mol/s) and *d* = 1.4%, the reduction phase lasts 0.9 ÷ 0.0049 ≈ 180 s. Refill at *a* = 0.08 lasts 0.9 ÷ 0.007 ≈ 130 s. A 20 s acceleration at 20 g/s with *d* = 4.5% consumes 0.63 mol, which fits.

**Built-in mixture gauge.** Over complete cycles, the fraction of time air is open is approximately *D* = *d*/(0.42*a*), slightly higher because of the overrun. A dashboard lamp showing valve state therefore lets a mechanic set the mixture without a gas analyser: aim for 30–50% open time when warm. Continuously open means too rich or an air fault. Never open means lean, a broken witness wire or a cold bed.

**Optional high-air embodiment.** An electric pump supplying *a* = 0.15 would handle roughly 5% CO. It carries a real overheating risk, because each added 1% O₂ consumed raises gas temperature by about 160 °C. It should be used only with a direct bed thermocouple and automatic cut-off.

## Physics & Logical Feasibility

The hematite-magnetite transition occurs very close to stoichiometric gas composition. Further reduction to FeO needs a CO/CO₂ ratio of roughly 0.5–1 at 570–800 °C; exhaust with 2.5% CO and 13% CO₂ gives 0.19, so the bed should stay between the two intended phases. Calculated bed pressure drop (Ergun equation, 900 K) is about 5 kPa at 60 g/s. External mass transfer gives more than 15 transfer units, so film diffusion is not limiting; intrinsic kinetics may be.

Fuel with 500 ppm sulfur yields roughly 35 ppm SO₂. Over a 180 s reduction phase that is 2.2 mmol of sulfur, enough to sulfide only about 0.25% of the copper before the next air phase can burn it off. Critical assumptions are bed temperature above about 450 °C, a slightly rich average mixture, and sufficiently fast NO reduction on cycled beads.

## Implementation Readiness & Key Constraints

Reed valves, solenoids, stainless cans and kiln-fired beads already exist; the integrated bed and witness do not. The estimated programme is about $650,000 over 24–30 months:

- **Months 0–8 ($150,000):** bead and witness screening through 5,000 redox cycles with steam and SO₂.
- **Months 6–15 ($200,000):** engine-dynamometer prototypes, front tracking and thermal limits.
- **Months 14–30 ($300,000):** a 30-car garage trial, vibration testing and open manufacturing drawings.

Stop or redesign if NOx conversion stays below 50% at 500 °C, or bead loss exceeds 5% in accelerated ageing. The main dependency is air delivery: *a* = 0.08 needs about 40 L/min at 10 g/s exhaust. Reed valves weaken at high load, so sustained motorway use may need a 12 V pump, adding roughly $12.

## Utility & Purpose

The converter serves owners whose cars now emit untreated exhaust, and people living, trading and walking beside busy roads. Initial warm-engine design targets, not test results, are 70% CO, 60% hydrocarbon and 50% NOx reduction. These are below a healthy factory converter but far better than an empty pipe. The beads contain about 115 g of copper, worth roughly $1 and dispersed in ceramic; the shell is worth ordinary steel scrap. Garages can empty and refill the bed for an estimated $8–10. First users would be taxis, minibuses and older private cars with stable ignition and warm daily operation.

## Potential Applications & Impact

The same bed could be resized for petrol generators, three-wheelers, forklifts and stationary gas engines, where steadier loads make air metering easier. Bead-making suits brick, tile and ceramic workshops, and mill scale is a common steel-rolling residue.

More broadly, the witness principle is an enabling tool: any packed bed whose solid changes conductivity with oxidation state could report its own front position and control its own regeneration. Candidate uses include chemical-looping reactors, hydrogen purification and oxygen-scavenging beds. For catalyst research, the design shifts attention from maximising activity per gram towards managing oxygen inventory per dollar. If validated, it would also reduce dependence on scarce metals and weaken the theft incentive that created the problem.

## Market/Adoption Feasibility (If Applicable)

Estimated parts cost at 5,000 units: beads $7, steel $10, fabrication $8, air valve $7, controller and witnesses $5, hoses and fittings $3, totalling $40. A $60 retail price leaves room for distribution; local welding is extra. Installation uses ordinary exhaust-shop skills and existing 12 V wiring. Adoption could follow roadside idle CO and hydrocarbon checks, taxi licensing or used-vehicle import inspections, without new fuel infrastructure. Barriers include owners who see no personal benefit, and a likely 1–3% fuel penalty on engines that must be set slightly rich. Overly rich engines may instead save fuel once the lamp prompts adjustment.

## Risk & Counterarguments

The greatest material risk is cracking: iron oxide changes crystal structure every cycle, and reduction can weaken it. The inert binder and refillable bed mitigate this but do not prove durability. Cold beads do little, so short trips will show poor results for the first few minutes. Misfire can overheat any converter; cutting air helps but cannot remove unburned fuel and oxygen from the engine. Guard-zone overrun briefly releases NOx. Copper-bearing dust, N₂O, ammonia and H₂S must be measured. Thieves may cut first and inspect later, so visible "NO PRECIOUS METAL" embossing is necessary. The device must not replace certified converters where law requires them.

## Open Questions & Future Research Directions

Key questions are how sharp the redox front remains at real flow rates, whether the witness changes phase in step with surrounding beads, and how lattice oxygen divides ammonia between N₂, N₂O and NO. Experiments should compare 2–8% CuO, 3–5 mm beads and witness depths of 50–70%. Lead, manganese fuel additives and oil phosphorus need separate ageing tests. Further work could test a second witness near the outlet, titania-containing binders for sulfur resistance, and automatic trimming of idle mixture from the duty signal. Independent laboratories should publish failures as well as successful formulations.

## Novelty Threshold Justification

**Medium Novelty.** Base-metal catalysts, secondary air, oxygen storage and conductivity sensing are individually known. The closest art is [Catalysts as Sensors](https://www.researchgate.net/publication/51873052_Catalysts_as_Sensors-A_Promising_Novel_Approach_in_Automotive_Exhaust_Gas_Aftertreatment) for sensing and [US 8,887,490](https://patents.google.com/patent/US8887490B2/en) for an in-brick sensor. New relative to these is the combination of:

- a hematite-magnetite witness made from the bed's own oxygen carrier, acting as a phase switch;
- direct switching of upstream air to trap the redox front ahead of a hematite guard zone;
- overrun proportional to refill time;
- valve duty used as a mixture gauge.

The searches found no disclosure of this combination, but only excerpts were reviewed; this is not a legal clearance.

## References & Prior Art Checks

- [US 6,722,125, Audi](https://www.freepatentsonline.com/6722125.html): interval air injection for desulfurising NOx-storage catalysts.
- Other sources are linked above.
- Recalled: R. L. Cruz, "A Calculus for Network Delay," *IEEE Transactions on Information Theory*, 1991; 1970s–80s pelleted converters and pulse-air systems.

**Prior art searched:**

1. "electrical resistance conductivity of catalyst oxygen storage material used directly as sensor to control secondary air or air-fuel ratio, exhaust three-way catalyst oxygen loading, patent, Moos" — used Catalysts as Sensors.
2. "platinum-group-metal-free gasoline exhaust converter iron oxide copper oxygen carrier bed periodic secondary air redox cycling hematite magnetite NO reduction CO oxidation" — used CuO/LaCoO₃, MnFe₂O₄/CuCo₂O₄, US 8,685,352.
3. "patent rich-running engine catalyst intermittent on-off secondary air injection refill oxygen storage bed between reduced and oxidized state, sensor embedded inside catalyst bed, simultaneous NOx and CO conversion, retrofit carburetor" — used US 8,887,490, US 6,722,125.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/rust-switched-iron-copper-bead-converter-that-meters-its-own-air-for-stripped-petrol-cars)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-rust-switched-iron-copper-bead-converter-that-meters-its-own-air-for-stripped-petrol-cars)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-rust-switched-iron-copper-bead-converter-that-meters-its-own-air-for-stripped-petrol-cars)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Rust-Switched-Iron-Copper-Bead-Converter-That-Meters-Its-Own-Air-for-Stripped-Petrol-Cars.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Rust-Switched-Iron-Copper-Bead-Converter-That-Meters-Its-Own-Air-for-S.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Rust-Switched-Iron-Copper-Bead-Converter-That-Meters-Its-Own-Air-for.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/7y8-C6RphiBPGpewq1t6tGA_TpGtuYLVVWV_o2YwUzs)
- [View Implementation Guide on Arweave](https://arweave.net/4Pe6L7WA-wcUcY_4qbtGKns7qCYowiJqHu2TzuOMpD4)

**Suggested Citation:**
> Unpatentable.org (2026). *Rust-Switched Iron-Copper Bead Converter That Meters Its Own Air for Stripped Petrol Cars.* Defensive Publication Series.
> https://unpatentable.org/innovation/rust-switched-iron-copper-bead-converter-that-meters-its-own-air-for-stripped-petrol-cars

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Advanced Catalysts",
  "published": "2026-12-30",
  "arweave_main_tx": "7y8-C6RphiBPGpewq1t6tGA_TpGtuYLVVWV_o2YwUzs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "4Pe6L7WA-wcUcY_4qbtGKns7qCYowiJqHu2TzuOMpD4",
  "value_unlocked": "$1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
