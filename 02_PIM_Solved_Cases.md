# Parametric Invention Method (PIM) — Solved Engineering Walkthroughs
**Source:** [PIM Classic Problems](https://google.com "PIM Solving Classic Problems")

## Case 1: Measuring Internal Bulb Pressure (Route 2 — Indirect Measurement)
- **Simplified Scheme:** Sealed glass envelope containing low-pressure gas; direct mechanical gauge access is impossible.
- **Problematic Parameter:** Internal gas pressure (`p`).
- **Decomposed / Linked Parameters:** Downstream electrical breakdown strength (corona/glow discharge threshold) and dielectric permittivity; upstream root parameter is molecular count (`n` in `p = n*k*T`).
- **Embodiment Chain:**
  1. *Electrical mediation:* Measure gas discharge onset voltage or capacitance shift externally using standard factory voltmeters/ammeters.
  2. *Root inversion:* Displace transparent air with an opaque gas/smoke prior to evacuation and sealing; measure internal molecule count via optical transparency using a light source and photocell.

## Case 2: Manufacturing Liquid-Filled Chocolates (Route 1 — State Modification)
- **Simplified Scheme:** Hard chocolate shell + liquid syrup core; manual syringe injection is slow and hazardous.
- **Problematic Parameter:** "Assemblability" (composite) -> decomposed into component **Hardness** and **Aggregate State** controlled by **Temperature**.
- **State Matrix & Embodiment:** Varying aggregate states (`solid/liquid`) reveals that cooling the syrup into a **solid** core while keeping the chocolate **liquid** allows effortless coating/molding, after which thermal equalization returns both to their desired service states.

## Case 3: Precision Drilling of Flexible Rubber Tubes (Route 1 — Property Shift)
- **Simplified Scheme:** Drill bit + elastic rubber wall; mechanical pressure deforms the tube, ruining hole geometry.
- **Problematic Parameter:** "Drillability" -> decomposed into wall **Hardness / Elasticity**.
- **Embodiment Chain:** Modify the cheapest target first (the tube itself) by lowering **Temperature** (freezing the tube in water/ice or using liquid CO2) to temporarily shift rubber into a rigid solid state, or insert a rigid wooden mandrel internally to block radial deformation during drilling.

## Case 4: Monitoring Tower Subsidence Without Line-of-Sight (Route 2 — Gravity Mediation)
- **Simplified Scheme:** Settling tower + stable bedrock 500 m away separated by tall buildings.
- **Problematic Parameter:** Vertical displacement (`h`) driven by gravity.
- **Embodiment Chain:** Filter physical effects by gravity dependence and visual observability -> select hydrostatic equilibrium in **communicating vessels** (`p = rho * g * h`). Connect a liquid-filled tube between the bedrock and the tower; vertical tower settlement registers directly as a rise in local liquid level.

## Case 5: Lifting a Heavy Barrel from a Deep Cellar (Route 5 — Element Elimination)
- **Simplified Scheme:** Workers above cellar + rope + movable pulley + wine barrel.
- **Problematic Parameter:** Required lifting force (`F`) vs. hardware complexity (acquiring/disposing of a pulley).
- **Embodiment Chain:** Delete the movable pulley (`Count = 0`) and transfer its cylindrical guiding geometry directly to the **barrel itself**. Wrapping two fixed-end ropes under the barrel turns the barrel into a self-rolling movable pulley, halving lifting effort with zero extra parts.
