# Mini-Turbojet Engine — Hardware Build (In Progress)

> Propane-fueled gas-turbine engine built from a Garrett T2/T3 turbocharger core, with a LabVIEW-instrumented test stand logging thrust, EGT, N1 RPM, and fuel flow. Combustor design validated in ANSYS Fluent; structural margin checked in ANSYS Mechanical.

**Status:** Design phase (Q3 2026) · Target completion Dec 2026.

## Project goals

- Design a propane combustor that delivers stable ignition and run-up to self-sustaining operation on a Garrett T-class turbocharger core
- Build an instrumented test stand capable of resolving:
  - **Thrust** (force transducer or strain-gauge load cell)
  - **EGT** (K-type thermocouple downstream of turbine)
  - **N1 RPM** (Hall-effect sensor on compressor)
  - **Fuel flow** (calibrated needle valve + flow meter)
- Validate combustor design via ANSYS Fluent CFD (combustion + turbulent flow)
- Validate structural integrity of combustor flame tube and engine mount via ANSYS Mechanical
- Acquire and post-process all test data through a LabVIEW DAQ system
- Document the build end-to-end for public reference

## Build plan

| Phase | Date Range | Deliverable |
|---|---|---|
| Design + CAD | Aug 2026 | SolidWorks assembly, BoM, ANSYS combustor CFD |
| Procurement | Sep 2026 | Turbo, fuel system, instrumentation arrives |
| Assembly | Oct 2026 | Engine + test stand integrated |
| Cold flow + ignition | Nov 2026 | First successful runs, instrumentation calibrated |
| Performance test | Dec 2026 | Full-power runs, data logged, video captured |

## Bill of Materials (planned)

| Item | Source | Estimated Cost |
|---|---|---|
| Garrett T2/T3 turbocharger core | eBay (used) | $80–$200 |
| Propane regulator + needle valve | McMaster-Carr | $80 |
| Stainless steel flame tube | McMaster-Carr (304 SS tubing) | $60 |
| K-type thermocouples + amplifier | Digi-Key / Amazon | $40 |
| Hall-effect RPM sensor | Digi-Key | $20 |
| Load cell + amplifier | Amazon | $60 |
| LabVIEW DAQ (NI USB-6008 or compatible) | NI student price | $165 |
| Fuel-flow meter (low flow) | Omega / eBay | $80 |
| Frame, fasteners, miscellaneous | McMaster-Carr | $150 |
| Propane tank + safety gear | Local | $100 |
| Contingency (20%) |  | $200 |
| **Total** |  | **~$1,200** |

## Safety

This project involves combustion at high temperatures and rotating components at very high RPM. Build will follow established hobbyist gas-turbine safety practices:

- All instrumentation runs from a safe blast distance
- Engine mounted to a steel test stand bolted to a concrete pad
- Containment shield in line with rotating components
- Fire extinguishers (Class B + dry chemical) on site
- Emergency fuel shutoff accessible without approaching the engine
- All runs in an open outdoor area with no people downstream of exhaust

## References

- Mattingly, *Elements of Propulsion: Gas Turbines and Rockets* (AIAA, 2nd ed.)
- Saravanamuttoo, *Gas Turbine Theory*
- Integza (YouTube): hobbyist gas-turbine design references
- RC Groups forum, turbine engines section: build-thread case studies

## Tools

SolidWorks · ANSYS Fluent · ANSYS Mechanical · LabVIEW · Excel (for post-test data reduction)

## License

MIT (documentation and code); build materials per individual vendor terms.
