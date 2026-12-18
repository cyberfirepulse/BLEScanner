<img src="media/icon.png" width="84" alt="BLE Scanner">

# BLE Scanner

**Nederlands** · [English](README.en.md)　 | 　**CyberFirePulse**　 · 　Windows x64　 · 　v12.3.0

[![Download BLE Scanner EXE](media/exe.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_Setup.exe) [![Download BLE Scanner MSI](media/msi.svg)](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_Setup.msi)

[SHA-256 EXE](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_SHA256.txt) · [SHA-256 MSI](https://github.com/cyberfirepulse/BLEScanner/releases/download/v12.3.0/BLEScanner_12.3.0_MSI_SHA256.txt) · [Nieuwste versie](https://github.com/cyberfirepulse/BLEScanner/releases/latest) · [Versiegeschiedenis](https://github.com/cyberfirepulse/BLEScanner/releases)

Volg draadloze sensoren van radiosignaal tot meetwaarde. Bekijk BLE-advertenties, decodeer directe LoRa-berichten en vergelijk ze met sensorwaarden uit MQTT of The Things Network. Geschikt voor een IoT-practicum en voor het testen van eigen apparatuur.

## Nieuw in 12.3 · LoRaWAN

Volg een sensor die tussen kanalen wisselt. Open **LoRa & IoT → LoRa-decoder → Start LoRa** en kies **LoRaWAN → Alle uplinks**. Vergelijk DevAddr, frameteller, FPort en de tijd tussen berichten. Kies **Per apparaat** voor de laatste uplink per adres.

![LoRaWAN-overzicht met gesimuleerde radio- en TTN-berichten](media/LoRaWAN123.png)

*Gesimuleerde apparaten. Eén tracker heeft geen GPS-fix en van één apparaat is alleen het radiosignaal ontvangen.*

Kies **TTN verbinden…** en verbind je eigen TTN-applicatie met een leessleutel. Selecteer een uplink met coördinaten en klik op **GPS & Tracking**. Dubbelklik op een regel om de inhoud te bekijken. [Een tracker instellen](GPS.nl.md)

Radioherkenning is een aanwijzing. De scanner leest de laagste 16 bits van FCnt en controleert de MIC niet. Voor versleutelde GPS-data heb je toegang tot de applicatie nodig. De scanner leest uitgepakte TTN-gegevens en herkent ook JSON of één Cayenne LPP GPS-veld van 11 bytes in de applicatiebytes van TTN.

## GPS & Tracking

Volg meerdere testnodes op één kaart. Open **GPS & Tracking → Lesroute** om zonder ontvanger of broker twee fictieve teams te vergelijken. Kies een tracker en klik op **Volg** om deze in beeld te houden. Zoom met het muiswiel of sleep de kaart.

![Twee fictieve teams op de live GPS-kaart met snelheid, hoogte, satellieten en batterijspanning](media/map122.png)

*Gesimuleerde routes. Kaart © [OpenStreetMap-bijdragers](https://www.openstreetmap.org/copyright). Het lokale raster werkt offline. Bij inschakeling van de kaart deelt de scanner het bekeken gebied met de kaartdienst.*

[Volg het GPS-practicum](GPS.nl.md) · [Download de lesroute in CSV](https://raw.githubusercontent.com/cyberfirepulse/BLEScanner/main/examples/Lesroute-Bee.csv)

## Sensordashboard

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

## Een route terugspelen

Kies **GPS & Tracking → Open CSV** en open de meegeleverde **Lesroute-Bee.csv**. Klik op **Afspelen**, kies 1× tot 10× of dubbelklik op een tabelrij om een tijdstip te bekijken. Met **Live** volg je weer nieuwe berichten.

![Terugspelen op het lokale raster, kort nadat Team A de GPS-fix verloor](media/history123.png)

*Zoek de rij met “Geen”. Bij verlies van de GPS-fix onderbreekt de scanner de route. De afstand is een schatting tussen opeenvolgende geldige posities in volgorde van ontvangst.*

Sluit je eigen node aan via directe LoRa met UTF-8-JSON, MQTT of uitgepakte TTN EU1-uplinks. Geef elke zender een unieke ID. De beschikbare velden hangen af van de firmware. [Bekijk het voorbeeldbericht en de verbindingsstappen](GPS.nl.md).

De historie blijft in het geheugen, met maximaal 4.000 berichten per tracker voor 100 trackers. Exporteer vóór afsluiten. GPX en KML bewaren routesegmenten. CSV bevat ook de meetwaarden en kan opnieuw worden geopend. Export vereist een actieve licentie.

## Installatie

Kies de EXE voor je eigen Windows-account of de MSI voor installatie door een beheerder. Installeer één variant. De volledige installatie bevat de SDR-bibliotheken en hulpmiddelen. SDRangel is niet nodig. Test de ontvanger via **Hardwarebeheer → Ontvangsttest** voordat je de USB-driver wijzigt.

De proefperiode duurt 14 dagen. Metingen opslaan vereist een actieve Licenty-licentie. Versie 12.3.0 staat naast 12.2.0. Bij een SSL-fout in een oude updater download je de nieuwe versie via je browser. Stop als de browser een certificaatwaarschuwing geeft. De installers zijn ondertekend met een eigen CyberFirePulse-certificaat dat Windows niet automatisch vertrouwt.

## Updates en ondersteuning

Kies **Help → Controleren op updates** voor een nieuwe versie. Vermeld bij vragen de appversie, Windows-versie en exacte foutmelding. Verwijder eerst privégegevens.

<img src="media/cfp.png" width="30" alt="CyberFirePulse">　[cyberfirepulse@gmail.com](mailto:cyberfirepulse@gmail.com) · [Code Signing Manager](https://github.com/cyberfirepulse/CodeSigningManager)

© CyberFirePulse · Gesloten software. Deze repository bevat installatiebestanden en documentatie. Voor onderdelen van derden gelden hun eigen licenties.
