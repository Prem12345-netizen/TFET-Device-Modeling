# Tunnel FET (TFET) Device Modeling & TCAD Simulation

TCAD device simulation and Band-to-Band Tunneling (BTBT) physics analysis for a **Double-Gate Tunnel Field-Effect Transistor (DG-TFET)** simulated using **Cogenda Genius TCAD**.

---

## Simulation Setup (`tcad_simulation/tfet.inp`)

- **Device**: Double-gate TFET (`gate1` & `gate2` interconnected, gate workfunction `4.6 eV`, `T = 300 K`)
- **Physics Models**:
  - Local Band-to-Band Tunneling (`bbt=Local`, `A.BTBT = 8.92e22`, `B.BTBT = 2.25e07`)
  - Fermi-Dirac carrier statistics (`fermi=true`)
  - Lombardi mobility model (`Model=Lombardi`)
- **Solver & Sweeps**:
  - `Poisson` initialization followed by `DDML1` (`ls=MUMPS`)
  - Drain ramp: `Vds = 0 -> 1.0 V` (`0.02 V` step, `ramp1.dat`)
  - Gate transfer sweep at `Vds = 1.0 V`: `Vgs = 0 -> 1.5 V` (`0.01 V` step, `result.dat`, `IV.plt`)
- **Exports**: `.drw`, `.sim`, `.tif`, `.vtu` (VTK), `.cgns`, and extracted plot images.

---

## TCAD Device Structure & Simulation Plots

### Visual TCAD Device Structure (`tfet.drw`)
![Visual TCAD tfet.drw Structure](tcad_simulation/tfet_drw_structure.jpg)

### Mesh & Transfer Curve (`I-V`)
| Double-Gate TFET Mesh | `I_D`–`V_GS` Curve |
| :---: | :---: |
| ![TFET Structure](tcad_simulation/TFFET.png) | ![TFET I-V Curve](tcad_simulation/iv.png) |

### 2D Electric Field & 1D Band / Field Cutline
![TFET 2D Electric Field](images/tcad_2d_field_map.png)
![TFET 1D Cutline Band and Field](images/tcad_1d_cutline_band_field.png)

---

## Repository Structure

```text
├── tcad_simulation/
│   ├── tfet.inp                    # Main Cogenda Genius simulation deck
│   ├── tfet.drw                    # Device structure / drawing file
│   ├── tfet.tif / tfet.sim         # Mesh & simulation structure files
│   ├── IV.plt / result.dat / ramp1.dat  # Transfer & drain ramp I-V data
│   ├── result.vtu / result.cgns    # 2D field & band visualization exports
│   ├── TFFET.png, iv.png, 1-3.png  # Simulation plot screenshots
│   └── scripts/                    # Standalone Genius structure/Id-Vg/Id-Vd decks (.inp)
└── images/                         # TCAD 1D/2D plots & BTBT physics diagrams
```
