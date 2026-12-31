# Muhammad Azfar Najam

MSc Cyber Security student at Arden University, based in Berlin. I have professional experience supporting banking applications, investigating incidents and reviewing fraud alerts. I’m open to working-student roles across Germany in cybersecurity, embedded security, security engineering, SOC and threat detection, and IT operations.

| Area | Experience and tools |
| --- | --- |
| Embedded security | C/C++ and ESP-IDF, Secure Boot V2, signed updates and rollback on an emulated ESP32-C3, MCUboot imgtool, MicroPython on a simulated ESP32 |
| Security monitoring | Fraud alert review, incident investigation, log analysis and anomaly detection on simulated telemetry |
| IT operations | Banking application support, troubleshooting, Linux and Python automation |

## Selected Projects

### [Firmware Update Verification Lab](https://github.com/AzfarNajam/firmware-update-verification-lab)

**Can a correctly signed update still lose readings?** I built signed pulse-counting firmware for the ESP32-C3 and ran 60 update trials in the QEMU emulator. Half accepted the update straight away. The other half ran a 20-pulse health check first. Each dot below is one pulse.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AzfarNajam/AzfarNajam/main/assets/health-check-dark.svg">
  <img src="https://raw.githubusercontent.com/AzfarNajam/AzfarNajam/main/assets/health-check-light.svg" width="640" alt="Two grids of 100 pulses. In the first, every 10th pulse is lost from the start. The health check tests pulses 1 to 20, so it caught this fault in 10 of 10 runs and the old firmware was restored. In the second, losses start after pulse 50. The check missed this fault in 9 of 9 runs and the faulty update was kept.">
</picture>

The health check caught the first fault but could not see the second, which starts too late. Accepting straight away kept both faulty updates. Two trials timed out, and I report them as unresolved. Separate tests, on the emulated chip and with MCUboot imgtool, rejected altered images and untrusted signers.

[Study report](https://github.com/AzfarNajam/firmware-update-verification-lab/blob/main/docs/study.md) · [Results and controls](https://github.com/AzfarNajam/firmware-update-verification-lab/blob/main/evidence/study-01/summary.md) · [Incident timeline (PDF)](https://github.com/AzfarNajam/firmware-update-verification-lab/blob/main/output/pdf/incident-timeline.pdf)

### [ControlBridge](https://github.com/AzfarNajam/controlbridge)

An offline lab about when evidence can be trusted, in two parts:

- **ESP32 door sensor.** The first version checked the switch 30 ms after it changed and reported 10 of 25 test pulses. The new recorder saves every change first and captured all 25. Both ran in the Wokwi simulator.
- **Storage setting check.** A Python tool checks one storage-account setting against synthetic evidence. Missing, stale or failed evidence is reported as unknown, never as a pass.

### [Smart Meter Anomaly Detector](https://github.com/AzfarNajam/smart-meter-anomaly-detector)

I compared four detectors on synthetic hourly electricity readings. On one held-out simulation, the combined detectors flagged 184 of 250 anomalous readings with 68 false alarms. CUSUM flagged 125 with two false alarms.

### [RoleAtlas DE](https://github.com/AzfarNajam/RoleAtlas-DE)

A local job board for security, embedded and IT roles in Germany, built with the Python standard library and plain JavaScript. The server runs on the user’s own computer, fetches from fixed hosts only and keeps the last good results when a feed fails. The [security notes](https://github.com/AzfarNajam/RoleAtlas-DE/blob/main/SECURITY.md) cover its threat model.

<img src="https://raw.githubusercontent.com/AzfarNajam/RoleAtlas-DE/main/snapshots/board.png" width="420" alt="RoleAtlas job board showing 12 fictional demo jobs with filters for work arrangement and job type">
