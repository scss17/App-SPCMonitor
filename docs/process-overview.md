# Process overview

This document explains the manufacturing process that the app monitors. It gives context to the data, the control charts and the defect model.

## 1. The product

A prescription **lens** is made by **casting**: liquid monomer is poured between two glass molds that are held together by a plastic ring called a **gasket**. The gasket seals the cavity and defines the lens edge and thickness while the monomer cures.

Gaskets are produced in-house on **injection-molding machines (IMMs)**. They are stored for about **72 hours** and then sent to the casting area.

The important point is that **the defects are measured on the lens, but their root cause is partly in how the gasket was molded**. A gasket that is slightly out of shape, poorly packed or unevenly cooled can cause:

| Defect | Code | What it looks like | Likely link to the gasket |
|---|---|---|---|
| Blister | BI | Small raised bubble on the lens surface | Poor seal lets air in during filling and curing |
| Bubble | BU | Air bubble trapped inside the lens | Gasket deformation or leaks at the mold interface |
| Loose Top | LT | Gasket doesn't hold the top mold firmly | Gasket shrinkage or dimensional variation |

Each lens either has a defect or doesn't. Quality is reported as the **% of defective lenses per daily lot**.

## 2. How the injection-molding machine works

Each **shot** (one machine cycle) produces **4 gaskets**. A cycle has five phases:

```
 ┌──────────────┐   ┌─────────────┐   ┌──────────────┐   ┌─────────┐   ┌─────────┐
 │ 1. Recovery  │──►│ 2. Fill     │──►│ 3. Pack/Hold │──►│ 4. Cool │──►│ 5. Eject│
 │ (plasticize) │   │ (inject)    │   │              │   │         │   │         │
 └──────────────┘   └─────────────┘   └──────────────┘   └─────────┘   └─────────┘
   RT, NT             FT, IP            HP, C              BT
```

1. **Recovery (plastication).** The screw rotates and pulls back, melting plastic pellets and collecting a measured "shot" of melt in front of the screw. The heated **nozzle** keeps the melt at temperature.
   → *Recovery Time (RT)* and *Nozzle Temperature (NT)*.
2. **Fill (injection).** The screw moves forward fast and pushes the melt into the mold cavities.
   → *Fill Time (FT)* and *Injection Pressure (IP)*, the peak pressure needed to fill.
3. **Pack / Hold.** After the cavities are almost full, the machine switches to a lower **holding pressure** to compensate for shrinkage as the plastic cools. The melt left in front of the screw at the end of this phase is the **cushion**.
   → *Holding Pressure (HP)* and *Cushion (C)*.
4. **Cooling.** The part solidifies in the mold, which is kept at a controlled temperature by water circulating through the **mold block**.
   → *Block Temperature (BT)*.
5. **Ejection.** The mold opens and the 4 gaskets are ejected. The cycle restarts.

The machine controller (PLC) records the 7 parameters for every shot. In this demo, a **simulated sensor** sends each shot's values to the database in real time.

## 3. Why each parameter matters

| Parameter | If it's too low | If it's too high |
|---|---|---|
| FT, Fill Time | Fast fill, which can cause flash or trapped air | Melt cools before filling: short shots, weak weld lines |
| RT, Recovery Time | Usually stable. A drift signals material or screw issues | Inconsistent melt (wet material, worn screw) |
| IP, Injection Pressure | Incomplete fill | Flash, internal stress, dimensional change |
| HP, Holding Pressure | Sink marks, more shrinkage, undersized gasket | Overpacking, stress, flash |
| C, Cushion | Zero cushion means no pressure left to pack (critical) | Wasted material, inconsistent shot size |
| NT, Nozzle Temperature | Cold melt, high viscosity, incomplete fill | Material degradation |
| BT, Block Temperature | Fast cooling, internal stress | Slow cooling, more shrinkage, dimensional drift |

## 4. Setups and products

Different gasket models need different machine settings. A **setup** (1, 2 or 3) is one of these configurations. Each setup has its own **specification limits** (LSL, target, USL) for every parameter. Control charts must always be filtered by setup, because mixing setups would hide real shifts.

## 5. How the app monitors the process

- **Subgroups:** shots are grouped in samples of n = 10 (this matches the manual sample once taken per shift).
- **X̄-S charts:** per parameter and per setup, with control limits from a stable baseline period.
- **Nelson rules:** flag non-random patterns (spikes, shifts, trends, more variation) before parts go out of spec.
- **Pp / Ppk:** process performance against the spec limits. The target is Pp > 1.
- **Defect prediction (later phase):** daily lot defect % is modeled from the averaged parameters of the gaskets used that day (that is, shots from about 72 hours earlier).
