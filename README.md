# Drowsiness Detection Smart Helmet

Real-time optical eye-blink monitoring, haptic intervention, and RF vehicle interlock system — a low-cost, non-intrusive smart helmet designed to prevent fatigue-induced two-wheeler accidents.

**Institution:** KPR Institute of Engineering and Technology (KPRIET) — CAP Submission

📄 Full report: [Drowsiness_Smart_Helmet_Report.pdf](Drowsiness_Smart_Helmet_Report.pdf)

## Demo

▶️ [Watch the prototype demo video on YouTube](https://youtu.be/qGWeNugQf5U) (also playable at [ragav2009.github.io/demo.html](https://ragav2009.github.io/demo.html)) — the ESP32 helmet unit with the IR eye-blink sensor mounted on the glasses frame, responding when the sensor is covered (simulating prolonged eye closure). The video file is also in this repo as [demo.mp4](demo.mp4).

## Overview

Two-wheeler accidents caused by rider fatigue and micro-sleep episodes are a critical road-safety challenge, especially on long-distance and late-night rides. Dashboard camera systems designed for cars don't work for two-wheelers — helmet visors, head motion, glare and power requirements get in the way.

This project builds the safety system directly into the helmet. An infrared eye-blink sensor continuously monitors eyelid closure, distinguishing normal blinks (< 400 ms) from prolonged closure (over 2.0 seconds). When drowsiness is detected, the helmet vibrates and sounds an alarm within ~250 ms, and wirelessly alerts the vehicle unit — which also prevents ignition until the helmet strap is buckled.

## How it works

The system is split into two wirelessly coupled units:

### Helmet unit (transmitter)
- **TCRT5000 IR eye-blink sensor** — measures reflected infrared (950 nm) from the eye region to detect eyelid closure
- **ESP32** — signal conditioning, ambient-light calibration, blink-duration timing and packet encoding
- **Helmet wear switch** — a limit switch in the chin-strap buckle confirms the helmet is worn
- **Coin vibration motors (×2) + piezo buzzer** — immediate tactile and audible wake-up alert
- **433 MHz RF transmitter** — sends helmet-worn / normal / drowsiness-alert status to the vehicle

### Vehicle unit (receiver)
- **433 MHz RF receiver** — receives telemetry up to ~100 m line of sight
- **1-channel 5V relay interlock** — keeps the ignition circuit open until a valid "helmet buckled" signal is received
- **Dashboard buzzer & warning LED** — secondary alert when drowsiness is flagged

### Detection pipeline
1. **Sampling & calibration** — baseline IR reflection is sampled at power-up to adapt to day/night lighting inside the visor
2. **Blink filtering** — closures under 400 ms are normal blinks and are ignored
3. **Fatigue threshold** — continuous closure over 2.0 s is classified as drowsiness/micro-sleep
4. **Synchronized actuation** — vibration motors and buzzer fire immediately, and an alert is transmitted to the vehicle unit

## Hardware / bill of materials

| Component | Function | Specification |
|---|---|---|
| ESP32 | Real-time processing & timing | Xtensa dual-core, up to 240 MHz, 3.3V logic |
| TCRT5000 IR module | Non-contact eyelid tracking | 950 nm IR emitter / phototransistor |
| 433 MHz RF TX/RX pair | Helmet-to-vehicle telemetry | ASK modulation, ~100 m range |
| Coin vibration motors ×2 | Tactile temple wake-up alert | 3V DC, 12,000 RPM |
| 1-channel 5V relay | Engine ignition interlock | 10A switching capacity |
| 3.7V Li-Po + boost converter | Helmet node power | ~14 hours continuous runtime |

## Reported results

| Metric | Result |
|---|---|
| Drowsiness detection accuracy | 92% |
| Haptic alert response latency | 250 ms after threshold |
| Battery endurance | ~14 hours per charge |
| Prototype BOM cost | ~US$45 |

## Applications & future work

Useful for daily commuters, delivery riders and highway touring. Planned enhancements include GPS/GSM crash alerts, BLE telemetry to a phone app for fatigue logging, and speed-linked adaptive thresholds.

## Author

S. S. Ragav — Electronics and Communication Engineering, KPR Institute of Engineering and Technology.
Portfolio: https://ragav2009.github.io/
