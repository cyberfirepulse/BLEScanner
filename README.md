<img src="media/icon.png" width="84" alt="BLE Scanner">

# BLE Scanner

**Nederlands** · [English](README.en.md)　 | 　**CyberFirePulse**　 · 　Windows x64　 · 　v12.1.1

[![Download BLE Scanner EXE](media/exe.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_Setup.exe) [![Download BLE Scanner MSI](media/msi.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_Setup.msi)

[SHA-256 EXE](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_SHA256.txt) · [SHA-256 MSI](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.1.1/BLEScanner_12.1.1_MSI_SHA256.txt) · [Nieuwste versie](https://github.com/cyberfirepulse/BLEScanner/releases/latest) · [Versiegeschiedenis](https://github.com/cyberfirepulse/BLEScanner/releases)

Volg draadloze sensoren van radiosignaal tot meetwaarde. Bekijk BLE-advertenties, decodeer directe LoRa-berichten en vergelijk ze met sensorwaarden uit MQTT of The Things Network. Geschikt voor een IoT-practicum en voor het testen van eigen apparatuur.

**Eerst proberen zonder dongle?** Open **Live dashboard → Onderwijs → Speel lesvoorbeeld**. Selecteer in MQTT Explorer `les/weer/buiten`. Dubbelklik op een bericht om de volledige inhoud te bekijken. Open **Apparaten & tijdlijn** voor de grafiek.

![Temperatuurverloop van de lesdemo met de bijbehorende berichten](media/dashboard.png)

*Voorbeeldmetingen in de tijdlijn. Kies een ander numeriek veld om bijvoorbeeld de batterijspanning te vergelijken.*

## Wat wil je onderzoeken?

| Vraag | Open | Wat je nodig hebt |
|---|---|---|
| Welke apparaten zenden in de buurt uit? | Start BLE | Bluetooth-adapter. Je ziet onder meer naam, signaalsterkte en herkenningsbron. Wisselende adressen beperken de herkenning. |
| Wanneer zendt een sensor uit? | LoRa & IoT → Spectrum & waterval | RTL-SDR of HackRF One voor de gekozen frequentie. Een piek alleen identificeert de zender niet. |
| Wat stuurt mijn LoRa-node? | LoRa-decoder | Directe LoRa met ondersteunde pakketinstellingen. Controleer CRC, tekst en hex. |
| Hoe verandert een meting? | MQTT Explorer → Apparaten & tijdlijn | Toegang tot je eigen broker of TTN EU1. Voor MQTT heb je geen dongle nodig. |
| Wat meldt een weerstation of bandensensor? | Weerstations of TPMS | RTL-SDR en een door rtl_433 ondersteunde sensor. |

## Twee LoRa-kanalen naast elkaar

1. Kies **Hardwarebeheer → RTL 0 → LoRa-decoder**, vul bijvoorbeeld **866 MHz** in en klik op **Taak openen → Start LoRa**.
2. Herhaal dit met **RTL 1** op **868,1 MHz**. Gebruik de werkelijke frequenties van je zenders.
3. Vergelijk de berichten in het live dashboard. Stop één venster om alleen die ontvanger vrij te geven.

![Drie LoRa-berichten uit de ingebouwde opname met CRC OK](media/lora.png)

*De ingebouwde opname levert drie keer ‘Hallo 866 MHz!’ met tien seconden tussenruimte. Probeer dit via LoRa-decoder → Testbericht.*

## Practicum · LoRa Bee met GPS

[Volg het practicum met voorbeeldbericht](GPS.nl.md) en bekijk welke gegevens de tracker al doorgeeft. De scanner toont coördinaten en tijdreeksen. Een ingebouwde routekaart ontbreekt.

## Installatie

Kies de EXE voor je eigen Windows-account of de MSI voor installatie door een beheerder. Installeer één variant. De volledige installatie bevat de SDR-bibliotheken en hulpmiddelen. SDRangel is niet nodig. Test de ontvanger via **Hardwarebeheer → Ontvangsttest** voordat je de USB-driver wijzigt.

De proefperiode duurt 14 dagen. Metingen opslaan vereist een actieve Licenty-licentie. Versie 12.1.1 staat naast 12.1.0. Bij een SSL-fout in een oude updater download je de nieuwe versie via je browser. Stop als de browser een certificaatwaarschuwing geeft. De installers zijn ondertekend met een eigen CyberFirePulse-certificaat dat Windows niet automatisch vertrouwt.

## Updates en ondersteuning

Kies **Help → Controleren op updates** voor een nieuwe versie. Vermeld bij vragen de appversie, Windows-versie en exacte foutmelding. Verwijder eerst privégegevens.

<img src="media/cfp.png" width="30" alt="CyberFirePulse">　[cyberfirepulse@gmail.com](mailto:cyberfirepulse@gmail.com) · [Code Signing Manager](https://github.com/cyberfirepulse/CodeSigningManager)

© CyberFirePulse · Gesloten software. Deze repository bevat installatiebestanden en documentatie. Voor onderdelen van derden gelden hun eigen licenties.
