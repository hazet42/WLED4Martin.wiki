# WLED Doku
Siehe [Original Doku WLED-Projekt](https://kno.wled.ge/)


# Gesamtkonzept
* LED Strips mit WS2812B Chip (5V) oder besser Ws2815 (12V - weniger häufige Stromeinspeisung als 5V, höhere Ausfallsicherheit).
    - Übersicht der Chips [hier](https://www.zedfy.shop/unterschied-adressierbarer-leds-wie-ws2812b-sk6812-neopixel-und-mehr).
    - Kabelquerschnitte: https://wled-calculator.github.io
    - Auswahl geeigneter LED-Strips: [hier](UebersichtLEDStrips)
*  Ansteuerung über ESP32 mit [WLED Bibliothek](https://kno.wled.ge). 
    - max. Anzahl individuell ansteuerbarer logischer LEDs [bei ESP-32 mit 4 output strips bei perfekter performance sind 512 LEDs/pin (total of 2048 LEDs). Für eine ok Performance 1000 LEDs/pin für 5 outputs.](https://kno.wled.ge/features/multi-strip/) (bei typ. 60 LEDs / m und eine Gruppe von 3 LEDs pro logischer LED sind das bei den (3*7,5m + 4*3,5m) a 60 LEDs/m mit einem IC je physischen 3 LEDs = 730 logische LEDs. Sogar eine Ansteuerung aller physischen LEDs bei 60 LEDs/m wäre mit nahezu perfekter Performance möglich, oder 120 LEDs/m mit logischer Gruppierung)

Zu klären: 
    [ ] Stromverbrauch Raspberry Pi von 1,2 W = 10,5 kWh / Jahr = 7,50 Eur pro Jahr Stromkosten durch den Betrieb (plus Verbrauch durch LED Strip)

    [ ] Anbindung an WLAN oder LAN erforderlich


    
*  Bedienkonzept?
    *  z.B. Erkennung Lichtschalter über verbautes Lichtsystem im Haus
    *  Sonstige Steuerung der RGB LED über [Apples HomeKit](https://www.myhomekit.de) / [Matter](https://matter-smarthome.de) basierte Apps / Smart Home Clients (Siri, Alexa, Apple IOS, Google Home - tbd). 