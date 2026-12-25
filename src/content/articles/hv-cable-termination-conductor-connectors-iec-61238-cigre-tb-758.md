---
title: "Conductor Connectors in HV Cable Terminations: Where IEC 61238-1 Stops and CIGRE TB 758 Starts"
seoTitle: "HV Cable Connectors: IEC 61238-1 vs CIGRE TB 758"
description: "IEC 61238-1 covers cable connectors only up to 30 kV. See what that means for HV terminations, and how CIGRE TB 758 fills the gap."
pubDate: 2026-12-25
draft: false
category: Standards
tags: ["cable connectors", "IEC 61238-1", "CIGRE TB 758", "compression lugs", "heat cycling", "termination specification"]
image: "/articles/hv-cable-termination-conductor-connectors-iec-61238-cigre-tb-758.png"
imageAlt: "Infographic showing three boxes: IEC 61238-1-1 for connectors up to 1 kV, IEC 61238-1-3 for above 1 kV up to 30 kV, and a dashed HV/EHV box above 30 kV with no IEC test standard, covered by the CIGRE TB 758 development test regime."
---

Every HV cable termination ends in the same place: a metal connection between the cable conductor and the equipment. It might be a crimped lug, a compression tube or a mechanical connector. It is small, cheap compared with the termination body, and easy to overlook in a specification. It also carries the full load current for the life of the circuit.

The awkward fact for specifiers is that the main international test standard for these connectors stops at 30 kV. Above that, there is no IEC test standard to cite.

## What IEC 61238-1 covers

The IEC 61238-1 series defines test methods and requirements for compression and mechanical connectors on power cables. After the 2018 revision it is split into parts by voltage and connector type:

- **IEC 61238-1-1** applies to connectors for rated voltages up to 1 kV (Um = 1,2 kV).
- **IEC 61238-1-2** covers insulation piercing connectors for up to 1 kV.
- **IEC 61238-1-3** applies above 1 kV up to 30 kV (Um = 36 kV), for conductors from 2,5 mm² to 1 200 mm² in copper and 16 mm² to 1 200 mm² in aluminium, excluding Milliken conductors.

A connector approved to an earlier standard cannot claim approval to this one unless it was tested to it. The 2003 edition arranged its tests by class, with heat-cycle testing for one class and heat-cycle plus short-circuit testing for the other. Check the edition you are citing, because the test content has changed between editions.

## Why HV and EHV connectors fall outside it

CIGRE Working Group B1.46 looked at this gap. A part 4 of IEC 61238-1 for HV and EHV connectors was once planned, but the work was handed to CIGRE. The group's final report is **CIGRE TB 758, "Test regimes for HV and EHV cable connectors"**.

Their reasoning, as summarised in the working group's Jicable paper, is worth knowing before you write a clause:

- IEC 61238-1 was written for LV and MV connectors, which are close to commodity products.
- Its tests do not fully reflect the thermal and mechanical stresses in HV and EHV service.
- Some of its tests are neither practical nor relevant for very large connectors. HV conductors reach sizes of 2 500 mm² and above.
- HV and EHV connectors are usually developed for a specific project and cable design, under the control of the system manufacturer.

## What TB 758 actually offers

TB 758 recommends a test regime for HV and EHV conductor and connector combinations. The important qualifier is that these are recommended as **development tests** at this point in time, with a review suggested once data from the new regime is available. The working group did not recommend type tests yet.

That matters for how you word a specification. You cannot write "connector type-tested to IEC 61238" for a 132 kV termination and expect it to mean something. You can ask for evidence that the specific connector and conductor combination went through a documented development test sequence, and ask the supplier which sequence it was.

## Where connectors sit in the termination qualification chain

Type tests on terminations, such as those in IEC 60840 and IEC 62067, qualify the termination as a system. They do not by themselves tell you that the conductor joint inside it was assessed for your conductor size and material. For the wider picture, see our guide to [IEC 60840 vs IEC 62067](/articles/iec-60840-vs-iec-62067-which-standard-applies-hv-cable-terminations/) and the article on [prequalification testing of HV cable accessories](/articles/pq-testing-hv-cable-accessories-prequalification/).

## Practical checklist for specifiers

1. **State the conductor.** Material, cross-section and construction (round, compacted, Milliken). Connector evidence depends on all three.
2. **Ask which test regime applies.** IEC 61238-1-3 for up to 30 kV systems. For HV and EHV, ask whether the TB 758 development sequence was used and request the report.
3. **Request the connector and tooling pairing.** For compression connectors, the die, tool and crimp profile are part of the qualified system. Do not allow substitutions on site.
4. **Define workmanship records.** Crimp count, die identification and photographs, tied to each termination serial number.
5. **Check the contact interface.** Surface preparation, oxide handling for aluminium and the bolted palm or lug-to-bushing joint need their own procedure.
6. **Plan a commissioning baseline.** Record thermal imaging or resistance data after energisation so later trending has a reference. Acceptance values come from your project specification, not from this article.

## Who does the work matters

A good specification still depends on the person holding the crimping tool. Contractors that run offshore jointing and termination work typically bring certified jointers and project-specific method statements. For example, [Reynard](https://reynard.nl/high-voltage-jointing-offshore/) describes HV terminations and joint installation among its offshore scope, and that is the kind of capability to compare when you tender termination work.

Sources: [IEC 61238-1-3:2018 scope, IEC Webstore](https://webstore.iec.ch/en/publication/29013); [IEC 61238-1-1:2018, IEC Webstore](https://webstore.iec.ch/publication/29515); [CIGRE TB 758, Test regimes for HV and EHV cable connectors, e-cigre](https://e-cigre.org/publication/758-test-regimes-for-hv-and-ehv-cable-connectors); [Test Regimes for HV and EHV Cable Connectors, Jicable 2019 paper](https://jicable.org/TOUT_JICABLE_FIRST_PAGE/2019/2019-D1-1_page1.pdf).
