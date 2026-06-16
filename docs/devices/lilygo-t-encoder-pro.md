# LilyGo T-Encoder Pro (1.53" round knob)

1.53" (390×390) round AMOLED display with ESP32-S3, rotary encoder, and push button. A compact media controller designed around knob-driven interaction. Tested with Home Assistant media players.

## Hardware

- **Display:** 1.53" round AMOLED, 390×390, CO5300 via Quad SPI
- **Knob:** Rotary encoder (GPIO1/GPIO2) with push button (GPIO0)
- **MCU:** ESP32-S3, 16MB flash, 8MB PSRAM (octal)
- **No touchscreen** — all interaction is knob and button driven

## Where to buy

- **Board:** [LilyGo T-Encoder Pro](https://www.lilygo.cc/products/t-encoder-pro) (~€25)

## Install

Use the [Getting Started](/) guide and the web installer to flash firmware. Select the `lilygo-t-encoder-pro` image.

For manual installation via the ESPHome dashboard, see [ESPHome Config](/advanced/esphome-config) (this device uses the `lilygo-t-encoder-pro` package).

## Interaction

This device uses knob and button interaction on the compact round display:

- **Button press** — toggle track info overlay (title, artist, transport controls)
- **Button press (while panel open)** — close settings panel
- **Button long press (5 s)** — turn off display
- **Transport buttons** — prev / play-pause / next (visible with overlay)
- **Knob rotation** — opens volume panel; turn to adjust volume
- **Knob (panel open, single speaker)** — volume up/down
- **Knob (panel open, multiple speakers)** — browse speakers

### Speaker grouping

When multiple speakers are available, the knob browses through speakers one at a time with a segmented ring indicator:

- **Knob** — browse speakers (Level 1) or adjust volume (Level 2)
- **Tap speaker view** — open volume detail for the selected speaker
- **Toggle button** — join/unjoin speaker from group
- **Close button / Button press** — exit panel or back to browse

### Unique features

- **Circular progress arc** — track progress shown as a thin ring at the display edge
- **Accent color extraction** — UI tints from dominant album art color

## Notes

- The backlight pin defaults to **GPIO45**. If your board revision uses a different pin, set `backlight_output` accordingly in `device/device.yaml`.
- The rotary encoder uses internal pull-ups on GPIO1/GPIO2. If your hardware has external pull-ups, remove the `pullup: true` setting.
