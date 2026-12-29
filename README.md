# SkySpy — UAV CAD, SimScale CFD & FDM Workflow

Aerodynamic design, CFD validation, and additive manufacturing artifacts for the **SkySpy** UAV airframe, co-developed with **Saatvik S (Ollie)** at Dayananda Sagar University.

## Highlights
- **CFD Setup:** Steady-state incompressible RANS with $k-\omega$ SST turbulence modeling in SimScale (1,000 iterations).
- **Key Pressure Metrics:** Peak stagnation pressure of **+251.6 Pa** and minimum suction peak of **-418.2 Pa**.
- **Manufacturing Spec:** FDM in PLA/ePLA (0.2 mm layer height, 15% gyroid infill; Robu.in workflow).

## Repository Layout
- `docs/Skyspy.pdf` — Engineering report covering OML/CAD hygiene, boundary setup, convergence, mesh refinements, and FDM specs
- `cad/skyspy_final.stl` — Final 3D-printable airframe STL
- `media/final_image.png` — Visual preview / render
