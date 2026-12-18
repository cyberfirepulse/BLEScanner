[BLE Scanner](README.en.md) · [Nederlands](GPS.nl.md)

# LoRa Bee · GPS lab

First check the firmware on the student node. Does it send direct LoRa packets or join a LoRaWAN network? A GPS receiver must have a fix and the firmware must include the coordinates. Use a test device with simulated coordinates. Keep live locations and keys out of screenshots.

## Start without hardware

Open **GPS & Tracking → Open CSV** and select [Lesroute-Bee.csv](examples/Lesroute-Bee.csv) from the installation folder. Play the 61 simulated messages at 5×. Which frame lost its GPS fix? Switch to **Lesroute** to compare two teams. The online map is optional.

![Route history with a gap in GPS reception](media/history123.png)

## Track your node

Once connected, open **GPS & Tracking**, select your device and click **Volg**. Use a unique id for each direct LoRa node. For TTN, the application and device IDs identify the tracker.

## LoRaWAN via The Things Network EU1

1. Open the device in the TTN Console. Confirm an uplink appears in **Live data**. Configure the correct uplink payload formatter for your firmware if only raw bytes appear.
2. Open **Live dashboard → MQTT / TTN verbinden**. Select **TTN • EU1**, TLS, port **8883**. Enter the application ID and a key restricted to reading application traffic. The scanner subscribes to `v3/<app-id>@ttn/devices/+/up`.
3. Click **Verbinden**. In **MQTT Explorer**, select the tracker’s **up** topic. Double-click the latest message and open **JSON**. Expand **uplink_message → decoded_payload**.
4. In **Apparaten & tijdlijn**, select the device and a numeric field such as battery voltage. Compare successive frame counters and timestamps. A retained or repeated message is not proof of a new location.

![Simulated TTN message with GPS coordinates](media/gps.png)

Example decoded payload. Field names depend on your firmware and formatter.

```json
{"latitude":52.0002,"longitude":5.0,"fix":true,"battery_V":3.91}
```

### Match an uplink to a radio frame

In **LoRaWAN → Alle uplinks**, double-click a possible match. Compare DevAddr, FCnt modulo 65536 and FPort. Reception times must be within 30 seconds and known frequencies less than 40 kHz apart. A session change can change the address. TTN alone is sufficient for the map.

## Direct LoRa

Choose **Hardwarebeheer → LoRa-decoder**, set the transmitter frequency, then **Taak openen → Start LoRa**. Match SF and bandwidth or try Auto. Send the example JSON as UTF-8 from your own node. Read the text and CRC in the decoder. A binary format needs a matching decoder. For LoRaWAN use the authorised network integration above.

**Exercise** · Send three test points. Change latitude from 52.0000 to 52.0001 and 52.0002. Which fields prove the packets are new? What happens when fix is false?

[TTN MQTT](https://www.thethingsindustries.com/docs/integrations/other-integrations/mqtt/) · [TTN uplink formatter](https://www.thethingsindustries.com/docs/integrations/payload-formatters/javascript/uplink/)
