# RC Joystick — Web Bluetooth Controller for an STM32 Car

A single-page web app that drives a 2WD STM32 car from a phone over Bluetooth Low Energy. No app install: open `index.html` in a browser with Web Bluetooth (Chrome on Android/desktop, or **Bluefy** on iPhone).

Firmware for the car: [stm32-projects](https://github.com/duybui1508/stm32-projects) (`learn/STM32_RC_Car`).

## Features

- Five buttons: forward, back, left, right, stop.
- **Hold to drive:** while a button is held the page resends its letter every 200 ms; releasing it sends Stop.
- **Fail-safe:** the car stops by itself if no command arrives for 0.5 s.

## Protocol

Connects to a BT05 / HM-10 style BLE UART module: service `FFE0`, characteristic `FFE1`. Each command is one letter:

| Command | Meaning |
| --- | --- |
| `F` | Forward |
| `B` | Back |
| `L` | Turn left (spin in place) |
| `R` | Turn right (spin in place) |
| `S` | Stop |

## Use

1. Power the car and open `index.html` (locally or from any HTTPS host such as GitHub Pages).
2. Tap **Kết nối Bluetooth** (Connect) and pick the BT05 module.
3. Hold a direction button to drive; release to stop.
