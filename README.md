# SolarMesh Node

[![build](https://github.com/manojmallick/solarmesh-node/actions/workflows/build.yml/badge.svg)](https://github.com/manojmallick/solarmesh-node/actions/workflows/build.yml)
[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial-blue)](LICENSE)

A PlatformIO firmware **simulation** of an adaptive, solar-powered
[Meshtastic](https://meshtastic.org) infrastructure node. It models battery
voltage, solar input, beacon counts and battery-aware sleep intervals, and
prints the simulated telemetry as JSON lines over serial.

> **Simulation only.** This project does not read a real battery or solar
> charge controller, does not enter deep sleep, and does not send or receive
> LoRa or Meshtastic packets. Do not use it as firmware for unattended or
> safety-critical equipment. Hardware support and field behaviour have not been
> implemented or validated.

## How it works

Each loop iteration simulates one beacon cycle:

1. Draw a random solar level between `0.00` and `0.99`.
2. Charge the battery by `+0.01 V` if solar is above `0.4`, otherwise drain it
   by `0.005 V`.
3. Clamp the battery voltage to the `3.3 V` – `4.15 V` range.
4. Pick the sleep interval: **120 s** if the battery is below `3.6 V`,
   otherwise **30 s**. Lower battery means longer sleep.
5. Blink the LED and print one telemetry line, then wait. On `esp32dev` the
   wait is scaled down (`sleep_s × 10 ms`) so the demo is watchable; a real
   node would call `esp_deep_sleep`.

Example serial output:

```json
{"beacon":1,"battery_v":3.96,"solar":0.72,"sleep_s":30}
{"beacon":2,"battery_v":3.95,"solar":0.18,"sleep_s":30}
```

## Getting started

Requirements: [PlatformIO Core](https://platformio.org/install/cli) and, for
device builds, an ESP32 development board (`esp32dev`).

```bash
# Build the ESP32 simulation firmware
pio run -e esp32dev

# Run the native unit tests (no hardware needed)
pio test -e native
```

Flash and monitor only if you understand your target board and serial settings:

```bash
pio run -e esp32dev --target upload
pio device monitor -b 115200
```

## Project layout

| Path | Purpose |
| --- | --- |
| `src/main.cpp` | Simulated telemetry loop |
| `test/test_solar.cpp` | Native Unity tests for battery clamping, charge/drain ticks and sleep-interval selection |
| `platformio.ini` | `esp32dev` and `native` build environments |
| `.github/workflows/build.yml` | CI: builds the firmware and runs the native tests |

The test file currently replicates the model logic rather than importing it
from `src/`; moving it into a shared library is a natural next step.

## Roadmap

Not implemented yet:

- Real battery and solar charge-controller readings
- Deep-sleep duty cycle
- LoRa / Meshtastic beacon transmission
- Field validation

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). This is a
source-available license that restricts commercial use; it is not an
OSI-approved open-source license. See the license for terms and exceptions.
Third-party dependencies retain their own licenses.

Copyright 2026 Manoj Mallick.
