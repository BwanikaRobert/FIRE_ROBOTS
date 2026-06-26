# Forest Firefighters

An autonomous wildfire simulation built on Webots R2021b. Two Mavic 2 Pro drones patrol a Sassafras forest, detect smoke using computer vision, and drop water to extinguish fires. A dynamic wind engine drives realistic fire propagation between trees.

> **Requires Webots R2021b** — other versions are not supported.

![fire](https://user-images.githubusercontent.com/12995815/131650395-876f5ce5-ecdc-4eb7-83bc-a86f94709e32.png)


## What Was Changed From the Original Project

This version extends the original [Cyberbotics forest firefighters project](https://github.com/cyberbotics/webots-projects) with the following modifications:

- **GPS fire navigation** — the fire supervisor publishes the world coordinates of every burning tree to `active_blazes.json` each simulation step. Both drones read this file and fly directly to the nearest fire rather than waiting to detect it visually during patrol.
- **Three-tier navigation** — each drone evaluates in order: camera alignment if fire is visible, GPS navigation if coordinates are available, patrol fallback otherwise.
- **Dynamic wind restored** — `Wind.evolve()` runs every step, causing fire spread direction to drift realistically throughout the simulation.
- **Camera resolution reduced** — from 200×200 to 100×100 pixels to reduce memory usage.
- **Spot robot removed** — removed from the world file to reduce simulation load.
- **Wind GUI disconnected** — the `window "fire"` panel is removed; wind now runs automatically without user input.
- **Simulation start fixed** — either drone reaching altitude above 40 m starts the fire (was exact name match on drone 1 only).


## Setup

1. Install [Webots R2021b](https://cyberbotics.com/doc/guide/installation-procedure).
2. Install Python 3.8 — the last version with a Windows installer is [Python 3.8.10](https://www.python.org/downloads/release/python-3810/).
3. Install dependencies:
   ```
   pip install numpy opencv-python
   ```
4. Open `worlds/forest_firefighters.wbt` in Webots.
5. The simulation starts automatically once either drone climbs above 40 m.


## Controllers

| Controller | File | Description |
|---|---|---|
| Fire Supervisor | `controllers/fire/fire.py` | Manages ignition, propagation, extinction, wind, and publishes fire GPS coordinates to `active_blazes.json` |
| Autonomous Drone | `controllers/autonomous_mavic/autonomous_mavic.py` | Patrol, OpenCV smoke detection, GPS navigation, water drop |
| Manual Drone | `controllers/mavic/mavic.py` | Keyboard-controlled drone for manual intervention |


## How the Drones Work

Each autonomous drone runs the same control loop independently:

1. **Patrol** — cycle GPS waypoints passed as `--patrol_coords` in the world file. Drone 1 patrols clockwise, Drone 2 counter-clockwise.
2. **Navigate** — when `active_blazes.json` contains fire coordinates, the drone flies directly to the nearest one using GPS bearing navigation.
3. **Fine-align** — when fire appears in the camera frame, the drone adjusts until the smoke is centred in the image (within 20 pixels).
4. **Extinguish** — drops 15 units of water via `setCustomData()`. The supervisor spawns a physics water node at the drone's GPS position.
5. **Cooldown** — suppresses fire detection for 15 seconds after a drop to prevent water spray from being re-detected as smoke.


## Runtime File

`active_blazes.json` is written by the fire supervisor every simulation step and read by the drones. It contains the world `[x, y]` coordinates of all currently burning trees:

```json
[[24.49, 15.32], [15.40, 20.01]]
```

The file is created automatically at runtime. If it does not exist on startup the drones fall back to patrol mode.


## Fire and Wind Parameters

These can be adjusted in `controllers/fire/fire.py`:

| Parameter | Default | Effect |
|---|---|---|
| `Fire.MAX_PROPAGATION` | 5 m | Maximum distance fire can spread between trees |
| `Fire.MAX_EXTINCTION` | 4 m | Maximum distance from a tree at which water extinguishes it |
| `Fire.FIRE_DURATION` | 50 steps | How long a fire burns before the tree is consumed |
| `Wind.INTENSITY_EVOLVE` | 0.01 | Rate at which wind intensity drifts per step |
| `Wind.ANGLE_EVOLVE` | 0.005 | Rate at which wind direction drifts per step |
| `Tree.ROBUSTNESS_VARIATION` | 2 | Variation in tree resistance to ignition |


## Demo Videos

Wildfire propagating through a tree:

https://user-images.githubusercontent.com/1264964/130241653-c0fd0966-1ce2-41d1-aeae-452a187b95be.mp4

Mavic 2 Pro fighting a wildfire:

https://user-images.githubusercontent.com/12995815/131981332-7b0c6105-5910-4962-8e67-b953e10be9d6.mp4

Two autonomous drones patrolling, detecting, and dropping water:

https://user-images.githubusercontent.com/48200998/135884718-92a00c63-9f73-4557-96ce-58445ba5eb83.mp4
