# Siemens S7-1200 labs · Sorting and motion control

Two TIA Portal lab reports from Kazakh-British Technical University, 2026. The first follows a conveyor stop from a weight sensor to the operator panel. The second traces a stepper motor enable command through the PLC program and axis diagnostics.

| [Practice 10 · Conveyor sorting](Practice_10.pdf) | [Practice 11 · Stepper motor positioning](Practice_11.pdf) |
| --- | --- |
| [![WinCC panel showing the active Soft_belt route for a 12 kg parcel](docs/parcel-hmi.jpg)](Practice_10.pdf) | [![Axis_1 diagnostics showing inactive Enabled, Ready and Standstill bits](docs/axis-diagnostics.png)](Practice_11.pdf) |
| **23 pages** · WinCC Runtime, Figure 12, p. 18 | **8 pages** · Axis diagnostics, Figure 8, p. 7 |

## Practice 10 · When does RESET restart the conveyor?

A Cause and Effect Matrix (CEM) controls four destination conveyors. A bag heavier than 25 kg stops the line. The **set** action takes priority over **reset**, so the operator cannot clear the stop while the bag is still overweight.

| Simulation step | Observed response |
| --- | --- |
| Set the weight to 26 kg | All four routes switch off. The overweight and stop indicators light up. |
| Press RESET at 26 kg | The stop stays active. |
| Return the weight to 15 kg and press RESET | The stop clears and the main conveyor restarts. |

[Table 6, p. 13](Practice_10.pdf#page=13) lists the test sequence. Figures 5–8 show the matrix, its call in OB1, the KTP700 Basic panel and the S7-PLCSIM V21 tags.

The parcel sorter uses a separate rule. For a **12 kg fragile parcel**, pressing Confirm selects `Soft_belt`. Releasing Confirm preserves the route until the parcel leaves the sensor. A **35 kg parcel** goes straight to inspection because it exceeds the 30 kg limit. [Parcel sorting tests, pp. 14–19](Practice_10.pdf#page=14)

## Practice 11 · Did the axis enable?

The CPU 1214C DC/DC/DC uses pulse train output (PTO) to command a stepper drive. The `Axis_1` technology object assigns pulses to `%Q0.0` and direction to `%Q0.1`. With 6,400 pulses per revolution, each pulse represents 0.05625°. A 90° command therefore corresponds to 1,600 pulses.

The program uses `MC_Power` and `MC_Reset` for axis control, `MC_MoveRelative` for a specified distance and `MC_MoveJog` for manual movement.

**Simulation result.** The project compiled and loaded into S7-PLCSIM. With `MC_Power.Enable = TRUE`, both `Status` and `Error` stayed `FALSE`. The diagnostic window displayed “OK”, but the Enabled, Ready and Standstill bits remained off. The simulation did not verify axis enable or movement. Those checks require the physical controller and drive.

[Axis configuration, pp. 3–4](Practice_11.pdf#page=3) · [Online monitoring and diagnostics, pp. 6–7](Practice_11.pdf#page=6)
