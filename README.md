# Virtual Drone Lab 3D

A browser-based 3D quadcopter flight simulator in a single HTML file. No build step, no install, no backend. Open the file and fly.

> **⚠️ AI-generated / vibe-coded project**
> This project was written entirely by an AI assistant (Claude, by Anthropic) from natural-language prompts. A human directed the idea and requirements, but did not hand-write or line-by-line review the code. Treat it as a learning prototype and a starting point, not as production or flight-safety software. It has not been formally tested, and the physics are a simplified model, not a validated simulation of any real aircraft.

**It is a simulator only. It does not connect to or control a real drone.**

---

## Features

**Flight dynamics**
- 6-DOF rigid-body model (1.2 kg quadcopter) with thrust, gravity, quadratic drag, ground effect and motor torque
- Fixed-timestep physics (120 Hz sub-stepping, frame time clamped to 50 ms) so lag spikes do not break the simulation
- Three flight modes:
  - **Angle:** self-levelling pitch and roll (beginner friendly)
  - **Acro:** direct angular-rate control for flips and dives
  - **GPS loiter:** cascaded velocity/position PID that holds position and altitude against wind drift

**Environment**
- Procedural terrain with a flat urban zone, coastal cliffs with sea, a winding canyon and a forest
- Procedural sky shader with three times of day: golden hour, midday and night (with a drone spotlight)
- Exponential fog, dynamic shadows, buildings with lit windows at night, instanced trees
- Configurable wind speed and direction with gusts and turbulence; wind particles show the airflow
- Landing pad with pulsing beacon, 7 hoop gates, and a moving target

**Cameras**
- **Chase:** spring-damped third-person camera
- **FPV:** nose-mounted camera, optional 2-axis gimbal stabilisation (`G`), scanline and vignette overlay
- **Line of sight:** fixed pilot position at the pad, tracking the drone with distance-based zoom
- **Down camera:** picture-in-picture, ground-facing view for precision landing

**HUD**
- Primary flight display: artificial horizon, pitch ladder, roll pointer, heading tape, ground speed and vertical speed
- Telemetry: altitude (AGL and MSL), GPS coordinates, distance from home, attitude, motor output bars
- Battery model: voltage sag under load, current draw, mAh used, time-remaining estimate
- Automatic **return-to-home** when the battery falls below 15%
- Minimap with drone heading, home, waypoints, gates, buildings and a wind arrow

**Autopilot and failures**
- Click the 3D terrain or the minimap to drop up to 12 waypoints, with adjustable altitude and speed
- Missions follow a smooth Catmull-Rom spline through the waypoints
- Automatic take-off, landing and return-to-home
- Fault injection: **motor failure**, **GPS loss** and **compass interference**

**Input and audio**
- Keyboard and Gamepad API support
- Rotor sound synthesised with the Web Audio API, driven by the four motor speeds and the distance to the camera

---

## Quick start

1. Download or clone this repository.
2. Open `index.html` (or `drone-sim-3d.html`) in a modern browser with WebGL (Chrome, Edge, Firefox, Safari).
3. Press **T** to take off, then fly.

The first load needs an internet connection because [Three.js r128](https://cdnjs.com/libraries/three.js/r128) is loaded from cdnjs. For offline use, download `three.min.js` and change the `<script src="...">` tag to point at your local copy.

You can also host it as-is on GitHub Pages, Netlify or any static host.

---

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Pitch forward / back |
| `A` / `D` | Roll left / right |
| `Q` / `E` or `←` / `→` | Yaw left / right |
| `↑` / `↓` | Climb / descend |
| `T` | Take off |
| `L` | Land |
| `H` | Return home |
| `M` | Run waypoint mission |
| `1` / `2` / `3` | Angle / Acro / GPS loiter |
| `C` | Cycle camera |
| `P` | Toggle down camera |
| `G` | Toggle FPV gimbal lock |
| `N` | Mute / unmute |
| `R` | Reset |
| `I` | Show or hide the help panel |

**Mouse:** click the terrain or the minimap to add a waypoint.

**Gamepad:** left stick = yaw and climb, right stick = roll and pitch, `A` take off, `B` land, `X` return home, `Y` cycle camera.

**Tips**
- In GPS loiter, altitude and position hold when you release the sticks.
- In Angle and Acro there is no automatic take-off: switch mode, then hold `↑`.
- If keys do nothing, click on the 3D view once so the page has keyboard focus.

---

## How the physics work (short version)

1. **Controller:** the selected mode produces a desired thrust direction and magnitude (Angle and loiter) or desired body rates (Acro).
2. **Attitude loop:** the error between the current up-vector and the desired thrust direction becomes a body-rate command, tracked by a first-order rate loop that stands in for motor lag.
3. **Integration:** angular velocity updates the orientation quaternion. Linear acceleration is thrust along the body up-axis, plus gravity, plus drag relative to the moving air (wind and gusts).
4. **GPS loiter:** position error gives a velocity target, velocity error gives acceleration, and a small integral term cancels steady wind. The acceleration plus gravity forms the thrust vector.
5. **Faults:** a failed motor removes 25% thrust and adds roll, pitch and yaw disturbance torques. Compass interference rotates the loiter acceleration command, producing the classic "toilet-bowl" drift. GPS loss drops loiter back to Angle mode and disables the autopilot.

Motor output bars and rotor audio are derived from the thrust and the control mix. They are visual and audio indicators, not an independent per-motor physics model.

---

## Project structure

```
.
├── index.html   # the whole simulator (HTML + CSS + JS)
└── README.md
```

Everything is in one file so it can run with no tooling. Inside the `<script>` the code is organised in labelled sections:

| Section | Purpose |
|---|---|
| Helpers and constants | Vector helpers, physical constants |
| Terrain | Height function and colour function |
| Renderer, scene, sky | Three.js setup, sky shader, lighting, time-of-day presets |
| World | Terrain mesh, water, buildings, trees, pad, gates, particles |
| Drone model | Procedural quadcopter mesh and propellers |
| State | Simulation state, reset, crash handling, wind model |
| Waypoints and mission | Waypoint editor, take-off, land, RTH, mission start |
| Autopilot | Phase logic for take-off, landing, RTH and missions |
| Physics | Fixed-step 6-DOF update, collisions and battery |
| Input | Keyboard and gamepad handling |
| HUD | Telemetry, primary flight display, minimap |
| Audio | Web Audio rotor synthesis |
| Cameras and main loop | Camera rigs, picture-in-picture, render loop |

---

## Tweaking and learning

Good places to experiment:

- **Handling feel:** attitude gain (`ax ... multiplyScalar(8)`), rate-loop speed (`1-Math.exp(-12*dt)`) and maximum tilt in `step()`
- **Wind resistance:** drag coefficient `.017` in `step()`
- **Battery life:** `CAP` (default 1800 mAh)
- **World:** the `H(x,z)` terrain function and the building, tree and gate placement
- **Time of day:** the `TOD` presets

---

## Known limitations

- Built and syntax-checked by an AI; it has **not been extensively play-tested**. Expect rough edges and tuning issues.
- No PBR texture maps (terrain uses vertex colours) and no FPV lens distortion, video static or true motion blur
- Collision is simplified: terrain height, axis-aligned building boxes and cylindrical trees. Any contact with a building or tree counts as a crash.
- Physics are simplified and are not calibrated against a real drone
- Keyboard and gamepad only; no touch controls
- Single file rather than separate modules (`physics.js`, `hud.js`, and so on)

## Ideas for next steps

- Split the code into ES modules
- Touch controls for mobile
- Gate-race timer and leaderboard
- Replay and flight-log export
- Proper per-motor thrust model
- Normal and roughness maps for the terrain

---

## Credits

- Written by an AI assistant (Claude, Anthropic), directed by a human through prompts
- [Three.js](https://threejs.org/) (MIT licence) for 3D rendering

## Licence

Choose a licence for your repository (MIT is a common choice for projects like this) and add a `LICENSE` file.
