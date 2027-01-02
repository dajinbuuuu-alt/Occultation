# Occultation

**Occultation: N-Body Dynamics** is a 2-D orbital dynamics and astrophysics simulator that runs in the browser. The whole simulator is one self-contained HTML file: there is no build step, no install, and no network access.

It integrates Newtonian gravity with a Velocity Verlet integrator and Plummer softening, with optional momentum-conserving merges or elastic collisions. Rendering is done on a Canvas 2D surface, with trails, bloom, lensing around black holes and a set of analysis overlays.

## How to open

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).

That is all. The page also works as a static site, so it can be served from any static file host (for example GitHub Pages, if enabled for this repository).

## Scenarios

Choose a scenario in the **Simulation** panel on the left. The default is **Solar System**.

- **Lifecycles:** Stellar nursery, Core-collapse supernova (a 22 M☉ star ends as a black hole)
- **Built:** Solar System, What if: double planet mass, What if: sun becomes a black hole, What if: Jupiter became a star, What if: Mars became a star, Binary Star System, Figure-8 Three-Body, Spiral Galaxy Collision, Black Hole (Accretion Disk), Slingshot / Gravity Assist
- **Real systems:** TRAPPIST-1, Kepler-16 b, Alpha Centauri, Pluto & Charon
- **Deep sky:** Pleiades, Algol, Sirius, Antennae, M82, Crab Nebula, M13, Orion
- **Experiments:** Kirkwood gaps, Trojans at L4 / L5, Roche disruption, Surprise me (seeded), Universe generator (seeded)
- **Empty Sandbox**

The deep-sky scenarios use published masses, sizes, orbits and velocities, scaled into the simulator's units. Star and particle counts are reduced to fit the 700-body limit. Each note names its sources and says plainly what is scaled or modeled. Stellar evolution starts off in these scenes so the measured population stays at its epoch. Seeded scenarios can be re-rolled, and the seed is kept in the address bar.

## Things to try

- **Roche limit:** a loose rubble pile on a plunging orbit is pulled apart by the tidal gradient of its star. Star lifecycles also include a Roche limit disruption rule.
- **Roche disruption** and the **Trojans / Kirkwood gaps** experiments are in the Experiments group of the scenario list.
- **Missions:** eight checked challenges (First Orbit, Gravity Assist, Collision Course, Seven Worlds, Binary Balance, Escape Velocity, Chaos, Architect). Open **Missions** in the top-left header.
- **Study:** a separate workspace with object cards, an H-R diagram, light curves, equations and a study timer. Open **Study** in the top-left header.
- **Help:** open **?** in the top-left header for the full shortcut list and short explanations.

## Controls

The **Simulation** panel holds the main run controls: Play / Pause, Step, ×10, Reset, Clear, Save PNG, sim speed, stellar evolution clock, gravity G, softening ε, trail length, collisions (Merge / Bounce (elastic, e = 1.00) / None), camera lock, and display overlays (Trails, Paths, Velocity, Force, Long exposure, Ellipse, ε rings, Shadow, Lensing). It also has Snapshot, Sound (sonification), Cinema mode and a music volume slider.

The **Body Spawner** panel lets you add bodies: Asteroid, Planet, Star, Black Hole, Nebula, Neutron star, Pulsar, Magnetar and Comet. You can set mass, radius, colour, starting lifecycle stage, and placement (free drag, or orbit around the dominant body, a chosen point or a chosen body). A selected body can be focused, twinned with a tiny velocity change, deleted, pinned or made massless.

Other panels show **Conservation** (kinetic, potential and total energy, angular momentum, drift since load), an **Event log** (merges, escapes, collisions), the **State vector** and the **Key bindings**.

### Keyboard and mouse shortcuts

| Input | Action |
| --- | --- |
| Right drag | Pan camera |
| Wheel | Zoom |
| `H` | Hide interface |
| `Space` | Play / pause |
| `.` / `Shift` + `.` | Step 1 / 10 frames |
| `R` | Reset scenario |
| `C` | Clear the field |
| `V` | Velocity vectors |
| `F` | Force vectors |
| `T` | Trails |
| `Esc` | Deselect / close |
| `M` | Missions |
| `?` | Help |
| Left drag | Launch a body |
| Click | Drop a stationary body |
| Drag a body | Fling it (applies an impulse) |
| `Alt` drag | Ruler: distance and period |
| `D` | Chaos twin |
| `P` | Pin / unpin a body |
| `U` | Make a body massless |
| `Delete` | Delete selected body |
| `Ctrl` + `Z` | Undo delete |
| `K` | Ideal ellipse overlay |
| `L` | Long-exposure trails |
| `E` | Draw the softening radius |
| `S` | Sonification |
| `X` | Cinema mode |

## Notes

- The simulation runs in its own units. A star preset of 2500 mass units is set to one solar mass; times are shown in simulation time units (tu).
- The interface has three detail levels: **Notes** (plain names, essentials only), **Instrument** (the default) and **Lab** (raw numbers on the frame).
- Some settings and mission progress are saved in the browser's local storage.
