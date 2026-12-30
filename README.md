# 413 kWp Grid-Connected Rooftop PV Plant, Bogura, Bangladesh

Design and PVsyst simulation of a rooftop solar plant on three poultry sheds at Nourish Poultry & Hatchery Ltd., Naishimul, Sherpur, Bogura (24.586° N, 89.398° E).

The work covers string sizing, MPPT and inverter allocation, DC and AC cable sizing, earthing, lightning protection, and an hourly energy simulation in PVsyst 8.1.8. It was prepared by **Ankon Das Joy** as a course final assignment.

## Key results

| Quantity | Value |
| --- | --- |
| DC capacity | 413.22 kWp (582 × 710 Wp) |
| AC capacity | 330 kW (3 × 110 kW) |
| DC/AC ratio | 1.25 |
| Energy to grid | 537.2 MWh/year |
| Specific yield | 1300 kWh/kWp/year |
| Performance ratio | 81.85 % |
| Near-shading loss | 0.19 % |

These are simulated values. They depend on synthetic weather data and on assumed losses for soiling, temperature and downtime.

## Repository contents

| File | What it contains |
| --- | --- |
| [`Design_Report_course_final_Ankon_Das_Joy.pdf`](Design_Report_course_final_Ankon_Das_Joy.pdf) | Design report (5 pages): calculations, single-line diagram, lightning protection drawing and string layout |
| [`Simulation_report_course_final_Ankon_Das_Joy.pdf`](Simulation_report_course_final_Ankon_Das_Joy.pdf) | PVsyst report (13 pages): inputs, 3D scene, monthly results and loss diagram |
| [`PVsyst_course_final_Ankon_Das_Joy.zip`](PVsyst_course_final_Ankon_Das_Joy.zip) | PVsyst source files, listed below |

The zip file contains:

- `course_final.PRJ`: project and site definition
- `course_final.VC0`: simulated variant, with the system, 3D scene, losses and results
- `Naishimul_Bogura_MN90_SYN.MET`: synthetic hourly weather data from Meteonorm 9.0

## Design summary

### Equipment

| Item | Selection |
| --- | --- |
| PV module | Trina Solar TSM-NEG21C.20, 710 Wp |
| Inverter | SMA Sunny Tripower STP 110-60, 110 kW, 12 MPPTs |
| Mounting | Flush on a 12° gable roof, landscape, facing south and north |
| Grid connection | 3-phase, 400 V, 50 Hz, net metering, one meter per inverter |

### String and inverter allocation

Each of the 36 MPPTs takes one string. Two strings in parallel would draw 34.7 A, which is above the 26 A MPPT limit. No MPPT mixes roof orientations or string lengths.

| Inverter | 16-module strings | 17-module strings | Modules | DC power |
| --- | --- | --- | --- | --- |
| INV 1 | 10 on Shed 1 North | 2 on Shed 2 North | 194 | 137.74 kWp |
| INV 2 | 10 on Shed 2 South | 2 on Shed 1 South | 194 | 137.74 kWp |
| INV 3 | 10 on Shed 3 South | 2 on Shed 1 South | 194 | 137.74 kWp |

String voltages stay within the inverter limits. The highest open-circuit voltage is 873 V at 5 °C (limit 1100 V). The lowest operating voltage is 569 V at 70 °C (500 V needed for full power).

### Cables and protection

| Part | Selection | Check |
| --- | --- | --- |
| DC string cable | 4 mm² Cu, H1Z2Z2-K | Voltage drop up to 0.79 % (target 1.5 %) |
| AC feeder, one per inverter | 3C × 95 mm² Cu XLPE + 50 mm² PE, 105 m | Voltage drop 1.78 % (target 2.5 %) |
| AC breaker | 200 A MCCB per inverter | Cable carries 222 A after derating |
| Earthing | 50 mm² Cu ring round each shed, with rods | Target 10 Ω or less |
| Lightning protection | 11 air rods and 16 down conductors per shed | IEC 62305, class III assumed |
| Surge protection | Type 1+2 on the DC side; Type 2 and Type 1+2 on the AC side | See section 4.4 of the design report |

## Simulation results

| Month | Irradiation on modules (kWh/m²) | Energy to grid (MWh) | Performance ratio |
| --- | ---: | ---: | ---: |
| January | 124.4 | 38.5 | 0.748 |
| February | 134.4 | 46.2 | 0.833 |
| March | 172.1 | 54.8 | 0.770 |
| April | 159.4 | 51.1 | 0.776 |
| May | 149.5 | 51.6 | 0.835 |
| June | 124.4 | 43.3 | 0.842 |
| July | 118.4 | 41.4 | 0.845 |
| August | 124.5 | 43.4 | 0.843 |
| September | 119.3 | 41.5 | 0.842 |
| October | 128.7 | 44.5 | 0.837 |
| November | 119.4 | 41.5 | 0.840 |
| December | 113.7 | 39.6 | 0.842 |
| **Year** | **1588.4** | **537.2** | **0.818** |

The performance ratio is lower in January, March and April because the simulated outages fall in those months.

Temperature is the largest single loss (6.62 %), followed by soiling (2.83 %), reflection at the glass (2.77 %) and system downtime (2.20 %).

## Opening the PVsyst project

You need PVsyst 8.1.8 or later.

1. Download and extract `PVsyst_course_final_Ankon_Das_Joy.zip`.
2. Open your PVsyst workspace folder. The default is `C:\Users\<username>\PVsyst8.1_Data`.
3. Copy `course_final.PRJ` and `course_final.VC0` into `Projects`.
4. Copy `Naishimul_Bogura_MN90_SYN.MET` into `Meteo`.
5. Start PVsyst and load the project `course_final`.

The module and inverter come from the original PVsyst database, so their files are not in the zip. The separate site file (`Naishimul_Bogura_MN90.SIT`) is not included either, but the site data is stored inside the project file.

If you only want the results, read the simulation report. It does not need PVsyst.

## Assumptions and limits

This is a course design, not a construction document. The following were assumed and need checking on site:

- 10 m spacing between sheds
- Soil resistivity of 100 Ω·m
- Lightning protection class III, without an IEC 62305-2 risk assessment
- Maximum cell temperature of 70 °C
- Average soiling loss of 2.8 % and 2 % downtime

The utility fault level, the AC cable route and Trina's permitted clamping positions for landscape mounting also need to be confirmed. Shed 4 is reserved, so it carries no PV and is not modelled.

## Standards used

IEC 60228, IEC 60364-5-52, IEC 60364-5-54, IEC 62305-1 to -4, IEC 61643-32, IEEE 80 and EN 50618.

## Author

Ankon Das Joy
