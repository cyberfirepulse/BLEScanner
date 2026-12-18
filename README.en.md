<img src="media/icon.png" width="84" alt="BLE Scanner">

# BLE Scanner

[Nederlands](README.md) · **English**　 | 　**CyberFirePulse**　 · 　Windows x64　 · 　v12.1.1

[![Download BLE Scanner EXE](media/exe.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_Setup.exe) [![Download BLE Scanner MSI](media/msi.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_Setup.msi)

[SHA-256 EXE](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_SHA256.txt) · [SHA-256 MSI](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_MSI_SHA256.txt) · [Latest release](https://github.com/cyberfirepulse/BLEScanner/releases/latest) · [Release history](https://github.com/cyberfirepulse/BLEScanner/releases)

Follow a wireless sensor from radio activity to a measured value. Inspect BLE advertisements, decode direct LoRa packets and compare readings from MQTT or The Things Network. Use the scanner for IoT labs or to test your own devices.

**Try it without a radio.** Open **Live dashboard → Onderwijs → Speel lesvoorbeeld**. Select `les/weer/buiten` in MQTT Explorer and double-click a message to inspect the payload. Open **Apparaten & tijdlijn** for the chart. The screenshots and menu labels below use the Dutch interface.

![Sample temperature readings and the messages behind the chart](media/dashboard.png)

*The sample timeline plots temperature. Select a different numeric field to compare battery voltage or humidity.*

## What do you want to measure?

| Question | Open | What you need |
|---|---|---|
| Which devices are advertising nearby? | Start BLE | Bluetooth adapter. Inspect names, signal strength and identification clues. Rotating addresses can limit identification. |
| When does a sensor transmit? | LoRa & IoT → Spectrum & waterval | RTL-SDR or HackRF One covering the frequency. A peak alone cannot identify a device. |
| What did my LoRa node send? | LoRa-decoder | Direct LoRa with supported packet settings. Inspect CRC, text and hex. |
| How does a reading change? | MQTT Explorer → Apparaten & tijdlijn | Access to your broker or TTN EU1. No radio required for MQTT. |
| What is my weather station or tyre sensor reporting? | Weerstations or TPMS | RTL-SDR and a sensor supported by rtl_433. |

## Monitor two LoRa channels

1. Choose **Hardwarebeheer → RTL 0 → LoRa-decoder**, enter **866 MHz** as an example and click **Taak openen → Start LoRa**.
2. Repeat with **RTL 1** at **868.1 MHz**. Use the actual frequencies of your transmitters.
3. Compare messages in the live dashboard. Stop one window to release just that receiver.

![Three packets with valid CRCs from the built-in LoRa recording](media/lora.png)

*The recording contains three “Hallo 866 MHz!” messages ten seconds apart. Play it from LoRa-decoder → Testbericht.*

## Lab · LoRa Bee GPS tracker

[Follow the lab with a sample payload](GPS.en.md) to check which fields your tracker sends. The scanner shows coordinates and time series. It has no built-in route map.

## Installation

Choose the EXE for your Windows account or the MSI for administrator deployment. Install one edition. The full installation includes SDR libraries and utilities. SDRangel is optional. Run **Hardwarebeheer → Ontvangsttest** before changing a USB driver.

The trial lasts 14 days. Saving measurements requires an active Licenty licence. Version 12.1.1 installs alongside 12.1.0. If an older updater encounters an SSL error, use the browser download. Stop if your browser shows a certificate warning. Windows does not automatically trust the self-signed CyberFirePulse certificate on the installers.

## Updates and support

Open **Help → Controleren op updates** to check for a new release. For support, include the app version, Windows version and exact error. Remove private data first.

<img src="media/cfp.png" width="30" alt="CyberFirePulse">　[cyberfirepulse@gmail.com](mailto:cyberfirepulse@gmail.com) · [Code Signing Manager](https://github.com/cyberfirepulse/CodeSigningManager/blob/main/README.en.md)

© CyberFirePulse · Proprietary application. This repository distributes installers and documentation. Third-party components retain their own licences.
