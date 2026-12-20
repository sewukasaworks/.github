# Sewukasa Works

**Automation, Embedded Systems & Applied Robotics Engineering Collective.**

Sewukasa Works is an independent engineering workspace and technical study group focused on bridging physical hardware with reliable control software—spanning industrial automation (PLC/SCADA), embedded DSP, edge-to-cloud IIoT, and autonomous robotics.

### Core Engineering Focus

- **Embedded Systems & Edge DSP:** Real-time sensor acquisition, digital signal processing (FFT), and deterministic firmware on ESP32 and STM32 architectures.
- **Industrial IoT & Telemetry:** Resilient edge-to-cloud data pipelines using UART, RS-485/Modbus, and dual-broker MQTT failover architectures.
- **Robotics & Autonomy:** ROS 2 perception, planar 2D navigation, and kinematic modeling for autonomous vehicles and industrial manipulators.
- **Industrial Control & CAD:** PLC ladder/structured text programming (Siemens, Omron, Schneider), control loop simulation (MATLAB/Simulink), and 3D mechanical prototyping (Autodesk Inventor).

### Platform Index & Naming Convention

Internal project codes follow `SW-ABC-D00-E` (`ROB` / `IOT` | 2-digit series | version letter starting from `A`).

| Code | Platform | Repository Slug | Scope | Status |
| :--- | :--- | :--- | :--- | :--- |
| `SW-ROB-M61-A` | **Hasta** | `hasta-01-manipulator` | 6-DOF vision-guided robotic arm | Planned |
| `SW-ROB-GV01-A` | **Ratha** | `ratha-01-gv` | Planar 2D AGV / AMR platform | Planned |
| `SW-ROB-MV01-A` | **Sagara** | `sagara-01-mv` | Planar 2D autonomous surface vehicle | Planned |
| `SW-ROB-AV01-A` | **Akasa** | `akasa-01-av` | Air vehicle platform | Reserved |
| `SW-IOT-T01-A` | **Sutra** | `sutra-01-telemetry` | Generic telemetry, edge DSP & MQTT failover core | Planned (Extraction) |
| `SW-IOT-MT01-A` | **Aveks** | `aveks-01-monitoring` | Generic API, storage & monitoring dashboard core | Planned (Extraction) |
| `TBD` | **Mula** | `mula-01-rebuild` | Rebuilt legacy systems standardized to core specs | Backlog |

*Academic coursework archives and external competition builds are maintained outside this organization.*

### Roadmap

- [x] Establish organization workspace & visual identity
- [ ] Publish standardized README and repository hygiene templates
- [ ] Extract sterile `Sutra` and `Aveks` core baselines
- [ ] Kick off modular simulation and design sprints for `ROB` platforms
- [ ] Open collaborative Pull Request workflows for study group contributors

### Maintainer & Contact

Initiated and maintained by [Ananda Abila](https://github.com/AnandaAbila) (Automation Engineering — Universitas Negeri Jakarta).  
For technical discussions, research collaboration, or study group inquiries: `mail.sewukasaworks@gmail.com`
