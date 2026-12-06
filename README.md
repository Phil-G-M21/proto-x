# PROTO X

A handheld, multi-protocol RF and security research tool built on the ESP32-S3. PROTO X brings WiFi, Bluetooth/BLE, sub-GHz, NRF24, IR and NFC work into one battery-powered device with a 1.9 inch display and a phone-based companion panel for settings, captures and over-the-air updates.

Built as an independent hardware and firmware project. Inspired by the open-source work of Bruce (pr3y) and the ESP32 Marauder (justcallmekoko).

## Photos

![PROTO X capturing a WPA handshake](images/handshake-capture.jpg)

![Bare PROTO X PCBs](images/pcb-boards.jpg)

![PROTO X running the NRF24 scanner, next to the base board](images/device-nrf-scanner.jpg)

## What it does

- WiFi: network scan, handshake capture (WPA/WPA2, EAPOL and PMKID), client-targeted deauth, evil-twin captive portal
- Bluetooth / BLE: scan, GATT explorer, device tracking, advertising spam
- NRF24: 2.4 GHz scanner, spectrum view, and a multi-protocol jammer (ProtoKill)
- Sub-GHz: CC1101 capture and replay
- IR: transmit and a universal TV/AC/projector off tool
- NFC: PN532 tag reading and type identification
- Companion web panel: served by the device over its own WiFi AP, for settings, downloading captures (.cap/.pcap/.hc22000) and flashing firmware over the air

## Hardware

- ESP32-S3-WROOM-1 N16R8 (16 MB flash, 8 MB PSRAM)
- 1.9 inch ST7789 SPI display, 170x320
- NRF24L01+ PA/LNA (2.4 GHz)
- CC1101 (sub-GHz)
- PN532 (NFC/RFID)
- IR transmitter and receiver
- 6 tactile buttons
- TP4056 charging, single-cell LiPo

Custom two-board PCB design, built on the Bruce Smoochiee reference layout.

The PCB gerber fabrication files are in `hardware/` (top and base boards), ready to send to a board house.

## Building

Built with the Arduino IDE and the ESP32 Arduino core.

Board settings:
- Board: ESP32S3 Dev Module
- Flash Size: 16 MB
- PSRAM: OPI PSRAM
- Partition Scheme: an OTA-capable scheme with two app slots (needed for over-the-air updates)

Libraries used:
- RF24 (NRF24L01)
- NimBLE-Arduino (BLE)
- IRremoteESP8266 (IR)
- Adafruit PN532 (NFC)
- Adafruit ST7789 and GFX (display)
- ELECHOUSE CC1101 (sub-GHz)

Flash once over USB. After that you can update over the air from the companion panel.

## Companion panel

Open Settings, then Companion on the device. It starts a WiFi access point. Join it from your phone, open the address shown on screen, and you get a dark control panel for device settings, capture downloads and firmware updates. No app install.

## Credits

- QR code generation: [Project Nayuki QR Code generator library](https://www.nayuki.io/page/qr-code-generator-library) (MIT License), included in `qrcodegen.c` / `qrcodegen.h`
- Inspiration and reference: [Bruce](https://github.com/pr3y/Bruce), [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder)

## Legal and ethical use

PROTO X is for security education and for testing on networks and devices you own or are explicitly authorized to test. Transmitting on licensed bands, jamming, deauthenticating networks you do not own, and intercepting traffic you are not authorized to access are illegal in most countries. You are responsible for how you use this. Use it to learn and to test your own systems, nothing else.

## License

Released under the MIT License. See LICENSE. The bundled qrcodegen files are MIT, Copyright Project Nayuki.

## Author

Built by Philimon Gyamerah Afriyie Jr. as part of an ongoing engineering journey.
