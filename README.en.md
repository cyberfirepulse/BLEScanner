<img src="media/icon.png" width="84" alt="BLE Scanner">

# BLE Scanner

[Nederlands](README.md) · **English**　 | 　**CyberFirePulse**　 · 　Windows x64　 · 　v12.3.0

[![Download BLE Scanner EXE](media/exe.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_Setup.exe) [![Download BLE Scanner MSI](media/msi.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_Setup.msi)

[SHA-256 EXE](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_SHA256.txt) · [SHA-256 MSI](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_MSI_SHA256.txt) · [Latest release](https://github.com/cyberfirepulse/BLEScanner/releases/latest) · [Release history](https://github.com/cyberfirepulse/BLEScanner/releases)

Follow a wireless sensor from radio activity to a measured value. Inspect BLE advertisements, decode direct LoRa packets and compare readings from MQTT or The Things Network. Use the scanner for IoT labs or to test your own devices.

## New in 12.3 · LoRaWAN

Follow a sensor as it switches channels. Open **LoRa & IoT → LoRa-decoder → Start LoRa**, then **LoRaWAN → Alle uplinks**. Compare DevAddr, frame counter, FPort and time between messages. Switch to **Per apparaat** for the latest uplink per address.

![LoRaWAN overview with simulated radio and TTN uplinks](media/LoRaWAN123.png)

*Simulated devices. One reports no GPS fix and one has only been heard over the radio.*

For your own TTN application, select **TTN verbinden…** and connect with read-only credentials. Select an uplink with coordinates and click **GPS & Tracking**. Double-click a row to inspect the message. [Set up a tracker](GPS.en.md)

Radio identification is tentative. The scanner reads the low 16 bits of FCnt and does not verify the MIC. Encrypted GPS data requires application access. The scanner uses TTN decoded payloads and can also read JSON or a single 11-byte Cayenne LPP GPS record from TTN application bytes.

## GPS & Tracking

Follow several test nodes on one map. Open **GPS & Tracking → Lesroute** to compare two simulated teams without a radio or broker. Select a tracker and click **Volg** to keep it centred. Zoom with the mouse wheel or drag to explore.

![Two simulated teams on the live GPS map with speed, altitude, satellite count and battery voltage](media/map122.png)

*Simulated routes. Map © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The local grid works offline. Enabling the map shares the viewed area with the tile service.*

[Try the GPS lab](GPS.en.md) · [Download the sample CSV](https://raw.githubusercontent.com/cyberfirepulse/BLEScanner/main/examples/Lesroute-Bee.csv)

## Sensor dashboard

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

## Replay a route

Open **GPS & Tracking → Open CSV** and select the bundled **Lesroute-Bee.csv**. Click **Afspelen**, choose 1× to 10× or double-click a row to inspect that moment. Click **Live** to resume following new messages.

![Offline replay paused just after Team A lost its GPS fix](media/history123.png)

*Find the row marked “Geen”. The route breaks when the fix is lost. The scanner estimates distance between consecutive valid positions using reception order.*

Connect your own node over direct LoRa with a UTF-8 JSON payload, MQTT or decoded TTN EU1 uplinks. Assign each transmitter a unique ID. Available fields depend on the firmware. [See the example payload and connection steps](GPS.en.md).

The in-memory history holds up to 4,000 messages per tracker for up to 100 trackers. Export before closing the scanner. GPX and KML store route segments. CSV includes measurements and can be reopened. Export requires an active licence.

## Installation

Choose the EXE for your Windows account or the MSI for administrator deployment. Install one edition. The full installation includes SDR libraries and utilities. SDRangel is optional. Run **Hardwarebeheer → Ontvangsttest** before changing a USB driver.

The trial lasts 14 days. Saving measurements requires an active Licenty licence. Version 12.3.0 installs alongside 12.2.0. If an older updater encounters an SSL error, use the browser download. Stop if your browser shows a certificate warning. Windows does not automatically trust the self-signed CyberFirePulse certificate on the installers.

## Updates and support

Open **Help → Controleren op updates** to check for a new release. For support, include the app version, Windows version and exact error. Remove private data first.

<img src="media/cfp.png" width="30" alt="CyberFirePulse">　[cyberfirepulse@gmail.com](mailto:cyberfirepulse@gmail.com) · [Code Signing Manager](https://github.com/cyberfirepulse/CodeSigningManager/blob/main/README.en.md)

© CyberFirePulse · Proprietary application. This repository distributes installers and documentation. Third-party components retain their own licences.
