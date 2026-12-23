# Siemens S7-1200 labs · PLC logic, motion and WinCC

Four TIA Portal labs from Kazakh-British Technical University, 2026. Practices 10 and 11 cover conveyor routing and stepper motor positioning. Practices 12 and 13 include TIA Portal V21 projects for a filling line and a multi-tank process.

| [Practice 10 · Conveyor sorting](Practice_10.pdf) | [Practice 11 · Stepper motor positioning](Practice_11.pdf) |
| --- | --- |
| [![WinCC panel showing the active Soft_belt route for a 12 kg parcel](docs/parcel-hmi.jpg)](Practice_10.pdf) | [![Axis_1 diagnostics showing inactive Enabled, Ready and Standstill bits](docs/axis-diagnostics.png)](Practice_11.pdf) |
| **23 pages** · WinCC Runtime, Figure 12, p. 18 | **8 pages** · Axis diagnostics, Figure 8, p. 7 |

| [Practice 12 · WinCC and filling line](Practice_12.pdf) | [Practice 13 · Multi-tank control](Practice_13.pdf) |
| --- | --- |
| [![Container under the second dosing valve in WinCC Runtime](docs/filling-line.png)](Practice_12.pdf) | [![MultiTank screen showing the mixer at 60.2 °C during stabilization](docs/multi-tank.png)](Practice_13.pdf) |
| [Report · 12 pages](Practice_12.pdf) · [TIA Portal project ZIP](Practice_12.zip) | [Report · 11 pages](Practice_13.pdf) · [TIA Portal project ZIP](Practice_13.zip) |

Extract the full ZIP, then open `Practice_12/Practice_12.ap21` or `Practice_13/Practice_13.ap21` in TIA Portal V21. Keep the project folders intact. The reports describe tests with S7-PLCSIM and WinCC RT Advanced.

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

## Practice 12 · How does the filling line select a valve?

A SIMATIC PC station communicates with a CPU 1214C over PROFINET. Two LAD functions called from OB1 drive separate WinCC screens.

- **Heated tank and hopper** — `Tank [FC2]` controls the inlet valve, burner and pump. The operator can follow the simulated temperature and level as the tank fills and heats.
- **Filling line** — `Conv [FC1]` tracks the container through three dosing zones. In [Figure 9, p. 9](Practice_12.pdf#page=9), the container is in zone Z2 and valve V2 is open.

## Practice 13 · When should the mixer drain to the emergency tank?

Two feed tanks supply a heated mixer. The PLC scales sensor readings, controls the transfer to the main tank and integrates flow to track the transferred and diverted volumes. The [MultiTank screen](Practice_13.pdf#page=8) shows the process during stabilization.

| Simulated fault | Response reported in Practice 13 |
| --- | --- |
| Pump feedback lost during transfer | After 2 seconds, the controller raises an alarm, stops the sequence and diverts liquid to the emergency tank. |
| Sensor fault | The sequence stops without diversion. |
| Emergency tank above 80% | The controller blocks diversion and requests operator intervention. |
