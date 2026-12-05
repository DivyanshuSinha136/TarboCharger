<div align="center">

<img src="docs/assets/banner.svg" alt="TarboCharger" width="100%"/>

# API Reference

**TarboCharger 1.0.0** · every public function, type and constant

[Overview](#overview) · [Lifecycle](#lifecycle) · [Vehicle](#vehicle) · [Input](#input) · [Spec](#vehicle-spec) · [Sim](#sim-and-input-filter) · [Telemetry](#telemetry) · [Autopilot](#autopilot) · [World](#world) · [Subsystems](#subsystems) · [Math](#math-and-vectors)

</div>

---

## Overview

Import everything with one line:

```kc
import "tarbocharger.kc";
```

All public names are prefixed so umbrella imports cannot clash: functions `tc_`, types `Tc`, constants `TC_`. Units are SI; angles are radians. Vehicle frame is right-handed with **+X forward, +Y up, +Z right**. Wheels are indexed `0` FL, `1` FR, `2` RL, `3` RR.

Structs are passed by pointer (`*TcVehicle`), small math values (`TcVec3`, `TcQuat`, `TcMat3`) by value. Functions named `*_default` fill a struct with sensible values; `*_init` prepare runtime state.

<div align="center">
<img src="docs/assets/api-layers.svg" alt="API layers" width="100%"/>
</div>

---

## Lifecycle

<div align="center">
<img src="docs/assets/lifecycle.svg" alt="Lifecycle" width="100%"/>
</div>

```kc
import "tarbocharger.kc";

fn main() -> int {
    var spec: TcVehicleSpec;  tc_preset_sports_rwd(&spec);       // 1 spec
    var env: TcEnv;           tc_env_default(&env);

    var err = tc_spec_validate(&spec);                          // 2 validate
    if (err != TC_OK) { printf("%s\n", tc_error_text(err)); return 1; }

    var v: TcVehicle;
    tc_vehicle_init(&v, &spec, &env, 0.0, 0.0, 0.0);            // 3 init (x, z, yaw)

    var inp: TcInput;  tc_input_zero(&inp);
    inp.throttle = 1.0;
    for (i in 0..300) { tc_vehicle_step(&v, &inp, &env, 0.01); } // 4 step

    var t: TcTelemetry;  tc_telemetry_get(&v, &t);              // 5 read
    tc_telemetry_print(&t);
    return 0;
}
```

---

## Vehicle

`vehicle.kc`. A `TcVehicle` owns the spec copy, rigid body, engine, gearbox, four wheels and all assist state.

| Function | Returns | Description |
|---|---|---|
| `tc_vehicle_init(v, spec, env, x, z, yaw)` | `int` | Validates the spec, builds the vehicle and places it on the ground. Returns `TC_OK` or a `TC_ERR_*` code. |
| `tc_vehicle_reset(v, env, x, z, yaw)` | | Re-places the car at rest, aligned to the ground normal. |
| `tc_vehicle_step(v, inp, env, dt)` | | Advances by `dt`, internally split into substeps of at most `v->max_substep` (default 2 ms). |
| `tc_vehicle_substep(v, inp, env, h)` | | One raw substep. Normally you call `tc_vehicle_step` instead. |
| `tc_vehicle_healthy(v)` | `bool` | `false` if any state became non-finite. |
| `tc_vehicle_start_engine(v)` / `tc_vehicle_stop_engine(v)` | | Starter and ignition. |

### Queries

| Function | Returns | Description |
|---|---|---|
| `tc_vehicle_speed(v)` | `float` | Speed magnitude, m/s. |
| `tc_vehicle_forward_speed(v)` | `float` | Velocity along the car's forward axis, m/s. |
| `tc_vehicle_lateral_speed(v)` | `float` | Velocity along the car's right axis, m/s. |
| `tc_vehicle_yaw(v)` | `float` | Heading, rad (positive = turned left). |
| `tc_vehicle_yaw_rate(v)` | `float` | rad/s. |
| `tc_vehicle_forward(v)` / `tc_vehicle_up(v)` | `TcVec3` | World-space axes. |
| `tc_vehicle_wheels_on_ground(v)` | `int` | 0 to 4. |
| `tc_vehicle_wheel_radius(v, i)` | `float` | Wheel `i` radius, m. |
| `tc_vehicle_engine_power(v)` | `float` | Current engine power, W. |

Useful fields on `TcVehicle`: `body.pos`, `body.rot`, `body.vel`, `time`, `odometer`, `accel` (world acceleration over the last step), `wheels[i]` (tire, suspension, contact), `eng`, `gbox`, `body_contact`.

---

## Input

<div align="center">
<img src="docs/assets/inputs.svg" alt="Input ranges" width="100%"/>
</div>

`TcInput` is what the driver supplies each step. Clear it with `tc_input_zero(&inp)` first.

| Field | Type | Range | Notes |
|---|---|---|---|
| `throttle` | `float` | 0..1 | |
| `brake` | `float` | 0..1 | |
| `steer` | `float` | -1..1 | +1 turns right |
| `handbrake` | `float` | 0..1 | |
| `clutch` | `float` | 0..1 | 0 engaged, 1 pedal down. Ignored when the gearbox has `auto_clutch`. |
| `shift_up`, `shift_down` | `bool` | | One-shot; ignored while a shift is in progress. |
| `gear_select` | `int` | `TC_GEAR_NONE`, -1, 0, 1..n | -1 reverse, 0 neutral. In an automatic, 1..n means "D". |

---

## Vehicle spec

`TcVehicleSpec` describes a car. Start from a preset or `tc_spec_default`.

| Group | Fields |
|---|---|
| Mass and geometry | `name`, `mass`, `cg_to_front`, `cg_to_rear`, `track_front`, `track_rear`, `cg_height`, `length`, `width`, `height`, `ground_clearance`, `inertia_scale` |
| Chassis contact | `body_stiffness`, `body_damping`, `body_friction` |
| Powertrain | `engine` (`TcEngineSpec`), `clutch`, `gearbox`, `driveline` |
| Chassis | `tire_front`, `tire_rear`, `susp_front`, `susp_rear`, `brakes`, `aero`, `steer`, `assist` |

### Presets and helpers

| Function | Description |
|---|---|
| `tc_preset_hatchback(spec)` | FWD turbo hatchback. |
| `tc_preset_sports_rwd(spec)` | N/A RWD coupe. |
| `tc_preset_rally_awd(spec)` | Turbo AWD rally car. |
| `tc_preset_muscle(spec)` | Supercharged V8 RWD. |
| `tc_preset_formula(spec)` | Open-wheel racer with aero. |
| `tc_spec_default(spec)` | Neutral starting point for a custom car. |
| `tc_spec_autofit(spec)` | Derives dependent values (suspension, brakes, clutch) from mass and geometry. |
| `tc_susp_tune(susp, corner_mass, freq_hz, damping_ratio)` | Sets spring and damper from a ride frequency and damping ratio. |
| `tc_brakes_for(spec, peak_g, front_share)` | Sizes brake torques for a target deceleration and bias. |
| `tc_curve6(curve, r0, t0, ... r5, t5)` | Builds a six-point torque curve (rpm, N·m pairs). |
| `tc_spec_validate(spec)` | Returns `TC_OK` or a `TC_ERR_*` code. |
| `tc_error_text(code)` | Human-readable message. |

### Error codes

| Constant | Meaning |
|---|---|
| `TC_OK` (0) | Valid. |
| `TC_ERR_MASS` | Mass outside 50 to 100000 kg. |
| `TC_ERR_GEOMETRY` | Axle distances, tracks, heights or box size inconsistent. |
| `TC_ERR_ENGINE` | Needs 2+ curve points and 0 < stall < idle < redline <= limiter. |
| `TC_ERR_GEARBOX` | 1 to 8 gears; ratios and efficiency positive. |
| `TC_ERR_CLUTCH` | Clutch must cover peak torque; bite below launch and lock. |
| `TC_ERR_TIRE` | Radius, inertia, `fz0`, relaxation lengths, Pacejka coefficients positive. |
| `TC_ERR_SUSPENSION` | Spring and travel positive; ride height clear of bump stop. |
| `TC_ERR_BRAKES` | Torques must be >= 0. |
| `TC_ERR_STEERING` | `max_angle` in (0, 1.2) rad. |

---

## Sim and input filter

For games, `TcSim` runs physics at a fixed rate and lets you render smoothly in between.

<div align="center">
<img src="docs/assets/timestep.svg" alt="Fixed timestep" width="100%"/>
</div>

| Function | Returns | Description |
|---|---|---|
| `tc_sim_init(sim, hz, v)` | | Fixed step of `1/hz` (default struct step is 1/120). |
| `tc_sim_advance(sim, v, inp, env, frame_dt)` | `int` | Runs as many fixed steps as fit; returns the count. `max_steps` caps catch-up. |
| `tc_sim_render_pos(sim, v)` | `TcVec3` | Interpolated position (uses `alpha`). |
| `tc_sim_render_rot(sim, v)` | `TcQuat` | Interpolated orientation. |
| `tc_input_filter_default(f)` | | Smooth keyboard defaults. |
| `tc_input_filter_apply(f, raw, out, speed, dt)` | | Rate-limits pedals, speed-sensitive steering, self-centring. |

```kc
var sim: TcSim;          tc_sim_init(&sim, 120.0, &v);
var f: TcInputFilter;    tc_input_filter_default(&f);
// each frame:
tc_input_filter_apply(&f, &raw, &inp, tc_vehicle_speed(&v), frame_dt);
tc_sim_advance(&sim, &v, &inp, &env, frame_dt);
var p = tc_sim_render_pos(&sim, &v);
var q = tc_sim_render_rot(&sim, &v);
```

---

## Telemetry

`tc_telemetry_get(v, &t)` fills a flat `TcTelemetry` snapshot.

| Function | Description |
|---|---|
| `tc_telemetry_get(v, t)` | Capture a snapshot. |
| `tc_telemetry_print(t)` | One formatted line with `[TC]`, `[ESC]`, `[ABS]` flags. |
| `tc_telemetry_csv_header()` | Prints the CSV header (19 columns). |
| `tc_telemetry_csv_row(t)` | Prints one CSV row. |

| Group | Fields |
|---|---|
| Motion | `time`, `speed`, `speed_kph`, `speed_mph`, `forward_speed`, `lateral_speed`, `yaw`, `pitch`, `roll`, `yaw_rate`, `body_slip` |
| Powertrain | `rpm`, `gear`, `throttle`, `engine_torque`, `power_kw`, `boost`, `spool`, `wastegate`, `bov_open`, `limiter`, `clutch_engage`, `clutch_slip` |
| Forces | `g_long`, `g_lat`, `g_vert`, `downforce`, `drag`, `ffb` |
| Steering | `steer_angle`, `wheel_angle` |
| Per wheel (`[4]`) | `slip_ratio`, `slip_angle`, `load`, `wheel_rpm`, `tire_temp`, `brake_temp`, `tire_wear`, `suspension`, `surface` |
| Flags | `tc_active`, `esc_active`, `abs_active`, `on_ground`, `body_contact` |

---

## Autopilot

A speed PI controller with pure-pursuit steering, useful for AI cars, tests and benchmarks.

| Function | Description |
|---|---|
| `tc_pilot_init(p, target_speed)` | Target in m/s. |
| `tc_pilot_speed(p, v, dt, out)` | Sets throttle and brake to hold speed. |
| `tc_pilot_steer_to(p, v, tx, tz, out)` | Steers toward a world point. |
| `tc_pilot_lookahead(p, v)` | Current lookahead distance, m. |
| `tc_pilot_drive_to(p, v, tx, tz, dt, out)` | Speed plus steering to a point. |
| `tc_pilot_circle(p, v, cx, cz, radius, ccw, dt, out)` | Drives a circle. |

---

## World

`TcEnv` holds gravity, air density, wind, ambient temperature, the `ground` and the surface table. `tc_env_default(&env)` gives flat asphalt.

| Function | Description |
|---|---|
| `tc_env_default(env)` | Flat asphalt at height 0. |
| `tc_ground_flat(g, height, surface)` | Flat ground of one surface. |
| `tc_ground_set_slope(g, rise_x, rise_z)` | Slope as rise per metre. |
| `tc_ground_add_patch(g, x0, z0, x1, z1, surface)` | Rectangular surface patch; `false` if full. |
| `tc_ground_set_heightfield(g, f)` | Callback `fn(float, float) -> float` returning height at (x, z). |
| `tc_ground_height(g, x, z)` | Height query. |
| `tc_ground_query(g, x, z, out)` | Full `TcGroundHit` (height, normal, surface). |
| `tc_surface_set(t, i, name, grip, stiffness, rolling)` | Define or edit a surface. |
| `tc_surfaces_default(t)` | Load the built-in table. |
| `tc_surface_name(t, i)` | Name of surface `i`. |

| Surface constant | Id |
|---|---|
| `TC_SURF_ASPHALT` | 0 |
| `TC_SURF_WET` | 1 |
| `TC_SURF_CONCRETE` | 2 |
| `TC_SURF_GRAVEL` | 3 |
| `TC_SURF_DIRT` | 4 |
| `TC_SURF_GRASS` | 5 |
| `TC_SURF_SNOW` | 6 |
| `TC_SURF_ICE` | 7 |
| `TC_SURF_SAND` | 8 |
| `TC_SURF_MUD` | 9 |

`TC_SURF_MAX` (16) is the table size, so you can add six surfaces of your own.

---

## Subsystems

Each subsystem has a spec struct, optional state struct, and functions. You normally touch these only when building a custom car.

### Engine and turbo (`engine.kc`)

| Function | Description |
|---|---|
| `tc_engine_default(spec)`, `tc_engine_init(e, spec)` | Defaults and runtime state. |
| `tc_engine_torque(spec, e, throttle, dt)` | Net engine torque for this step (includes idle governor, limiter, friction, boost). |
| `tc_engine_friction(spec, rpm)` | Closed-throttle friction torque. |
| `tc_engine_peak_torque(spec)`, `tc_engine_peak_power(spec)` | Peaks from the curve (with boost). |
| `tc_turbo_none(t)` | Naturally aspirated. |
| `tc_turbo_make(t, target_boost, spool_up)` | Turbo with a target boost (bar) and spool rate. |
| `tc_turbo_make_supercharger(t, target_boost, boost_per_krpm)` | Supercharger. |
| `tc_turbo_update(t, e, redline, dt)` | Advances spool, wastegate and BOV. |

`TcTurboSpec` tuning fields: `target_boost`, `max_boost_raw`, `spool_up`, `spool_down`, `flow_threshold`, `flow_full`, `torque_gain`, `bov`.

<div align="center">
<img src="docs/assets/turbo-spool.svg" alt="Turbo spool" width="420"/>
</div>

### Clutch and gearbox

| Function | Description |
|---|---|
| `tc_clutch_default(c)` | Defaults. Fields: `max_torque`, `bite_rpm`, `lock_rpm`, `launch_rpm`, `slip_eps`. |
| `tc_clutch_auto(c, rpm, throttle)` | Engagement 0..1 for an automatic clutch. |
| `tc_gearbox_default(g)`, `tc_gearbox_init(s)` | Defaults and state. |
| `tc_gearbox_update(g, s, rpm_wheel, rpm_limit, throttle, up, down, gear_select, dt)` | Shift logic with anti-hunting guard. |
| `tc_gearbox_request(g, s, gear)` | Request a gear; `false` if refused. |
| `tc_gearbox_ratio(g, s)`, `tc_gearbox_gear_ratio(g, gear)` | Overall and per-gear ratios. |
| `tc_gearbox_shifting(s)`, `tc_gearbox_shift_factor(g, s)` | Shift state and torque cut factor. |

### Differentials and drivetrain

| Function | Description |
|---|---|
| `tc_diff_open(d)` / `tc_diff_locked(d)` | Open and locked. |
| `tc_diff_lsd(d, preload, power_ramp, coast_ramp)` | Clutch-pack LSD. |
| `tc_diff_torsen(d, bias_ratio)` | Torsen with a torque-bias ratio. |
| `tc_diff_viscous(d, visc)` | Viscous coupling. |
| `tc_diff_split(d, t_in, wa, wb, la, lb, ia, ib, dt, out)` | Splits input torque with implicit coupling. |
| `tc_drivetrain_default(d, drive)` | `drive` is `TC_DRIVE_FWD`, `TC_DRIVE_RWD` or `TC_DRIVE_AWD`. |
| `tc_drivetrain_driven(d, wheel)` | Is this wheel driven? |
| `tc_drivetrain_solve(...)` | Implicit clutch plus differential solve (internal to the vehicle step). |

Differential constants: `TC_DIFF_OPEN`, `TC_DIFF_LOCKED`, `TC_DIFF_LSD`, `TC_DIFF_TORSEN`, `TC_DIFF_VISCOUS`.

### Tires and suspension

| Function | Description |
|---|---|
| `tc_tire_spec_default(s)`, `tc_tire_init(st, s, ambient)` | Defaults and state. |
| `tc_mf(b, c, e, x)` | Magic Formula curve. |
| `tc_tire_step(...)` | Combined-slip force step (used by the vehicle). |
| `tc_tire_grip(s, st, fz)` | Current grip scale from temperature, wear and load. |
| `tc_tire_fx_pure(s, fz, grip, stiff, kappa)` | Pure longitudinal force. |
| `tc_tire_peak_lat_mu(s, fz, surf_grip)` | Peak lateral friction coefficient. |
| `tc_susp_default(s)` | Defaults. |
| `tc_susp_setup(s, st, cg_height, wheel_radius, static_load)` | Computes static geometry. |
| `tc_susp_force(s, st, len, dt)` | Spring, damper and bump-stop force. |
| `tc_susp_raycast(g, b, mount_local, s_max, radius, out)` | Wheel ground contact (`TcWheelContact`). |

### Brakes, aero, steering, assists

| Function | Description |
|---|---|
| `tc_brake_default(b)`, `tc_brake_init(s, ambient)` | Defaults and state. |
| `tc_brake_torque(...)` | Per-wheel torque with ABS and thermal fade. |
| `tc_aero_default(a)` | Defaults. |
| `tc_aero_apply(a, body, air_density, wind, out)` | Applies drag, side force and downforce to the body. |
| `tc_steer_default(s)` | Defaults. |
| `tc_steer_update(s, st, input, speed, dt)` | Speed-sensitive, rate-limited steering. |
| `tc_steer_wheel_angle(s, st, w, wheelbase, track_front, track_rear)` | Per-wheel angle with Ackermann. |
| `tc_assist_default(a)` / `tc_assist_off(a)` | Assists on (TC slip 0.15) or all off. |
| `tc_assist_init(s)` | State. |
| `tc_assist_traction(a, s, max_slip, dt)` | Traction control step. |
| `tc_assist_esc(a, s, steer_angle, vx, yaw_rate, wheelbase, mu_g, dt)` | Stability control step. |

### Rigid body (`body.kc`)

| Function | Description |
|---|---|
| `tc_body_init(b, mass, inertia)`, `tc_box_inertia(mass, length, height, width)` | Setup. |
| `tc_body_clear(b)` | Zero accumulated forces. |
| `tc_body_add_force(b, f)`, `tc_body_add_torque(b, t)`, `tc_body_add_force_at(b, f, world_p)` | Apply loads. |
| `tc_body_integrate(b, dt)` | Euler's equations with gyroscopic term. |
| `tc_body_to_world/to_local`, `tc_body_dir_to_world/dir_to_local` | Frame transforms. |
| `tc_body_point_vel(b, world_p)` | Velocity of a point on the body. |
| `tc_body_kinetic_energy(b)` | Energy. |

### Curves (`curve.kc`)

`TcCurve` holds up to 24 points (`TC_CURVE_MAX`).

| Function | Description |
|---|---|
| `tc_curve_clear(c)`, `tc_curve_add(c, x, y)` | Build; `add` returns `false` if full. |
| `tc_curve_eval(c, x)` | Linear interpolation. |
| `tc_curve_max_y(c)`, `tc_curve_argmax(c)` | Peak value and its x. |

---

## Math and vectors

### Scalars (`math.kc`)

| Group | Functions |
|---|---|
| Basic | `tc_absf`, `tc_minf`, `tc_maxf`, `tc_clampf`, `tc_sat` (clamp 0..1), `tc_signf`, `tc_sqrf`, `tc_sqrt` |
| Interpolation | `tc_lerp`, `tc_smoothstep`, `tc_approach`, `tc_filter_k` |
| Angles | `tc_wrap_pi`, `tc_deg_to_rad`, `tc_rad_to_deg` |
| Misc | `tc_ssign`, `tc_isfinite` |
| Units | `tc_rpm_to_rads`, `tc_rads_to_rpm`, `tc_ms_to_kph`, `tc_kph_to_ms`, `tc_ms_to_mph`, `tc_mph_to_ms`, `tc_hp_to_w`, `tc_w_to_hp` |

Constants (float variables): `TC_PI`, `TC_TWO_PI`, `TC_HALF_PI`, `TC_G`, `TC_AIR_DENSITY`, `TC_BIG`.

### Vectors, matrices, quaternions (`vec.kc`)

| Type | Functions |
|---|---|
| `TcVec3` | `tc_v3`, `tc_v3_zero`, `_add`, `_sub`, `_scale`, `_neg`, `_madd`, `_mul`, `_dot`, `_cross`, `_len`, `_len2`, `_dist`, `_norm`, `_lerp`, `_reject`, `_finite` |
| `TcMat3` (rows) | `tc_m3_rows`, `_identity`, `_diag`, `_mul_v`, `_col`, `_transpose`, `_mul` |
| `TcQuat` | `tc_q_identity`, `_mul`, `_conj`, `_norm`, `_from_axis_angle`, `_from_euler(yaw, pitch, roll)`, `_from_basis(fwd, up, right)`, `_to_m3`, `_rotate`, `_inv_rotate`, `_integrate`, `_yaw`, `_pitch`, `_roll`, `_nlerp` |

---

## Version

```kc
printf("%s\n", tc_version());       // "1.0.0"
// TC_VERSION_MAJOR, TC_VERSION_MINOR, TC_VERSION_PATCH
```

<div align="center"><sub>Back to the <a href="README.md">README</a> · MIT · Divyanshu Sinha</sub></div>
