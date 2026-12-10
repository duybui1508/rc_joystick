# RC Joystick — Web Bluetooth Controller for an STM32 Car

A single-page web app that drives a 2WD STM32 car from a phone over Bluetooth Low Energy. No app install: open `index.html` in a browser with Web Bluetooth (Chrome on Android/desktop, or **Bluefy** on iPhone).

Firmware for the car: [stm32-projects](https://github.com/duybui1508/stm32-projects) (`learn/STM32_RC_Car`).

## Features

- **Touch joystick** mixed into two wheel speeds (`left = y + x`, `right = y − x`), sent 20 times per second while held; a frame is skipped if the previous one is still being written, so commands never queue up.
- **Minimum start-up speed** (45 %) so the TT motors on the L298N get enough torque to start.
- **Wheel trim slider** (±20 %, saved in the browser) to correct a car that drifts to one side.
- **Fail-safe:** releasing the joystick sends Stop; the car also stops by itself if no command arrives for 0.5 s.

## Protocol

Connects to a BT05 / HM-10 style BLE UART module: service `FFE0`, characteristic `FFE1`. Each command is a text line ending in `\n`:

| Command | Meaning |
| --- | --- |
| `J<left>,<right>` | Wheel speeds in %, −100 to 100 (e.g. `J80,40`) |
| `S` | Stop |

## Use

1. Power the car and open `index.html` (locally or from any HTTPS host such as GitHub Pages).
2. Tap **Kết nối Bluetooth** (Connect) and pick the BT05 module.
3. Drag the joystick to drive; release to stop. Use the trim slider if the car drifts.
