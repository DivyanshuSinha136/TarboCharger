<div align="center">

<img src="docs/assets/banner.svg" alt="TarboCharger" width="100%"/>

<br/>

[![Version](https://img.shields.io/badge/version-1.0.0-ff7a18)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-ffd23f)](LICENSE)
[![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-47c1ff)](#platform-support)
[![Tests](https://img.shields.io/badge/tests-12%20files%20passing-4ade80)](#testing)
[![Deterministic](https://img.shields.io/badge/simulation-deterministic-a78bfa)](#determinism)
[![Language](https://img.shields.io/badge/built%20with-KingCobra-ff4d4d)](https://github.com/DivyanshuSinha136)

**A modular, advanced and mature car physics engine, written in pure KingCobra.**

[Installation](#installation) · [Quickstart](#quickstart) · [Features](#features) · [Architecture](#architecture) · [API](#api-tour) · [Presets](#presets) · [Tuning](#tuning-guide) · [Testing](#testing)

</div>

---

## Overview

TarboCharger simulates a road or race car as a full **6-DOF rigid body** riding on **raycast suspension** and **Pacejka Magic Formula tires**, driven by an engine with optional **turbo or supercharger**, a clutch, an automatic or manual gearbox and configurable differentials. It adds braking with ABS and fade, aerodynamics, speed-sensitive steering with Ackermann geometry, and traction and stability control.

It is a library first: import one file, build a spec (or pick a preset), step the simulation, read telemetry. There is no rendering, no clock, and no randomness inside, so it drops into a game, a simulator, a test rig or a headless optimiser, and the same inputs always give the same outputs.

| | |
|---|---|
| **Package** | `tarbocharger` (display name TarboCharger) |
| **Version** | 1.0.0 |
| **License** | MIT |
| **Author** | Divyanshu Sinha ([@DivyanshuSinha136](https://github.com/DivyanshuSinha136)) |
| **Platforms** | Linux and Windows, both tested |
| **Design** | Modular, one file per subsystem, one umbrella import |
| **Cost** | about 30 microseconds per 2 ms substep on the development machine |

---

## Features

| Area | What you get |
|---|---|
| **Rigid body** | Quaternion orientation, full inertia tensor, gyroscopic term, semi-implicit integration |
| **Suspension** | Raycast massless wheels, progressive spring, bump and rebound damping with a knee, bump-stop with its own damper, anti-roll bars, static toe |
| **Tires** | Pacejka Magic Formula, load sensitivity, combined slip with friction-circle clamp, relaxation-length transient slip, exact standstill stiction, self-aligning torque, rolling resistance, thermal grip window, wear |
| **Engine** | Torque curve, idle governor, fuel-cut limiter, closed-throttle engine braking, starter and stall |
| **Forced induction** | Turbo with spool lag, wastegate and blow-off valve, or a supercharger |
| **Clutch and gearbox** | Implicit two-body clutch solve (stable locked or slipping), automatic with anti-hunting or manual with shift sequence, up to 8 gears |
| **Differentials** | Open, locked, clutch LSD, Torsen, viscous, plus a centre differential for AWD |
| **Drive layouts** | FWD, RWD, AWD |
| **Brakes** | Per-wheel ABS, thermal fade, handbrake |
| **Aerodynamics** | Drag, side force, independent front and rear downforce |
| **Steering** | Speed-sensitive ratio, rate limiting, Ackermann, optional rear steer |
| **Assists** | Traction control and stability control (ESC) which brakes the wheel that corrects yaw |
| **World** | Slopes, surface patches, heightfield callback, 10 surface types, wind, chassis-box ground contact |
| **Runtime** | Fixed-timestep `TcSim` with render interpolation, keyboard input filter, pure-pursuit autopilot, telemetry and CSV export |
| **Content** | Five tuned presets and spec validation with readable errors |

---

## Installation

Install the package with the KingCobra package manager:

```bash
kcs install https://github.com/DivyanshuSinha136/TarboCharger@1.0.0
```

Then import it from any program:

```kc
import "tarbocharger.kc";
```

Works the same on Linux and Windows.

**Downloads.** `kcs` fetches packages with its built-in HTTPS client (KTLS, TLS 1.3) and trusts the system root certificates. Behind a proxy, set `KCS_USE_CURL=1` to use curl. For a private certificate authority, set `KCS_CA_FILE=/path/to/ca.pem`.

**Installed copy.** `kcs install` does not include `tests/`. To run the test suite, clone the repository and run `kcs test` there.

---

## Quickstart

```bash
kcs run        # build and run the entry example (examples/accel.kc)
kcs test       # run the whole test suite
```

```kc
import "tarbocharger.kc";

fn main() -> int {
    var spec: TcVehicleSpec;
    tc_preset_sports_rwd(&spec);
    var env: TcEnv; tc_env_default(&env);

    var v: TcVehicle;
    if (tc_vehicle_init(&v, &spec, &env, 0.0, 0.0, 0.0) != TC_OK) {
        printf("%s\n", tc_error_text(tc_spec_validate(&spec)));
        return 1;
    }

    var inp: TcInput; tc_input_zero(&inp);
    inp.throttle = 1.0;

    for (i in 0..500) { tc_vehicle_step(&v, &inp, &env, 0.01); }

    printf("%.1f km/h\n", tc_vehicle_forward_speed(&v) * 3.6);
    return 0;
}
```

> Building a single file by hand? Add the package root to the include path: `kcs -I . examples/braking.kc -o braking`.

---

## Architecture

Every `tc_vehicle_step` is split into substeps of at most 2 ms. In each one, torque flows from the pedals down to the wheels, and tire, suspension, brake and aerodynamic forces flow back up into the rigid body.

<div align="center">
<img src="docs/assets/pipeline.svg" alt="Simulation pipeline" width="100%"/>
</div>

### Module map

```
tarbocharger.kc           umbrella import, version
src/
  math.kc  vec.kc  curve.kc          scalars, vectors/matrices/quaternions, lookup curves
  surface.kc                          ground, surface table, environment
  body.kc                             rigid body integration
  tire.kc  suspension.kc              contact patch and spring/damper model
  engine.kc  clutch.kc  gearbox.kc    power generation and shifting
  diff.kc  drivetrain.kc              torque splitting, implicit solve
  brake.kc  aero.kc  steering.kc      chassis systems
  assist.kc                           TC and ESC
  vehicle.kc                          assembles everything
  presets.kc                          tuned cars and spec helpers
  telemetry.kc  sim.kc  autopilot.kc  tooling and runtime
tests/       12 test files and a tiny assertion helper
examples/    8 runnable programs
```

Import everything with `import "tarbocharger.kc";`, or a single module with `import "tarbocharger/src/tire.kc" as tire;`.

> **Naming.** KingCobra namespaces do not pass through umbrella imports, so every public symbol is prefixed: functions `tc_`, types `Tc`, constants `TC_`.

---

## Conventions

<div align="center">
<img src="docs/assets/coordinates.svg" alt="Coordinate system" width="420"/>
</div>

- SI units everywhere: metres, kilograms, seconds, newtons, radians (RPM only where named).
- Wheel order: `0` front-left, `1` front-right, `2` rear-left, `3` rear-right.
- Steering input `+1` is a right turn, which the simulation converts to a negative yaw angle internally.

---

## Physics in detail

### Tires and the friction budget

Longitudinal and lateral force come from the Magic Formula, then share one grip budget through combined-slip weighting and a friction-circle clamp. Slip builds up through a relaxation length rather than appearing instantly, which keeps low-speed and standstill behaviour calm, and an exact stiction branch holds the car still on a slope.

<div align="center">
<img src="docs/assets/friction-circle.svg" alt="Friction circle" width="420"/>
<img src="docs/assets/turbo-spool.svg" alt="Turbo spool" width="420"/>
</div>

### Forced induction

The turbo spools toward a target boost with separate spool-up and spool-down rates, builds torque once exhaust flow passes a threshold, holds boost at the wastegate limit, and vents through the blow-off valve when you lift. A supercharger is the same model with boost tied directly to engine speed.

### Drivetrain

The clutch and the engine and gearbox side are solved together implicitly, so the clutch can be locked or slipping without chatter. Each differential type returns a torque split with implicit coupling, and AWD cars add a centre differential in front of the axle differentials.

### Assists

- **ABS** modulates brake torque per wheel to hold slip near the peak.
- **Traction control** cuts throttle when driven wheels slip beyond `tc_slip` (default 0.15).
- **ESC** compares yaw rate with the steering request and brakes the wheel on the side that corrects the error.

---

## Measured behaviour

All numbers below come from the shipped examples running on flat asphalt.

<div align="center">
<img src="docs/assets/performance.svg" alt="0 to 100 km/h" width="100%"/>
</div>

| Test | Result |
|---|---|
| Sports coupe 100 to 0 km/h, ABS on / off | 40.6 m / 52.9 m |
| Same, wet asphalt, ABS on | 55.7 m |
| Same, gravel / snow, ABS on | 69.2 m / 141.2 m |
| Skidpad, road cars | 0.86 to 0.97 g |
| Skidpad, formula car | about 1.8 g |
| Wet swerve, peak body slip, ESC off / on | 89.6 deg / 4.9 deg |
| Static load check | wheel loads sum to vehicle weight (13,730 N vs 13,734 N) |
| Handbrake | holds a 15 percent grade |

---

## Presets

| Preset | Layout | Engine | Character |
|---|---|---|---|
| `tc_preset_hatchback` | FWD | 1.4 L turbo, 117 kW | Friendly, understeer-biased |
| `tc_preset_sports_rwd` | RWD | N/A, 253 kW | Balanced, high revving |
| `tc_preset_rally_awd` | AWD | 2.0 L turbo, 213 kW | Strong launch, soft suspension |
| `tc_preset_muscle` | RWD | V8 supercharged, 500 kW | Power-heavy, 298 km/h top speed |
| `tc_preset_formula` | RWD | High-revving, light | Aero grip, 1.8 g cornering |

Build your own from `tc_spec_default`, tune with the helpers `tc_spec_autofit`, `tc_susp_tune` and `tc_brakes_for`, then call `tc_spec_validate`. It returns a `TC_ERR_*` code and `tc_error_text` turns it into a sentence. See `examples/custom_car.kc` for a complete 258 hp roadster.

---

## API tour

| Task | Call |
|---|---|
| Create a world | `tc_env_default(&env)` |
| Validate a spec | `tc_spec_validate(&spec)`, `tc_error_text(code)` |
| Spawn a car | `tc_vehicle_init(&v, &spec, &env, x, y, z)`, `tc_vehicle_reset` |
| Advance physics | `tc_vehicle_step(&v, &inp, &env, dt)` |
| Fixed timestep loop | `tc_sim_init`, `tc_sim_advance`, render position and rotation from `TcSim` |
| Read state | `tc_vehicle_forward_speed`, `tc_vehicle_healthy`, `tc_telemetry_get` |
| Print or log | `tc_telemetry_print`, `tc_telemetry_csv_header`, `tc_telemetry_csv_row` |
| Drive automatically | `tc_pilot_init`, `tc_pilot_speed`, `tc_pilot_steer_to`, `tc_pilot_drive_to`, `tc_pilot_circle` |
| Smooth keyboard input | `TcInputFilter` |
| Terrain | `TcGround` slopes, patches and a heightfield callback, `tc_ground_query` |

### Examples

| File | What it shows |
|---|---|
| `accel.kc` | Acceleration table for every preset (package entry) |
| `braking.kc` | Stopping distance by surface, ABS on and off |
| `skidpad.kc` | Lateral grip of each preset |
| `stability.kc` | Wet swerve with and without ESC |
| `custom_car.kc` | Building a car from scratch |
| `terrain.kc` | Surfaces, slopes, a jump |
| `telemetry_csv.kc` | CSV logging for plotting |
| `turbo.kc` | Spool times and blow-off behaviour |

---

## Tuning guide

| You want | Change |
|---|---|
| More grip | `TcTireSpec` peak friction, or raise downforce in the aero spec |
| Less understeer | Stiffer front anti-roll bar relative to rear, or rearward brake and torque bias |
| Harder launch | Raise `TcClutchSpec.launch_rpm` |
| Quicker boost | Raise `spool_up`, lower `flow_threshold` and `flow_full` in `TcTurboSpec` |
| Earlier or later shifts | Gearbox auto map (`down_rpm_full`, `down_rpm_light`) |
| Softer ride | Lower spring rate, raise bump damping knee |
| Less assist intrusion | Raise `tc_slip` or disable TC and ESC in `TcAssistSpec` |

---

## Platform support

TarboCharger has no OS dependencies beyond `printf` in the optional telemetry helpers, so the library is identical everywhere.

| Platform | Build | Run | Status |
|---|---|---|---|
| **Linux** (x86_64) | `kcs run`, `kcs test` | native | Tested |
| **Windows** (x86_64) | `kcs --target=windows -I . examples/accel.kc -o accel.exe` | native | Tested |

The author has built, run and tested the package on both Linux and Windows with no issues.

---

## Testing

```bash
kcs test
```

Twelve test files (math, body, ground, tire, engine, drivetrain, brake and assists, vehicle, presets, sim, autopilot, determinism) all pass in about 10 seconds.

### Determinism

The simulation reads no clocks and uses no randomness. A dedicated test runs the same scenario twice and requires bit-identical state, which makes replays, networking lockstep and regression testing reliable.

---

## Contributing

Issues and pull requests are welcome. Please run `kcs test` before submitting and add a test for any physics change.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Divyanshu Sinha.

<div align="center"><sub>Built with KingCobra · by <a href="https://github.com/DivyanshuSinha136">Divyanshu Sinha</a></sub></div>
