---
title: "Why HV Cable Terminations Fail: Root Causes From CIGRE Service Data"
seoTitle: "Why HV Cable Terminations Fail: Root Causes"
description: "CIGRE service data attributes 18% of land-cable faults to terminations. See what drives those failures and a prevention checklist for specifiers."
pubDate: 2026-12-11
draft: false
category: Field & Install
tags:
  - Field & Install
  - Testing
  - Standards
image: /articles/hv-termination-failure-causes.png
imageAlt: Bar chart of 744 land-cable faults at 60 kV and above (2006-2015) by component per CIGRE TB 815, showing cable 56%, terminations 18%, joints 16% and other 9%, with a split of internal 64%, external 29% and unknown 7% causes.
---

A termination is a few metres of hardware at the end of a cable that may run for kilometres. Yet in CIGRE's service statistics it accounts for a share of faults that is hard to ignore. If you specify, buy or commission HV terminations, it pays to know where those failures come from.

## What the CIGRE statistics show

CIGRE Technical Brochure 815 updates service experience for underground and submarine AC and DC cable systems at 60 kV and above, covering 2006 to 2015. For land cables it reports 744 faults. According to the Electra summary, the faults were attributed as follows:

- Cable: 56%
- Terminations: 18%
- Joints: 16%
- Other components: 9%

The same summary classes 64% of land-cable faults as internal causes, 29% as external causes and 7% as unknown.

Two cautions apply. First, shares of faults are not failure rates: a circuit has far more metres of cable than terminations, so a small component can still be the weak point per unit. Second, the survey period ended in 2015, and designs have moved on. Treat the numbers as a map of where to look, not a forecast.

## The usual root causes

CIGRE's work on accessory integrity (TB 560) groups termination failure causes into design, manufacture, workmanship, overvoltage, weather effects, bonding problems and fluid or gas problems. Later work (TB 968) notes that accessories are generally seen as the more critical part of a cable system because of field control, materials and assembly, including the possibility of human error during installation.

In practice that translates into a handful of recurring themes:

1. **Interface defects.** The cable-to-accessory interface is where field control is decided. Contamination, damaged semiconducting layers or poor surface preparation show up later as partial discharge.
2. **Workmanship.** Terminations are largely built by hand on site. CIGRE's jointer workmanship brochure (TB 476) was written partly because experienced jointers were retiring and new ones needed structured training.
3. **Environment.** Humidity, dust, wind and pollution all act on an outdoor termination. See our guide to [creepage distance and pollution severity](/articles/creepage-distance-pollution-severity-outdoor-terminations/).
4. **Design and material choice.** TB 815 reports notable differences between accessory families, for example fluid-filled and dry-type designs at GIS and transformer ends. Read those differences cautiously, since populations differ widely in size, but they justify a documented selection rationale. Our comparison of [dry-type and fluid-filled terminations](/articles/dry-type-vs-fluid-filled-hv-cable-terminations/) covers the trade-offs.
5. **Overvoltage and bonding.** Transients and sheath bonding arrangements can stress a termination in ways the installation drawing never showed.

## Why many faults appear late

A defect that passes a quick visual check can still fail months or years later. That is why partial discharge measurement at acceptance matters. Field data we discuss in our [partial discharge article](/articles/partial-discharge-testing-terminations/) shows terminations failing PD acceptance more often than joints or cable, which fits the workmanship picture above.

## Prevention checklist for specifiers

- Ask for evidence of type and prequalification tests for the exact termination design and cable combination, not a similar one.
- Require documented jointer qualification and a named supervisor for each termination.
- Define site conditions in the method statement: weather limits, tenting or enclosure, cleanliness controls and humidity limits.
- Require traceability: batch numbers for stress-control components, torque records and photographs of preparation steps.
- Specify after-installation tests and acceptance criteria up front, including PD sensitivity and test voltage, taken from the project specification and the governing standard.
- Plan for the interface to be inspected before the termination is closed, not after.
- Record what you learn. Failed or marginal terminations should feed back into the next procurement.

## Where competence is built

Because workmanship is a recurring theme in the data, how installers are trained is a legitimate procurement question. Some contractors run their own academies. Reynard's [HV jointer training](https://reynard.nl/academy/hv-jointer-training/) page, for example, describes a programme combining online preparation with 25 practical training days across 24, 33 and 66 kV systems, with proof-of-proficiency assessments at each voltage level. Whichever contractor you choose, ask to see how competence is assessed and kept current.

**Practical takeaway:** terminations are small, but the statistics and the CIGRE brochures point to the same place: interface quality, installer competence and site conditions. Specify and verify those three, and most of the avoidable risk is covered.

Sources: CIGRE, [Update of service experience of HV underground and submarine cable systems (TB 815), Electra summary](https://electra.cigre.org/312-october-2020/technical-brochures/update-of-service-experience-of-hv-underground-and-submarine-cable-systems); CIGRE, [Guideline to maintaining the integrity of XLPE cable accessories (TB 560)](https://www.e-cigre.org/publications/detail/560-guideline-to-maintaining-the-integrity-of-xlpe-cable-accessories.html); CIGRE, [Interaction between cable and accessory materials in HVAC and HVDC applications (TB 968), Electra summary](https://electra.cigre.org/341-august-2025/technical-brochures/interaction-between-cable-and-accessory-materials-in-hvac-and-hvdc-applications); CIGRE, [Cable accessory workmanship on extruded high voltage cables (TB 476)](https://e-cigre.org/publication/476-cable-accessory-workmanship-on-extruded-high-voltage-cables).
