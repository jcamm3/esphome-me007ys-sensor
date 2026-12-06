# ME007YS Ultrasonic Sensor (ESPHome component)

An ESPHome external component for the **DFRobot SEN0312 / DYP-ME007YS** waterproof ultrasonic distance sensor. It reads the sensor's UART frames and publishes the distance in centimetres, with range checks, spike filtering and optional diagnostics.

**Version 1.2.1** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer

## Features

- Parses the sensor's 4-byte UART frame (`0xFF`, high byte, low byte, checksum) at 9600 baud
- Distance in centimetres (0.1 cm resolution)
- Valid range `min_valid_cm`–`max_valid_cm` (default 28–450 cm, the sensor's spec)
- Too-close readings: publish NaN, the minimum, or the last good value (`too_close_behavior`)
- Too-far readings: always NaN with status `too_far`
- Spike filtering: a guard band above the minimum (`guard_cm`), a step limit (`max_step_cm`), and N matching frames before publishing (`require_consecutive`)
- Diagnostics: frame rate (Hz), status text (`ok`, `too_close`, `too_far`, `checksum_error`, `idle`) and the raw distance in mm

## Hardware

| Component | Details |
|---|---|
| Sensor | DFRobot SEN0312 / DYP-ME007YS (UART output version) |
| Supply | 3.3–5 V |
| Interface | UART, 9600 baud, 8N1 |

## Wiring

| Sensor wire | ESP pin | Notes |
|---|---|---|
| VCC | 5 V (or 3.3 V) | |
| GND | GND | |
| TX | UART RX (`rx_pin`) | Distance frames |
| RX | UART TX (`tx_pin`) | Optional; leave unconnected for continuous output |

## Getting Started

Add the component and a UART to your device YAML:

```yaml
external_components:
  - source: github://jcamm3/esphome-me007ys-sensor@main
    components: [me007ys]

uart:
  id: uart_me007ys
  tx_pin: GPIO1
  rx_pin: GPIO3
  baud_rate: 9600
  rx_buffer_size: 256

sensor:
  - platform: me007ys
    uart_id: uart_me007ys
    name: "Water Level Distance (cm)"
```

A complete example with every option is in [`examples/me007ys_esp32c3.yaml`](examples/me007ys_esp32c3.yaml).

## Configuration

| Option | Default | Description |
|---|---|---|
| `uart_id` | — | UART bus the sensor is on (9600 baud) |
| `update_interval` | `500ms` | How often buffered frames are processed |
| `min_valid_cm` | `28.0` | Readings at or below this are "too close" |
| `max_valid_cm` | `450.0` | Readings at or above this are "too far" (NaN) |
| `too_close_behavior` | `nan` | `nan`, `min` (publish `min_valid_cm`) or `last` (hold the last good value) |
| `guard_cm` | `5.0` | Extra band above `min_valid_cm` that is also treated as too close |
| `max_step_cm` | `0` (off) | Ignore a frame that jumps more than this from the last published value |
| `require_consecutive` | `1` | Publish only after this many frames agree within 1 cm |
| `debug_raw` | `false` | Log every frame (needs logger level `VERY_VERBOSE`) |
| `frame_rate_hz` | — | Optional sensor: valid frames per second |
| `status` | — | Optional text sensor: `ok`, `too_close`, `too_far`, `checksum_error`, `idle` |
| `raw_mm` | — | Optional sensor: raw distance in mm |
| `raw_mm_policy` | `all` | `all` (every checksum-valid frame) or `valid_only` (in-range frames only) |

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
