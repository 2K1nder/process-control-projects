# Process control and industrial networks

**KBTU · 2026 · Five engineering reports**

This collection covers two team projects on water pumping and two individual Siemens S7-1200 labs. The reports document how we moved from process diagrams to controller logic, operator screens and simulation tests.

## Pumping systems

| [Urban water supply](sis2.pdf) | [Single-pump control](Industrial%20Network/SIS2.pdf) |
| --- | --- |
| [![WinCC process display from the companion Siemens project](https://raw.githubusercontent.com/2K1nder/s7-1200-pumping-station/main/docs/hmi.png)](https://github.com/2K1nder/s7-1200-pumping-station) | [![Harmony panel design from the companion Modicon project](https://raw.githubusercontent.com/2K1nder/m241-modbus-pump-control/main/docs/hmi.png)](https://github.com/2K1nder/m241-modbus-pump-control) |
| How should two pumps share the load as demand changes? | How do the PLC, operator panel and variable frequency drive exchange commands and feedback? |
| [Siemens source and PID comparison](https://github.com/2K1nder/s7-1200-pumping-station) | [Modicon source and OPC UA trace](https://github.com/2K1nder/m241-modbus-pump-control) |

The screens above come from the companion projects. The reports below cover earlier design stages. Original team credits appear on the cover pages.

### Reading guide

| Report | Pages | Where to start |
| --- | ---: | --- |
| [Urban pumping station](sis2.pdf) | 16 | Page 6 for the P&ID, page 8 for the control flowchart and page 10 for the plant model boundaries. |
| [Industrial networks · Equipment and interfaces](Industrial%20Network/SIS1.PDF) | 19 | Start with the process description on page 8, then follow the sensor, M241 controller and ATV630 drive. |
| [Industrial networks · Control scenarios](Industrial%20Network/SIS2.pdf) | 51 | Page 17 introduces the control logic. Pages 33–49 define 14 scenarios and expected behavior. The design tables alone do not establish test results. |

## Siemens S7-1200 labs

### [Practice 10 · Sorting with a Cause and Effect Matrix](Practice_10.pdf)

**23 pages · STEP 7 · WinCC Basic · S7-PLCSIM V21**

A 26 kg bag triggers an overweight stop. What happens if the operator presses reset while the bag is still there? The stop remains active because the set input takes priority. Table 6 on page 13 gives the test sequence.

| Pages | Exercise | What to compare |
| --- | --- | --- |
| 5–7 | Luggage filtering | Matrix inputs and outputs against the block call in OB1 |
| 8–13 | Routing to four destinations | The KTP700 screen and simulated PLC tags |
| 14–19 | Parcel sorting | The latched route for a 12 kg fragile parcel and the inspection response for a 35 kg parcel |

### Practice 11 · Stepper motor positioning

**8 pages · TIA Portal · Pulse train output**

The report covers axis configuration, mechanics and motion control blocks. Pages 6–7 discuss the limits of the simulation. The exercise does not establish physical axis movement.

[Structured Text exercises](https://github.com/2K1nder/structured-text-projects) · [Project portfolio](https://github.com/2K1nder) · [License](LICENSE)
