---
title: "Sheath Bonding and Earthing at HV Cable Terminations: Single-Point, Solid and Cross-Bonding"
seoTitle: "Sheath Bonding at HV Cable Terminations Explained"
description: "How single-point, solid and cross-bonding change what a termination must withstand, and what to specify for link boxes, SVLs and after-installation tests."
pubDate: 2026-12-04
draft: false
category: Field & Install
tags:
  - Field & Install
  - Standards
  - Testing
image: /articles/sheath-bonding-hv-terminations.png
imageAlt: Comparison of solid, single-point and cross-bonding sheath bonding schemes for HV cables, showing earthing points, circulating current and where sheath voltage limiters sit.
---

A high-voltage termination is usually discussed as an insulation problem: stress control, creepage, partial discharge. But every termination also sits at the end of a second circuit, the metallic screen or sheath, and how that sheath is earthed decides the voltages and currents the termination hardware lives with. Get the bonding wrong and you can lose cable rating, add losses, or leave a dangerous voltage on a screen that someone will eventually touch.

## Why the sheath needs a bonding scheme at all

Current in the conductor induces a voltage along the metallic sheath. Over a long circuit that voltage can be large enough to matter. CIGRE's technical brochure TB 797 states the purpose plainly: sheath bonding ensures effective connection and insulation coordination of the cable, metal sheath, armouring and outer coverings to earth, and an incorrectly configured system may cause unintended rating reductions, additional losses and safety risks.

TB 797 focuses on AC systems at 66 kV and above, and notes that such systems always need a uniquely designed sheath bonding system, shaped by the cable type, accessories, site conditions and the connected network.

## The three common schemes

TB 797 lists the three most commonly used methods. In practice they trade off losses against voltage on the sheath.

**Solid (multiple-point) bonding.** The sheath is earthed at both ends, and often at intermediate points. Sheath voltages stay low, which makes it simple and safe to touch. The cost is a circulating current in the sheath, which adds heat and can reduce the current the cable can carry. It tends to suit shorter circuits.

**Single-point bonding.** The sheath is earthed at one end only. No circulating current flows, but the open end carries a standing voltage that grows with circuit length and load current, and it rises sharply during faults and switching. That open end needs sheath voltage limiters (SVLs), and many designs add a parallel earth continuity conductor for fault current.

**Cross-bonding.** The route is divided into minor sections and the sheaths are transposed through link boxes so that the induced voltages largely cancel, with earthing at the ends of each major section. It suits long circuits because it limits both circulating current and standing voltage. The price is more hardware: link boxes, bonding leads and SVLs along the route, all of which need testing and maintenance.

## What this means for the termination

The bonding scheme reaches the termination in three practical ways.

First, **the earth connection at the termination.** In a solidly bonded end the screen is earthed directly. In an open single-point end, or at a cross-bond transition, the screen must be brought out through an insulated connection to a link box, and the termination's earthing arrangement and support insulators must be rated for the sheath voltage that appears there, not just for the phase voltage.

Second, **GIS and transformer interfaces.** Where a cable terminates into gas-insulated switchgear or a transformer, the metallic enclosure is earthed, so the design needs a deliberate way to separate or connect the cable sheath. If you are specifying the interface, see our overview of [GIS cable terminations to IEC 62271-209](/articles/gis-cable-terminations-iec-62271-209-plug-in/).

Third, **the overvoltage case.** During faults and lightning or switching transients the sheath voltages at the open or transposed points rise well above their standing values. TB 797 lists, as a critical finding, that an insulation coordination study should be performed for each specific project to set the sheath bonding system's voltage withstand ratings for both overvoltage and transient conditions. Generic ratings copied from a previous job are exactly what that finding warns against.

## Specification checklist

Before you sign off a termination and bonding package, ask for:

- The chosen bonding scheme, stated for every circuit section, with the reason (length, rating, route).
- The insulation coordination study behind the SVL and link-box ratings.
- SVL selection data: rated voltage, energy handling and the fault cases they were checked against.
- Bonding lead lengths and cross-sections, since leads that are long or poorly routed add impedance and raise transient voltages at the link box.
- Type-test evidence for link boxes and SVLs, and an after-installation test plan for the sheath system.
- A maintenance and monitoring plan; TB 797 covers SVL maintenance and notes that bonding configuration affects condition monitoring.

## After-installation checks

A sheath system has its own commissioning tests, separate from the main insulation tests. Typically that means a sheath (oversheath) insulation test and checking bonding continuity, link-box connections and SVL condition. Test voltages and durations are set by the project specification and the applicable standard, so confirm them against your own documents rather than a rule of thumb. For the main-insulation side of commissioning, see [on-site commissioning tests for HV cable terminations](/articles/on-site-commissioning-tests-hv-cable-terminations-ac-resonance-vlf-dac/).

## Practical takeaway

Treat the bonding design as part of the termination specification, not as a drawing that arrives later. Ask which scheme is used, what voltage the termination's earth connection and supports must withstand, and where the evidence for that sits. Mistakes here rarely show up in a factory test; they appear years later as heated sheaths, failed link boxes or a flashover at the one point nobody expected.

Termination quality and its testing are only as good as the verification that follows installation. For background on how offshore terminations are built and tested as a service, see [Reynard's offshore termination and testing overview](https://reynard.nl/services/offshore-termination-testing/).

Sources: CIGRE, [Sheath bonding systems of AC transmission cables: design, testing and maintenance (TB 797), Electra summary](https://electra.cigre.org/309-april-2020/technical-brochures/sheath-bonding-systems-of-ac-transmission-cables-design-testing-and-maintenance); CIGRE, [Special bonding of high voltage power cables (TB 283)](https://www.e-cigre.org/publications/detail/283-special-bonding-of-high-voltage-power-cables.html).
