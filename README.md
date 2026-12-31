# LGA1700 CPU water block

A liquid cooler for a CPU, with 250 W going from the CPU block through thermal paste into a copper cold plate, and from there through fine fins into the water. The geometry is meshed with Tessera and solved with OpenFOAM 14, and the temperatures are held against my 1D model of the same block.

This is a challenging case because it is a multi-part CFD simulation: five parts, conjugate heat transfer, a thermal contact resistance and a porous fin block.

| | |
| --- | --- |
| Compared with | my 1D model, [LGA1700-Water-Block-1D-Thermal-Model](https://github.com/Ultravis66/LGA1700-Water-Block-1D-Thermal-Model): a network of thermal resistances with two zones, fins and outlet |
| Geometry | based on the [EK-CPU Lignum on GrabCAD](https://grabcad.com/library/ek-cpu-lignum-1), which I simplified and made ready for CFD. The CAD file is not in this repository, see [Geometry](#geometry) |

## Results

**Baseline: 0.01 kg/s of water at 26.85 °C, 250 W**

| | 1D model | Tessera, snapped | Tessera, cut cells |
| --- | --- | --- | --- |
| CPU block, mean | 73.2 °C | 72.8 °C | 72.7 °C |
| CPU block, hottest | – | 74.9 °C | 75.0 °C |
| Cold plate | 37.8 °C | 37.2 °C | 37.2 °C |
| Water at the outlet | 32.8 °C | 32.8 °C | 32.8 °C |
| Cells | – | 0.65 million | 1.42 million |

A finer snapped mesh (1.51 million cells) gives the same: CPU 72.8 °C, plate 37.0 °C instead of 37.2 °C.

The outlet temperature has an exact answer, because all 250 W must leave with the water: 26.85 + 250 / (0.01 × 4181.72) = 32.83 °C.

**CPU block, mean temperature at the three operating points**

| | 1D model | Tessera, snapped | Tessera, cut cells |
| --- | --- | --- | --- |
| Baseline | 73.2 °C | 72.8 °C | 72.7 °C |
| Four times the water, 0.04 kg/s | 68.8 °C | 69.3 °C | 69.2 °C |
| Better thermal paste, 1.0e-4 m²K/W | 50.8 °C | 50.4 °C | 50.2 °C |

![operating points](pictures/operating_points.png)

**Cold plate, mean temperature**

| | 1D model | Tessera, snapped | Tessera, cut cells |
| --- | --- | --- | --- |
| Baseline | 37.8 °C | 37.2 °C | 37.2 °C |
| Four times the water, 0.04 kg/s | 33.5 °C | 32.2 °C | 32.0 °C |
| Better thermal paste, 1.0e-4 m²K/W | 37.8 °C | 36.9 °C | 36.7 °C |

| Snapped | Cut cells |
| --- | --- |
| ![CPU block, snapped mesh](pictures/cpu_snapped_baseline.png) | ![CPU block, cut cells](pictures/cpu_cut_baseline.png) |
| ![middle plane, snapped mesh](pictures/section_full_snapped_baseline.png) | ![middle plane, cut cells](pictures/section_full_cut_baseline.png) |
| ![streamlines, snapped mesh](pictures/stream_snapped_baseline.png) | ![streamlines, cut cells](pictures/stream_cut_baseline.png) |

The coolest spot is under the water inlet, and the block gets warmer towards the corners.

### How much of this is a real test?

* **The 1D model is not a measurement.** Its two heat transfer coefficients were set so that it matches an earlier 3D simulation of mine at the baseline. Agreement there shows that the two 3D simulations agree. At the other two points the model predicts on its own.
* **The thermal paste is an input.** Of the 46 °C between the water inlet and the CPU, it alone takes about 37 °C. The flow, the fins and the copper decide the rest, and the cold plate shows that part.
* **How the better paste went into the 1D model.** Its contact resistance, 0.1414 K/W, is the one between the mean temperatures of the CPU and the plate, not that of the paste alone. Only the paste changes: from 2.5e-4 to 1.0e-4 m²K/W over the contact area of 16.75 cm² takes 0.0895 K/W off, which leaves 0.0519 K/W. Scaling the whole 0.1414 K/W by 0.4 would give 51.9 °C.
* **Where they differ.** The cold plate is up to 1.5 °C cooler in Tessera than in the 1D model, most at four times the water. The 1D model keeps its heat transfer coefficients the same when more water flows; in the 3D simulation the heat transfer gets better.

### Convergence: the energy equation needs an under-relaxation factor of 1

![convergence with two under-relaxation factors for the energy](pictures/convergence.png)

The under-relaxation factor of the energy has to be 1.0 in electronics cooling cases like this one; otherwise the temperatures drift upwards very slowly. With 0.7 (snapped mesh, baseline) the cold plate was still creeping upwards after 1000 steps. With 1.0 the temperatures were within 0.1 °C of their final values after about 200 steps. Both runs end at the same place: 72.8 °C for the CPU and 37.2 °C for the plate.

Tessera now uses 1.0 by itself for liquids and for heat transfer with solids. The cut-cell baseline and the snapped runs at 0.01 kg/s were run with 0.7 for 1300 to 2400 steps; the others use 1.0. A run was stopped when the mean temperatures of the CPU and of the plate had changed by less than 0.01 °C in 80 to 100 steps. The exception is the cut-cell run at four times the water, which was stopped while it still swung by 0.014 °C.

## The conductivity of the fin block

The fin block conducts 217 W/mK along the fins. This is an estimate, worked out from the surface area of the fins and the width of the gaps between them:

k = ε · k_water + (1 − ε) · k_copper ≈ 217 W/mK, with ε the share of water

To see how much this number matters, Tessera was run a second time with half of it:

| Fin block conducts (along the fins) | Case | CPU, mean |
| --- | --- | --- |
| 217 W/mK | snapped | 72.8 °C |
| 109 W/mK | snapped | 73.7 °C |
| 217 W/mK | cut cells | 72.7 °C |
| 109 W/mK | cut cells | 73.6 °C |

Half the conductivity makes the CPU 0.9 °C warmer.

## Geometry

The original is the [EK-CPU Lignum on GrabCAD](https://grabcad.com/library/ek-cpu-lignum-1), a model of the whole cooler. For the simulation I took off the mounting hardware and the outer shape, drew the water inside as bodies of its own, replaced the single fins by one porous block, and put a plain block in the place of the CPU. The file goes back to somebody else's model, so it is described here and not handed on:

| Body | Size (length × width × height) |
| --- | --- |
| CPU block | 45 × 37.5 × 4 mm |
| Cold plate, copper | 58 × 58 × 5.5 mm |
| Fins with the water between them, porous | 40.5 × 32 × 2.2 mm |
| Water, inlet side | 14.29 × 31 × 18.9 mm |
| Water, outlet side | 48 × 48 × 20.4 mm |

## Set-up

| | |
| --- | --- |
| Solver | OpenFOAM 14, steady, segregated, k-omega SST |
| Water | 997.561 kg/m³, 8.8871e-4 Pa s, 4181.72 J/kgK, 0.620271 W/mK, constant |
| Cold plate, copper | 8940 kg/m³, 386 J/kgK, 398 W/mK |
| CPU block, silicon | 2329 kg/m³, 702 J/kgK, 124 W/mK, 250 W spread evenly |
| Thermal paste | contact resistance 2.5e-4 m²K/W |
| Fins, flow resistance | 1e5 kg/m³s and 1.5 kg/m⁴ along the fins; blocked from fin to fin |
| Fins, conductivity | 217 W/mK along the fins, 1 W/mK from fin to fin |
| Inlet | 0.01 kg/s at 26.85 °C, turbulence 1 % with a length of 1 mm |
| Outlet | 0 Pa |
| Outside walls | no heat loss |

The water properties are constant; the water only warms by 6 °C. From fin to fin the water is blocked with a resistance 1000 times the one along the fins.

## Meshes

| | Snapped | Cut cells |
| --- | --- | --- |
| Cells, all parts | 648,027 | 1,421,347 |
| Water and fins | 498,339 | 1,289,514 |
| Cold plate | 147,000 | 125,728 |
| CPU block | 2,688 | 6,105 |
| Water: largest cell / at the walls | 1.1 / 0.275 mm | 1.1 / 0.275 mm |
| Fins: largest cell / at the walls | 1.1 / 0.275 mm | 1.1 / 0.275 mm |
| Cold plate: largest cell / at the walls | 1.6 / 0.4 mm | 1.6 / 0.4 mm |
| CPU block | 1.1 mm | 1.1 mm |

![snapped mesh, cut open](pictures/mesh_3d_snapped.png)

![snapped mesh on the middle plane](pictures/mesh_section_snapped.png)

![cut-cell mesh, cut open](pictures/mesh_3d_cut.png)

![cut-cell mesh on the middle plane](pictures/mesh_section_cut.png)

The fin block runs out to a sharp edge at both ends. The snapped mesh cuts off the last bit of that edge, about 0.2 mm; it is the small white spot in the close-up. The cut cells follow the edge to its end. The volumes of all parts are within 0.22 % of the CAD file.

## How to repeat it in the Tessera GUI

1. **Pre-processor:** open a STEP file with the five bodies above and scale it by 0.001 if it is in mm. Click the top of the middle pipe and name it `inlet`, the top of the outer pipe `outlet`. Export as a new case.
2. **Mesher, "Parts...":** the five bodies are found from the file. Set the three water bodies to fluid, the plate and the CPU to solid. Give each part its cell sizes (table above), "Mesh all parts", then "Join the parts".
3. **Simulation:** compressible flow with constant density and energy, k-omega SST, water as above. Mass flow inlet, pressure outlet. Copper and silicon for the two solids, 250 W as heat source in the CPU, a contact resistance between CPU and plate.
4. **Porous region** on the fins: "One blocked direction (straight fins, parallel plates)", and "Solid conducts heat" with the conductivities of the fins.
5. Run. After changing the inlet or the paste, choose "Start fresh": a continued run keeps its old boundary values.

## Files

| Folder | Content |
| --- | --- |
| `setup/` | for each mesh: the mesh settings of the five parts, and the complete baseline case without the mesh and the surfaces |
| `results/` | `summary.csv`, `one_dimensional_model.csv` (the 1D model at the same three points), and for each run the settings and the temperatures at every step |
| `pictures/` | all pictures |

## Licence

GPL-3.0, as Tessera: see [LICENSE](LICENSE). The original cooler model belongs to its author on GrabCAD and is not included here.
