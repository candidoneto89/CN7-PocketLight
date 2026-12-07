![CN7 PocketLight](3D/renders/cover.png)

# CN7 PocketLight

A portable RGBW LED light for photography, with built-in LiPo battery support and Bluetooth LE control through my personal Android app, **CN7 Hub**.

This repository holds the ESP32-C6 firmware. It identifies itself to the app as device type `0x03`.

## Features

- Color, brightness and on/off control from the app
- 10 effects on a 6×5 matrix: solid, breathe, twinkle, wave, color cycle, rainbow, fire, rain, plasma and heart
- Adjustable animation speed (0.25x to 4x)
- Battery level, voltage and charging state, read from a MAX17048 fuel gauge
- Low-battery protection: brightness is limited below 3.45 V and the LEDs turn off below 3.20 V
- Remembers the last color, brightness, effect and speed
- LED current limit of 600 mA

## Hardware

| Part | Details |
|---|---|
| MCU | ESP32-C6-MINI-1-N4 |
| LEDs | 30× SK6812 RGBW (GRBW order), 6×5 matrix, data on IO8 |
| Fuel gauge | MAX17048 on I2C (SDA = IO19, SCL = IO18) |
| Power | LiPo cell, USB charging, boost converter for the LEDs |

## Connecting

The firmware doesn't use Bluetooth pairing. If Android shows `Device refused` or fails with GATT error 133, remove the saved "CN7 PocketLight" pairing in the phone's Bluetooth settings and connect only through the app.

## Notes

- The battery only charges while the power switch (SW1) is on.
- Turning the light off in the app doesn't cut power. The MCU, boost converter and LEDs still draw current, so use the switch for storage.
- The MAX17048 is powered by the battery, so it needs a connected cell and the switch on to report a reading.

## Project layout

| File | Purpose |
|---|---|
| `Protocol` | CN7 protocol bytes (no BLE or Arduino dependency) |
| `BleTransport` | NimBLE advertising and the RX, TX and INFO characteristics |
| `LampController` | LED matrix and effects |
| `BatteryMonitor` | MAX17048 readings and protection |
| `StateStore` | Last state saved in NVS |
| `main.cpp` | Wiring and command dispatch |
