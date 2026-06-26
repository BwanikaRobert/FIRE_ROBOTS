# FIRE_ROBOTS — Full Diff Report
**Root folder vs. `repo/webots-projects/projects/forest_firefighters/` (original git source)**

---

## Overview

The root folder is a **significantly modified fork** of the original git project. The central theme of all changes is adding **GPS-based autonomous fire navigation**: the fire supervisor now publishes live fire coordinates to a shared JSON file, and the drone controllers consume that file to fly directly to the fire instead of relying solely on camera detection. The Spot robot was also replaced with an autonomous walking patrol version. The wind GUI was removed.

---

## 1. `controllers/autonomous_mavic/autonomous_mavic.py`

**Status: HEAVILY MODIFIED**

### 1.1 New imports

| Root (modified) | Repo (original) |
|---|---|
| `import os` ✅ | — |
| `import json` ✅ | — |

### 1.2 New module-level constants

Root adds two constants at the top of the file:

```python
COMMON_DIR = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
ACTIVE_BLAZES_PATH = os.path.join(COMMON_DIR, 'active_blazes.json')
```

**Effect:** Resolves the absolute path to `active_blazes.json` at project root, regardless of where the controller is launched from. This is the shared communication channel with the fire supervisor.

---

### 1.3 Camera sampling rate changed

| Root | Repo |
|---|---|
| `self.camera.enable(32 * self.time_step)` | `self.camera.enable(self.time_step)` |

**Effect:** Root samples the camera every **32 timesteps** instead of every timestep. This reduces CPU load for image processing. The drone now has a much longer reaction window for camera-based fire detection, but compensates by using GPS coordinates from the JSON file for primary navigation.

---

### 1.4 Bug fix in `fire_detection()`

| Root | Repo |
|---|---|
| `coord_fire = None` initialised before `if fire_ratio > 0.15:` block | `coord_fire` **not initialised** — undefined if `fire_ratio <= 0.15` |

**Effect:** Fixes a latent bug. In the original, if `fire_ratio` is too low and the `if` block is never entered, `coord_fire` is never assigned, meaning the implicit `return None` at the end of the function is the only safe exit. The root version makes this explicit and safe.

---

### 1.5 New method: `fetch_active_blazes()`

**Root only — not present in repo.**

```python
def fetch_active_blazes(self):
    try:
        with open(ACTIVE_BLAZES_PATH, 'r') as f:
            blazes_data = json.load(f)
    except (OSError, ValueError):
        return []
    if not isinstance(blazes_data, list):
        return []
    return blazes_data
```

**Effect:** Reads the `active_blazes.json` file written by the fire supervisor each simulation step. Returns a list of `[x, y]` world coordinates for all currently burning trees. Returns empty list gracefully on any error (file missing, malformed JSON).

---

### 1.6 New method: `navigate_towards_blaze()`

**Root only — not present in repo.**

```python
def navigate_towards_blaze(self, active_blazes, print_destination=True):
    closest_blaze = min(active_blazes, key=lambda p: (p[0] - self.current_pose[0]) ** 2
                  + (p[1] - self.current_pose[1]) ** 2)
    # ... computes yaw_disturbance and pitch_disturbance toward GPS fire coords
```

**Effect:** Unlike `move_to_target()` which loops through fixed patrol waypoints and only updates when a waypoint is reached, this method **always steers toward the nearest currently-burning tree** using real GPS coordinates. This means the drone responds instantly to new or moved fires without waiting for a waypoint cycle. The bearing and pitch math is identical to `move_to_target()`.

---

### 1.7 Main `run()` loop — motion logic overhauled

| Root | Repo |
|---|---|
| If fire visible in image → `naive_approach()` | If fire visible in image → `naive_approach()` |
| If no fire in image AND GPS fire data exists → `navigate_towards_blaze()` ✅ | — |
| If no fire in image AND no GPS data → `move_to_target(waypoints)` | If no fire in image → `move_to_target(waypoints)` |

**Effect:** Root adds a **three-tier priority system**:
1. Fine-align via camera if fire is already in view.
2. Navigate via GPS coordinates if the supervisor has published fire locations.
3. Fall back to patrol if no fire information is available at all.

In the original, the drone can only find fire by accidentally flying over it during patrol. In the root version, as soon as any tree ignites, all drones immediately orient toward it.

---

## 2. `controllers/fire/fire.py`

**Status: MODERATELY MODIFIED**

### 2.1 New imports

| Root | Repo |
|---|---|
| `import os` ✅ | — |
| `import json` ✅ | — |

### 2.2 New module-level constants

Same pattern as `autonomous_mavic.py`:

```python
COMMON_DIR = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
ACTIVE_BLAZES_PATH = os.path.join(COMMON_DIR, 'active_blazes.json')
```

**Effect:** Both the fire supervisor and the drone controllers resolve `active_blazes.json` using the same algorithm, guaranteeing they point to the same file at the project root.

---

### 2.3 New method: `broadcast_blaze_coordinates()`

**Root only — not present in repo.**

```python
def broadcast_blaze_coordinates(self):
    blaze_locations = []
    for tree in self.trees:
        if tree.fire:
            blaze_locations.append([tree.translation[0], tree.translation[1]])
    try:
        with open(ACTIVE_BLAZES_PATH, 'w') as f:
            json.dump(blaze_locations, f)
    except OSError:
        pass
```

**Effect:** Writes the world `(x, y)` coordinates of every currently burning tree to `active_blazes.json` on disk. This is the publishing side of the drone–supervisor communication channel. Errors are silently ignored so a disk issue never crashes the simulation.

---

### 2.4 Wind GUI communication removed

| Root `run()` | Repo `run()` |
|---|---|
| No `wwiReceiveText()` call | `message = self.wwiReceiveText()` |
| No `self.wind.update(message)` | `if message: self.wind.update(message)` |
| No `self.wind.evolve()` | `self.wind.evolve()` |
| No `self.wwiSendText(...)` | `self.wwiSendText('{"angle":%f, "intensity":%f}' % ...)` |

**Effect:** The interactive wind control panel (the GUI dial in Webots) is **completely decoupled**. Wind no longer evolves randomly during simulation in root — it is initialized once in `Wind.__init__()` and stays static. This is consistent with the world file change that removes `window "fire"` from the Robot node.

---

### 2.5 Fire coordinate publishing in `run()`

Root calls `self.broadcast_blaze_coordinates()` in two places:
1. **Before the main loop starts** — so drones have initial data immediately.
2. **At the end of every fire-update iteration** — so drones always have fresh coordinates.

**Effect:** Drones are never left waiting for the first update — fire coordinates are available from simulation step 1.

---

### 2.6 Simulation start trigger fixed

| Root | Repo |
|---|---|
| `robot.name.startswith("Mavic 2 PRO")` | `robot.name == "Mavic 2 PRO"` |

**Effect:** In the original, only the robot named *exactly* `"Mavic 2 PRO"` can trigger the start of the fire simulation (when it reaches altitude > 40m). The second drone named `"Mavic 2 PRO(2)"` **never triggers start** in the repo version. Root fixes this — either drone reaching altitude triggers the simulation to begin. This is a functional bug fix.

---

## 3. `controllers/mavic/mavic.py`

**Status: UNCHANGED.** Both files are byte-for-byte identical.

---

## 4. `controllers/spot/spot.py`

**Status: HEAVILY MODIFIED — different behavior entirely**

### 4.1 Base class changed

| Root | Repo |
|---|---|
| `from controller import Supervisor` | `from controller import Robot` |
| `class Spot(Supervisor)` | `class Spot(Robot)` |

**Effect:** Root Spot has full Supervisor access to the Webots scene tree, allowing it to directly read and write its own `translation` field. This is used for position-based teleport walking (see §4.3).

---

### 4.2 New instance fields in `__init__`

Root adds:
```python
self.supervisor_node = self.getSelf()
self.position_attribute = self.supervisor_node.getField("translation")
self.initial_coords = self.position_attribute.getSFVec3f()
self.movement_sign = 1.0
self.previous_log_time = -1.0
```

**Effect:** Enables direct position manipulation and patrol direction tracking. Repo's Spot has no supervisor-level fields.

---

### 4.3 New method: `execute_stride()`

**Root only — not present in repo.**

```python
def execute_stride(self):
    cycle_progress = 2.0 * math.pi * 1.2 * self.getTime()
    # ... sinusoidal gait for 4 legs
    # ... directly sets self.position_attribute (teleport walking)
    # ... reverses direction when 3m from start, logs every 2s
```

**Effect:** Spot walks autonomously using a sinusoidal gait. It patrols back and forth along a 3-metre corridor. Position is updated directly via Supervisor API rather than through physics, making movement deterministic and free of physics instability.

---

### 4.4 `run()` completely replaced

| Root | Repo |
|---|---|
| `self.standUp(2.0)` once | Loops `lieDown` / `standUp` / `sitDown` for 40 seconds |
| Infinite `while self.step(...)` loop | No ongoing loop after 40 seconds |
| Calls `execute_stride()` every step | No stride — just posture cycling |
| Handles water drop key 'D' in main loop | Water drop only inside `robotStep()` called from `movementDecomposition()` |

**Effect:** Root Spot is a **continuous autonomous patrol robot** that walks indefinitely and can drop water. Repo Spot performs a fixed 40-second animation and then stops. Root Spot is a much more useful simulation agent.

---

## 5. `worlds/forest_firefighters.wbt`

**Status: MODERATELY MODIFIED**

### 5.1 `TexturedBackgroundLight` — shadows disabled

| Root | Repo |
|---|---|
| `castShadows FALSE` added | No `castShadows` field (defaults to TRUE) |

**Effect:** Disables dynamic shadow casting from the sun/sky light. Improves simulation performance at the cost of visual realism.

---

### 5.2 Fire supervisor Robot node — GUI window removed

| Root | Repo |
|---|---|
| `window ""` | `window "fire"` |

**Effect:** The interactive fire/wind control panel (implemented in `plugins/robot_windows/fire/`) is **not shown** when running the root world. This is consistent with the removal of `wwiSendText`/`wwiReceiveText` in `fire.py`. Opening the panel in root would be a no-op as there is no communication code to drive it.

---

### 5.3 SquareManhole nodes — renamed

| Root | Repo |
|---|---|
| `name "drone 1 landing plate"` at `4 4 17.3` | Unnamed (default name) at `4 4 17.3` |
| `name "drone 2 landing plate"` at `4 3 17.3` | `name "manhole(1)"` at `4 3 17.3` |

**Effect:** Purely cosmetic rename. The landing pads are the same physical objects in the same positions; the root version just gives them descriptive names.

---

### 5.4 Spot robot REMOVED from world

| Root | Repo |
|---|---|
| No Spot node | `Spot { translation 6.5 3.254 17.12, controller "spot" }` |

**Effect:** Spot does not appear in the simulation when loading the root world file. Note that a new `spot.py` controller exists in root with a much richer autonomous behavior (§4), but the world file does not include the Spot robot. To use the new Spot controller, the user must manually add a Spot node to the world.

---

### 5.5 First Mavic2Pro — name, altitude, camera resolution

| Field | Root | Repo |
|---|---|---|
| `name` | `"Mavic 2 PRO"` (explicit) | Not set (gets default `"Mavic 2 PRO"`) |
| `translation Z` | `17.45` | `17.4` |
| Camera `width` / `height` | `100 × 100` | `200 × 200` |

**Effect:** Camera resolution halved (100×100 vs 200×200). Lower resolution means faster image processing in `fire_detection()` but reduced detection accuracy. Given that root also reduces camera sampling frequency (§1.3), both changes consistently trade accuracy for performance, relying on GPS navigation instead.

---

### 5.6 Second Mavic2Pro — typo fix and camera resolution

| Field | Root | Repo |
|---|---|---|
| `translation Z` | `17.45` | `17.43` |
| Camera `width` / `height` | `100 × 100` | `200 × 200` |
| `controllerArgs` | `--patrol_coords=21 21, 11 21, 11 11, 21 11` ✅ | `--patrol_coord=21 21, ...` ❌ (**missing 's'**) |

**Effect:** The original repo has a **bug** — the argument is `--patrol_coord` but the `optparse` option is defined as `--patrol_coords`. This means the second drone in the repo **silently ignores its patrol coordinates** and uses the default `"11 11, 11 21, 21 21, 21 11"` instead. Root fixes this typo, so the second drone correctly patrols the counter-clockwise route.

---

## 6. `plugins/robot_windows/fire/` (fire.html, fire.css, fire.js)

**Status: UNCHANGED.** All three plugin files are byte-for-byte identical between root and repo. The wind dial UI code itself was not modified — it was simply disconnected by removing the `window "fire"` reference in the world file and removing `wwi*` calls from `fire.py`.

---

## 7. `README.md`

**Status: UNCHANGED.** Identical in both root and repo.

---

## 8. New Files in Root (not in repo)

### 8.1 `active_blazes.json`

```json
[[13.673282186584602, 22.1877859346739]]
```

This is a **runtime artifact** generated by the modified `fire.py` supervisor. It contains the world `[x, y]` coordinates of every currently burning tree, updated every simulation step. The file persists on disk between simulation runs (showing the last known fire position). It is the shared communication channel between the fire supervisor and the drone controllers.

**Effect:** Without this file (on first run before the supervisor writes it), `fetch_active_blazes()` returns an empty list and the drone falls back to patrol mode — behavior degrades gracefully.

---

### 8.2 `firefighting_report.pdf`

A PDF report documenting the project. Not present in the original repo. Has no effect on simulation behavior.

---

## 9. Files in Repo but NOT in Root

### 9.1 `worlds/.forest_firefighters.wbproj`

Webots internal project file storing saved viewpoint positions and window layout. Not functionally significant — Webots regenerates it on first save. Root simply has not saved a project file yet.

---

## Summary Table

| File | Status | Key Impact |
|---|---|---|
| `controllers/autonomous_mavic/autonomous_mavic.py` | **Modified** | Drones navigate directly to GPS fire coordinates; no longer patrol-only |
| `controllers/fire/fire.py` | **Modified** | Publishes fire coordinates to JSON; wind GUI removed; either drone can start simulation |
| `controllers/mavic/mavic.py` | Unchanged | — |
| `controllers/spot/spot.py` | **Replaced** | Spot now autonomously patrols and walks indefinitely instead of 40s posture demo |
| `worlds/forest_firefighters.wbt` | **Modified** | Spot removed from scene; wind GUI disabled; drone camera resolution halved; patrol_coords typo fixed |
| `plugins/robot_windows/fire/*` | Unchanged | Wind GUI exists but is disconnected |
| `README.md` | Unchanged | — |
| `active_blazes.json` | **New (runtime)** | Shared fire location data between supervisor and drones |
| `firefighting_report.pdf` | **New** | Project documentation |
| `worlds/.forest_firefighters.wbproj` | **Missing** (repo only) | Non-functional Webots metadata |

---

## Architecture of the New Communication Channel

```
fire.py (Supervisor)
  │  every simulation step:
  │  broadcast_blaze_coordinates()
  └──► writes active_blazes.json  ─────────────────────────────────┐
                                                                   │
autonomous_mavic.py (Drone controller, runs independently)        │
  │  every 0.1s in run() loop:                                    │
  │  fetch_active_blazes()  ◄──────────────────────────── reads ──┘
  │
  ├─ if fire visible in camera → naive_approach()   (fine align, drop water)
  ├─ if GPS coords available  → navigate_towards_blaze()  (fly to fire)
  └─ else                     → move_to_target(waypoints) (patrol)
```

This decoupled design avoids the need for Webots inter-process communication (emitter/receiver nodes) — the JSON file on disk acts as a simple, reliable message bus.
