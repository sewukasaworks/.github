# Sewukasa Works

**Automation, Embedded Systems & Applied Robotics Engineering Collective.**

Sewukasa Works is an independent engineering workspace and technical study group focused on bridging physical hardware with reliable control software—spanning industrial automation (PLC/SCADA), embedded DSP, edge-to-cloud IIoT, and autonomous robotics.

---

### Core Engineering Focus

- **Embedded Systems & Edge DSP:** Real-time sensor acquisition, digital signal processing (FFT), and deterministic firmware on ESP32 and STM32 architectures.
- **Industrial IoT & Telemetry:** Resilient edge-to-cloud data pipelines using UART, RS-485/Modbus, and dual-broker MQTT failover architectures.
- **Robotics & Autonomy:** ROS2-based perception, navigation, and kinematic modeling for autonomous surface vehicles and industrial manipulators.
- **Industrial Control & CAD:** PLC ladder/structured text programming (Siemens, Omron, Schneider), control loop simulation (MATLAB/Simulink), and 3D mechanical prototyping (Autodesk Inventor).

---

### Featured Systems & Ongoing Initiatives

*Currently maintained through core individual and cross-disciplinary competition builds:*

- **Structural Health Monitoring System (SHMS) Edge-to-Cloud Pipeline:** High-frequency vibration acquisition (`1,000 Hz` sampling, `4,096-point` FFT on ESP32 + MPU6500) paired with a resilient dual-broker MQTT gateway (`Mosquitto` primary + `EMQX` cloud failover). Developed for bridge instrumentation (IBDC 2027) and IIoT telemetry research.
  - Core repositories: [`shms-esp32-fft-node`](https://github.com/AnandaAbila/shms-esp32-fft-node) · [`shms-dual-mqtt`](https://github.com/AnandaAbila/shms-dual-mqtt)
- **Autonomous Marine & Manipulator Control (In Progress):** ROS2 Humble software architecture for autonomous vessel navigation and 4-DOF vision-guided robotic arm control.

---

### Roadmap

- [x] Establish organization workspace & visual identity
- [ ] Publish standardized engineering boilerplates
- [ ] Integrate multi-node live telemetry & competition hardware modules
- [ ] Open collaborative Pull Request workflows for study group contributors

---

### Maintainer & Contact

Initiated and maintained by [**Ananda Abila**](https://github.com/AnandaAbila) (Automation Engineering — Universitas Negeri Jakarta).  
For technical discussions, research collaboration, or study group inquiries: **mail.sewukasaworks@gmail.com**
