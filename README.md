# archive

Old GTPL code that is no longer built or used, kept so it can be read or revived if anyone needs it.
The top-level folders were the `legacy/` folder of the [`lander`](https://github.com/GTPL-Testing/lander)
monorepo until 2026-12-23. `old-repos/` holds the old GTPL repos that were folded into `lander` and
`aiaa-research`, each with its full history. Nothing here is maintained, built or tested. Do not start new work here: copy what you
need into `lander` instead.

This repo is private because the old monoprop firmware's history contains a Wi-Fi password.

| Folder | What it was | Replaced in `lander` by |
|---|---|---|
| `navigation/rust-ekf` | Heap-based Rust ES-EKF the Lander used to navigate with | `gnc/navigation/estimation` |
| `navigation/AttitudeEstimation`, `navigation/SensorSimulation` | C++, Python and Java attitude filter prototypes, synthetic sensor data, and a list of the bugs found in them | `gnc/navigation/estimation` |
| `Monoprop/` | Original MonopropUAV `Common` and `Drone` crates (`original-MonopropUAV-README.md` is that repo's README) | `vehicles/monoprop/firmware` and `vehicles/monoprop/ground-control` |
| `ControlLoop/` | Early C++ flight-software control loop (LQR, filters, data mocker) | `vehicles/monarch/flight-software` |
| `control/` | Old control prototypes: Python LQR, TVC and RCS studies, MATLAB Coder output, the stand-alone `rcs` crate | `gnc/control/MPC`; RCS in `vehicles/monarch/flight-software/src/algorithms/rcs.rs` |
| `sim/` | Python and MATLAB dynamics models (1D fuel sim, the "FHL" 6-DOF + MPC model) and sample runs | `sim/RocketSimulation/rust_rocket_sim` |
| `monoprop-firmware/` | First monoprop firmware | `vehicles/monoprop/firmware` |

The READMEs inside each folder still use the paths from when it lived in `lander` (for example
`legacy/control`, `flight/lander`, `firmware/`). The table above has the current names.

## old-repos/

One folder per old repo, merged in with its whole history (`git log -- old-repos/<name>` shows it).
The default branch is the folder; each other branch is kept as the branch `old/<name>/<branch>`.

| Folder | Was | Now in |
|---|---|---|
| `navigation`, `control`, `guidance` | GN&C repos | `lander/gnc/` |
| `simulations` | Simulation repo | `lander/sim/` |
| `monoprop-flight-software`, `monoprop-prototype-software`, `monoprop-firmware`, `monoprop-electronics` | Monoprop repos | `lander/vehicles/monoprop/` (and `vehicles/monarch/flight-software`) |
| `MonopropUAV` | The original combined Monoprop repo, before it was split | the monoprop repos above |
| `ground-system`, `ground-station` | Ground software | `lander/ground/` |
| `Propulsion` | Propulsion analysis and design | `lander/vehicles/monarch/propulsion/` |
| `Avionics` | Avionics board files | `lander/hardware/avionics/` |
| `training`, `Git-Training`, `PropulsiveLandersGitTutorial`, `demo-repository` | Training material and git tutorials | `lander/training/` |

Not here: `lossless-navigation-paper` and `Collaborative-Navigation-Paper` are in `aiaa-research` with
their history; `Testing`, `wiki` and `pl-website` are still live repos.

## History of the top-level folders

The commits here are the `lander` commits that touched these files, filtered down to this folder.
Each file's older history, from before it was merged into `lander`, is in `lander`'s own history
(the "Import ... with full history" merges) and in the original repos' backup bundles.
