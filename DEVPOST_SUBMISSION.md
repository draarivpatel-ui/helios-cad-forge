# Helios-6 Parametric Solar Tracker - Devpost Submission

## Elevator pitch

Helios-6 is a browser-native parametric CAD, solar kinematics and KiCad inspection studio for a dual-axis solar tracker reference design. It links watertight gear geometry, clear-sky yield analysis, fabrication exports and a verified RP2040 telemetry node in one offline page.

## Links

- Live Demo: [https://aariv.xyz/helios-cad-forge/](https://aariv.xyz/helios-cad-forge/)
- Repository: [https://github.com/draarivpatel-ui/helios-cad-forge](https://github.com/draarivpatel-ui/helios-cad-forge)

## 60-second judge demo script

1. **0:00-0:08** Open the live workbench. Point to the header manifold badge and the top metrology strip for worm reduction, OpenSCAD volume match, tracker gain and telemetry BOM count.
2. **0:08-0:18** Click the **High-Torque M2.0 z30** preset. The gear module, teeth count, metrology cells, viewport mesh and live OpenSCAD source update together.
3. **0:18-0:28** Drag **Explode Factor**, select **02 Azimuth Worm Gear** in the assembly stack, then choose **Blueprint Wire** and **Top (+Z)** in the viewport toolbar. The HUD and canvas show the isolated mesh and camera state.
4. **0:28-0:38** Click **Tromso High Lat**, then **Sweep Day**. The stereographic sky dome, declination badge, daylight readout, energy bars, air-mass value and tracker pose update from the solar ephemeris engine.
5. **0:38-0:48** Type `INA219` in the inspector filter, then open the **RP2040 & Header Pinout** and **Live OpenSCAD Source** tabs. The PCB map, BOM, pinout and parametric source document the same reference design.
6. **0:48-1:00** In **Solar Yield & Kinematics Lab**, click **Verify Digest**, **Tamper Demo** and **Run Self-Tests**. Finish by pointing to the JSON, CSV, Markdown, `#hc=` link, `.SCAD`, `.STL` and BOM export buttons.

## Inspiration

Small solar tracker projects often split mechanical geometry, energy claims and electronics across disconnected files. Helios-6 was inspired by the idea that a judge or builder should be able to inspect every claim from one reproducible browser workbench.

## What it does

- Synthesizes parametric worm-gear and frame geometry, checks mesh manifold integrity and exports OpenSCAD plus ASCII STL artifacts.
- Computes Spencer solar position, clear-sky beam yield, fixed-tilt comparisons, stepper resolution and worm self-locking margins.
- Displays an interactive 3D assembly, exploded view, stereographic sun-path chart and metrology readouts.
- Documents a KiCad 8 RP2040 and INA219 telemetry node with a grouped LCSC BOM, pinout tables and a placed 2-layer PCB map.
- Produces digest-stamped JSON, CSV and Markdown engineering briefs plus bookmark links that restore lab state.

## How we built it

The repository combines deterministic generators for CAD, PCB and BOM artifacts with zero-dependency browser modules for geometry, hardware data, solar analysis and interface rendering. The viewport uses a hand-written canvas renderer, the lab charts use SVG, and automated tests exercise the math engines, generated artifacts, DOM behavior, static accessibility and hardening regressions.

## Challenges

The project needed mechanically meaningful involute gear geometry rather than decorative teeth, closed meshes rather than visual approximations and a PCB netlist precise enough for automated pin and courtyard checks. It also required careful language around the telemetry board: the INA219 measures current and voltage, but the board is not an MPPT converter. Finally, digest exports needed canonical data and formula-safe CSV handling.

## Accomplishments

- Six mesh bodies are validated as watertight in the browser, with committed STL and OpenSCAD artifacts.
- The 80 x 56 mm board places 48 components with documented nets, no-connects, footprints and a grouped BOM.
- The yield lab compares five tracking regimes over 12 representative days and verifies benchmark latitudes against full-year integration.
- The workbench couples live geometry, ephemeris, fabrication exports, electronics inspection, digest verification and deterministic in-page tests without runtime dependencies.

## What we learned

Cross-domain hardware projects are easiest to trust when every number is traceable to a shared source of truth. Browser tests can enforce much more than visual polish: they can check topology, pin assignment, license presence, print output, CSV safety and whether UI claims are derived from real calculations.

## What's next

Next steps are physical fabrication and measurement, price-complete sourcing, enclosure design, firmware for the RP2040 node and calibration against measured outdoor irradiance. The browser lab can then compare modeled and observed tracker performance.

## Artificial intelligence assistance disclosure

Artificial intelligence tooling assisted with drafting portions of this submission and with cross-checking documentation against the repository tests. A human maintainer reviewed and edited the final text. All implementation claims are grounded in checked-in source files and the verification command below.

## Local verification

```bash
npm test
```

This is the exact test command wired in `package.json`; it uses the Node.js built-in test runner and requires no runtime dependency installation.
