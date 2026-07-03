<div align="center">

# 🌿 MowgliNext

**Open-source autonomous robot mower — ROS2, RTK-GPS, and a factor-graph localizer.**

[![Website](https://img.shields.io/badge/website-mowgli.garden-2ea44f?style=flat-square)](https://mowgli.garden)
[![Wiki](https://img.shields.io/badge/docs-wiki-blue?style=flat-square)](https://github.com/mowglinext/mowglinext/wiki)
[![License](https://img.shields.io/badge/license-open--source-lightgrey?style=flat-square)](https://github.com/mowglinext/mowglinext)

</div>

---

MowgliNext turns an OpenMower-class robot mower into a fully autonomous, GPS-guided lawn robot. It is a single monorepo covering the whole stack — from STM32 motor firmware to a Nav2 navigation stack to a web GUI you drive from your phone.

## What's inside

| Layer | Tech |
|-------|------|
| **Localization** | GTSAM iSAM2 factor graph (`fusion_graph`) — RTK-GPS lever-arm + wheel/gyro odometry, optional LiDAR scan-matching & loop-closure. Owns both `map→odom` and `odom→base_footprint`. |
| **Navigation** | ROS2 Kilted + Nav2 — MPPI coverage control, RotationShim, collision monitor, opennav_docking. |
| **Behavior** | BehaviorTree.CPP v4 — mowing / recording / manual / docking / emergency state machine. |
| **Coverage** | Fields2Cover v3 — headland rings + serpentine swaths, hole-aware continuous paths, blade-off transits around obstacles. |
| **Firmware** | STM32F103 — motor PID, IMU, blade safety authority, battery. |
| **GUI** | Go + React over Foxglove — area mapping, live monitoring, config, calibration. |

## Get started

- 🚀 **Install & compose the stack:** [mowgli.garden](https://mowgli.garden)
- 📖 **Docs, architecture & configuration:** [the Wiki](https://github.com/mowglinext/mowglinext/wiki)
- 🧭 **First-boot checklist:** [`docs/FIRST_BOOT.md`](https://github.com/mowglinext/mowglinext/blob/main/docs/FIRST_BOOT.md)
- 💻 **Source:** [`mowglinext/mowglinext`](https://github.com/mowglinext/mowglinext)

## Contributing

Issues and pull requests are welcome — see [`CONTRIBUTING.md`](https://github.com/mowglinext/mowglinext/blob/main/CONTRIBUTING.md). Have a question or an idea? Start a [Discussion](https://github.com/mowglinext/mowglinext/discussions).

> ⚠️ **Safety first.** This robot has spinning blades. The STM32 firmware is the sole blade-safety authority; ROS2 blade commands are fire-and-forget and the firmware decides whether to execute. Never bypass firmware safety checks.

<div align="center">
<sub>Built by the MowgliNext community 🌱</sub>
</div>
