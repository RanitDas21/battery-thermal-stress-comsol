# Thermal-Stress Analysis of a Cylindrical Li-Ion Battery Cell

Coupled Electrochemistry → Heat Generation → Thermal Expansion → Structural Stress
**2D Axisymmetric COMSOL Model** | August 23, 2026

## Objective

Quantify mechanical stress arising from thermal expansion driven by electrochemical heat
generation during a cycling load profile, and identify which cell component (can, mandrel,
or active battery material) carries the highest thermal stress.

## Model Overview

Built in **COMSOL Multiphysics 6.3** as a 2D axisymmetric model with three domains:

| Domain | Material |
|---|---|
| Battery Can (outer shell) | AISI 4340 steel |
| Active Battery Material | Homogenized jelly roll |
| Mandrel (central support core) | Polypropylene |

**Physics coupling:** Lumped Battery (electrochemistry) → Heat Transfer in Solids (via
Electrochemical Heating) → Solid Mechanics (via Thermal Expansion), solved as a single
Time Dependent study.

## Methodology

- **Solid Mechanics** applied to all three domains, with a Thermal Expansion coupling
  (strain reference temperature = `T_init`); CTE (α) taken "From material" per domain.
- **Material properties:**
  - Can (AISI 4340): E ≈ 205 GPa, ν ≈ 0.28, ρ = 7850 kg/m³, α = 12.3×10⁻⁶ 1/K
  - Active material: E ≈ 400–515 MPa, ν ≈ 0.4, ρ ≈ 2000 kg/m³ (isotropic approximation)
  - Mandrel (PP): E = 1.6 GPa, ν = 0.43, ρ = 910 kg/m³, α = 120×10⁻⁶ 1/K, Cp ≈ 1800 J/(kg·K)
- **Boundary conditions:** A roller condition along the bottom (z = 0) was used to remove
  rigid-body translation while leaving radial expansion free — chosen over a single-point
  fixed constraint, which produced an unbounded stress singularity under mesh refinement.
- **Interfaces:** All domains joined via Form Union (perfectly bonded, no slip) — a
  standard first-pass simplification.
- **Mesh:** Shared thermal/structural mesh, quadratic serendipity displacement shape
  functions, with local refinement at top/bottom edges to check convergence.

## Loading Profile

- Cycling current: ±9.4 A
- Voltage limits: 3.45 V – 4.25 V
- SOC swing: ~0.2 – 0.83 per cycle
- Peak bulk temperature rise: ΔT ≈ 24 K above initial, peaking near t ≈ 1200 s

## Singularity Diagnosis

The original point constraint and the multi-material corner (can/jelly-roll/mandrel
junction) both produced mesh-dependent, non-converging stress — a known artifact of
idealized point supports and sharp bonded dissimilar-material corners. Peak stress was
instead read from **clean interior points** (mid-height, away from edges/corners) using
Cut Point datasets.

## Results

Von Mises stress increases outward: mandrel (lowest) → jelly roll → can (highest),
consistent with the can reacting the combined outward expansion of the inner components.
All values peak near t ≈ 1200 s, tracking the temperature profile, then decay as the cell
cools. Peak radial displacement is on the order of 4×10⁻⁶ m (≈4 µm).

### Peak Stress Summary

| Component | Peak von Mises Stress | Approx. Material Strength | Margin |
|---|---|---|---|
| Active battery material (jelly roll) | ~0.32 MPa | N/A (not evaluated) | Low stress |
| Mandrel (polypropylene) | ~3.6 MPa | ~32.5 MPa (tensile) | ~9× |
| Battery can (AISI 4340 steel) | ~30 MPa | ~400+ MPa (yield) | ~13×+ |

**Conclusion:** All three components remain well below their respective material strength
limits — no predicted structural failure under this simulated cycling profile.

## Limitations

- Jelly-roll properties treated as isotropic; real jelly rolls are anisotropic
  (stiffer hoop/axial than radial), which could shift stress distribution/magnitude.
- The jelly-roll CTE (20–40×10⁻⁶ 1/K) is an estimated placeholder, not a measured value
  for this specific cell chemistry.
- All interfaces assumed perfectly bonded (no contact/slip).
- A smaller, bounded stress concentration remains at the top edge free-edge/material
  junction — should be interpreted with caution, not as a literal peak.

## Recommendations for Further Work

- Replace the isotropic jelly-roll approximation with orthotropic properties (literature
  or cell-level testing), especially radial vs. hoop/axial stiffness.
- Obtain/measure an accurate CTE for the active battery material.
- Extend the study across multiple C-rates and states of charge to find worst-case
  thermal-stress conditions.
- Quantify cumulative displacement effects over many cycles (fatigue/interface wear).
- If interface debonding/slip is a concern, replace the bonded Form Union with contact
  pairs between domains.

## Author

Ranit Das

M.Tech - Solid Mechanics and Design

IIT Kanpur

---

