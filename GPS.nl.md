[BLE Scanner](README.md) · [English](GPS.en.md)

# LoRa Bee · GPS practicum

Controleer in de firmware of de studentnode directe LoRa-pakketten uitzendt of zich aanmeldt bij een LoRaWAN-netwerk. De GPS-ontvanger moet een fix hebben en de firmware moet de coördinaten meesturen. Werk met een testapparaat en fictieve locaties. Houd sleutels en actuele locaties buiten screenshots.

## Start zonder hardware

Open **GPS & Tracking → Open CSV** en kies [Lesroute-Bee.csv](examples/Lesroute-Bee.csv) uit de installatiemap. Speel de 61 gesimuleerde berichten af op 5×. Bij welk framenummer ontbreekt de GPS-fix? Kies **Lesroute** om twee teams te vergelijken. De online kaart is optioneel.

![Routehistorie met een onderbreking in de GPS-ontvangst](media/history123.png)

## Volg je eigen node

Open na het verbinden **GPS & Tracking**, selecteer je apparaat en klik op **Volg**. Gebruik voor directe LoRa een unieke id per zender. Bij TTN identificeren de applicatie-ID en apparaat-ID samen de tracker.

## LoRaWAN via The Things Network EU1

1. Open het apparaat in de TTN Console. Controleer of een uplink verschijnt bij **Live data**. Zie je alleen ruwe bytes? Stel de uplink-payloadformatter in die bij de firmware hoort.
2. Open **Live dashboard → MQTT / TTN verbinden**. Kies **TTN • EU1**, TLS en poort **8883**. Vul de applicatie-ID en een sleutel in met alleen leesrecht op applicatieverkeer. De scanner abonneert zich op `v3/<app-id>@ttn/devices/+/up`.
3. Klik **Verbinden**. Selecteer in **MQTT Explorer** het **up**-topic van de tracker. Dubbelklik op het laatste bericht en open **JSON → uplink_message → decoded_payload**.
4. Selecteer bij **Apparaten & tijdlijn** het apparaat en een numerieke waarde zoals de batterijspanning. Vergelijk opeenvolgende frametellers en tijdstippen. Een herhaald bericht bewijst geen nieuwe positie.

![Gesimuleerd TTN-bericht met GPS-coördinaten](media/gps.png)

Voorbeeld van de uitgepakte gegevens. De veldnamen hangen af van je firmware en formatter.

```json
{"latitude":52.0002,"longitude":5.0,"fix":true,"battery_V":3.91}
```

### Koppel een uplink aan een radioframe

Dubbelklik in **LoRaWAN → Alle uplinks** op een mogelijke overeenkomst. Vergelijk DevAddr, FCnt modulo 65536 en FPort. De ontvangsttijden mogen maximaal 30 seconden verschillen en bekende frequenties minder dan 40 kHz. Na een nieuwe sessie kan het adres veranderen. Voor de kaart volstaat TTN.

## Directe LoRa

Kies **Hardwarebeheer → LoRa-decoder**, stel de zendfrequentie in en klik op **Taak openen → Start LoRa**. Neem SF en bandbreedte over van de zender of probeer Auto. Laat de eigen node het JSON-voorbeeld als UTF-8 verzenden. Lees tekst en CRC in de decoder. Bij een binair formaat heb je een bijpassende decoder nodig. Gebruik voor LoRaWAN de geautoriseerde netwerkkoppeling hierboven.

**Opdracht** · Verstuur drie testpunten. Verander de breedtegraad van 52.0000 naar 52.0001 en 52.0002. Welke velden laten zien dat de pakketten nieuw zijn? Wat gebeurt er als fix onwaar is?

[TTN MQTT](https://www.thethingsindustries.com/docs/integrations/other-integrations/mqtt/) · [TTN uplink formatter](https://www.thethingsindustries.com/docs/integrations/payload-formatters/javascript/uplink/)
