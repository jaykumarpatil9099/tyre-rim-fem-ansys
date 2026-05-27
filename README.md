# Tyre–Rim Assembly — Explicit Dynamics FEM (ANSYS)

Explicit finite element analysis of a vehicle wheel assembly under bump impact loading. The model captures multi-material nonlinear behaviour across the rim, tyre body, and reinforcement components to evaluate deformation and stress distribution under real-world impact conditions.

**Author:** Jaykumar Patil  
**Toolchain:** ANSYS Explicit Dynamics (Workbench)  
**Context:** M.Sc. Vehicle Engineering — Hochschule Trier

Pairs with the [Vehicle Dynamics Models toolkit](https://github.com/jaykumarpatil9099/vehicle-dynamics-models-matlab-simulink) and the [GT3 Lap Time Simulator](https://github.com/jaykumarpatil9099/gt3-lap-time-simulator).

---

## Why explicit dynamics

Wheel impact against a kerb or road bump is a high-rate transient event. Implicit solvers struggle here: contact conditions change rapidly, rubber undergoes large nonlinear deformation, and the load pulse duration is on the order of milliseconds. Explicit time integration advances the solution in very small time steps sized by the Courant condition — this makes it numerically stable for exactly this class of problem without requiring global matrix assembly per step.

The choice of explicit dynamics over a static structural analysis reflects the physics: a quasi-static rim stress check misses the inertial load amplification that occurs during an impact, and it cannot capture the propagation of stress waves through the assembly.

---

## Assembly and materials

| Component | Material | Behaviour |
|---|---|---|
| Rim | Aluminium alloy | Elastic–plastic (bilinear isotropic hardening) |
| Tyre body | Rubber | Hyperelastic (large-deformation incompressible) |
| Belt | Stainless steel | Elastic–plastic |
| Bead | Stainless steel | Elastic–plastic |

The multi-material assembly requires compatible contact definitions at each interface. The tyre–rim bead contact is particularly important: under impact the bead load path transfers force from the tyre carcass into the rim flange, and poorly defined contact there produces unrealistic rim stress concentrations.

---

## Load case

The wheel is loaded by a bump impact at a specified approach speed. An initial velocity condition is applied to the assembly, and a rigid impactor (representing the bump or kerb edge) provides the contact force. The analysis runs for the duration of the impact pulse — from first contact through peak deflection and partial rebound.

Key outputs tracked:
- **Deformation** — total displacement of the rim and tyre at peak load
- **Von Mises stress** — stress distribution across the rim, identifying high-stress regions at the rim flange and spoke roots
- **Plastic strain** — whether the rim yields locally and where
- **Contact force** — reaction force at the impactor over time

---

## What this shows

Explicit dynamics of a multi-material wheel assembly is a non-trivial modelling task for two reasons:

**Material contrast.** Rubber and aluminium differ by roughly three orders of magnitude in stiffness. A single mesh that resolves both materials' behaviour requires careful element sizing — too coarse in the rubber and the hyperelastic deformation is inaccurate; too fine everywhere and the explicit time step (constrained by the stiffest element) becomes prohibitively small.

**Contact topology.** Three contact pairs exist: tyre–rim (bead), belt–rubber, and tyre–impactor. Each needs its own formulation. The belt and bead are embedded in the rubber body, so the belt–rubber interface can use bonded contact or tied nodes; the tyre–impactor and tyre–rim bead interfaces require penalty or Lagrange multiplier contact to handle separation correctly.

The stress distribution result tells you which region of the rim is load-critical under impact — the rim flange and the spoke–barrel junction are typical hot spots — and whether the wall thickness is sufficient to keep the rim in the elastic regime under the specified impact speed.

---

## Folder structure

```
tyre-rim-fem-ansys/
├── report/
│   └── tyre_rim_explicit_dynamics_report.pdf   ← full write-up
├── figures/
│   ├── fig_assembly_mesh.png                   ← meshed assembly view
│   ├── fig_vonmises_rim_peak.png               ← peak Von Mises on rim
│   ├── fig_deformation_total.png               ← total deformation at peak load
│   └── fig_contact_force_time.png              ← impactor reaction force vs time
├── README.md
└── LICENSE
```

---

## Background

This project was completed as part of the M.Sc. Vehicle Engineering programme at Hochschule Trier, within the Finite Element Analysis module. It complements the MATLAB-based vehicle dynamics work in the rest of this portfolio by addressing structural rather than kinematic tyre behaviour — the same tyre that generates the Magic Formula slip curves in the lap simulator must also survive the impact loads it sees on the road.

The combination of structural (FEM) and dynamic (vehicle simulation) tyre modelling is directly relevant to GT3 race-engineering support: tyre and rim integrity under kerb strikes is a practical concern in endurance racing, and simulation-based evidence supports pre-event setup decisions about tyre pressures and ride-height trade-offs.
