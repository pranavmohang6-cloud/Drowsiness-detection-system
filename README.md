<div align="center">

# 👁️ Smart Drowsiness Detection System 🚨

**Real-time eye-closure monitoring & instant wake-up alarm powered by ESP32 / Arduino.**

![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-2EA44F?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F7DF1E?style=for-the-badge)

*Stay awake. Stay safe. Built for drivers, late-night coders, and embedded safety projects.* ⚡

</div>

---

## ✨ Key Features

- ⚡ **Real-Time Tracking** — Polls the eye-blink sensor at **50 Hz** (`20 ms` intervals) for snappy detection.
- ⏱️ **Custom Sensitivity** — Tweak the drowsiness threshold in milliseconds with a single constant.
- 🔔 **Instant Alarm Reset** — The buzzer kills itself the exact millisecond your eyes pop back open.
- 📡 **Live Serial Telemetry** — Streams exact eye-closure duration and system alerts at `115200` baud.
- 🪶 **Zero External Libraries** — Pure, lightweight, non-blocking `millis()` timing out of the box.

---

## 🛠️ Hardware Needed

| 🧩 Component | 📝 Specification |
| :--- | :--- |
| 🧠 **Microcontroller** | ESP32 (or any Arduino-compatible board) |
| 👁️ **Eye-Blink Sensor** | IR Eye-Blink Module (Active `LOW` when closed) |
| 🔊 **Buzzer** | Active Buzzer Module |
| 🔌 **Accessories** | Jumper Wires & USB Data Cable |

---

## 📍 Pinout & Wiring

| Component | Pin | Mode | Active Level |
| :--- | :---: | :---: | :---: |
| 👁️ **Eye Sensor** | `GPIO 4` | `INPUT` | `LOW` 🟢 |
| 🔊 **Buzzer** | `GPIO 23` | `OUTPUT` | `HIGH` 🔴 |

---

## ⚙️ How It Works

```text
👀 Eyes Open ──▶ 😴 Eyes Close (Start Timer) ──▶ ⏱️ Duration >= Threshold?
                                                        │
                     ┌────────────── NO ────────────────┴──────────────── YES ──────────────┐
                     ▼                                                                      ▼
           🔄 Keep Monitoring                                                      🚨 BUZZER ON!
                                                                                            │
                                                                                   👀 Eyes Reopen?
                                                                                            ▼
                                                                                 🔕 Reset & Silence
