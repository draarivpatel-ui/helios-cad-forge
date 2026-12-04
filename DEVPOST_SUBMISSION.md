# Helios-6 Parametric Solar Tracker - Devpost Submission

## Elevator pitch

Helios-6 is a browser-native parametric CAD, solar kinematics and KiCad inspection studio for a dual-axis solar tracker reference design. It links watertight gear geometry, clear-sky yield analysis, fabrication exports and a verified RP2040 telemetry node in one offline page.

## Links

- Live Demo: [https://aariv.xyz/helios-cad-forge/](https://aariv.xyz/helios-cad-forge/)
- Repository: [https://github.com/draarivpatel-ui/helios-cad-forge](https://github.com/draarivpatel-ui/helios-cad-forge)

## 30-second judge demo script

1. **0:00-0:05** Open the live workbench and read the one-sentence problem statement above the fold. It frames who is hurt by fragmented hardware claims and what the page computes.
2. **0:05-0:10** Click **Run 30s Judge Demo**. The button applies the Tromso high-latitude scenario, rebuilds the real parametric meshes through the normal `updateAll()` path, recomputes worm self-locking, solar pose, clear-sky yield and hardware inventory, then refreshes the viewport and metrology strip.
3. **0:10-0:18** Read the live proof card. It reports computed manifold counts, watertight verdict, gear ratio, lead-versus-friction margin, tracker and fixed-tilt energy, gain percentage, part count and BOM line count rather than a canned answer.
4. **0:18-0:25** Point to the updated 3D viewport, sky dome, energy bars and live OpenSCAD source. They are downstream effects of the same state change, not separate mockups.
5. **0:25-0:30** Open the **Solar Yield & Kinematics Lab** and click **Verify Digest** or **Run Self-Tests** if time permits. The digest-stamped exports and deterministic checks corroborate the same engines.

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
