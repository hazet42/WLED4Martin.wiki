# Wiring Controller and Everything.
## Setup

General wiring information (from [WLED-Project](https://kno.wled.ge/basics/compatible-controllers/):

![Wiring Diagram from WLED project](https://kno.wled.ge/assets/images/content/pic11.jpg)


More Detailed (also from [WLED-Project](https://kno.wled.ge/basics/getting-started/#quick-start-guide)

![Wiring Diagram](https://github.com/Aircoookie/WLED-Docs/assets/59397047/ae32d2c0-ec2d-450d-90e8-4258c349ca3f)


### ESP32
* Other than ESP8266 the used output pins on an ESP32 do not matter. The WLED manual suggests to use IO16 or G16 or 16.

![ESP connection](https://github.com/hazet42/WLED4Martin/blob/888c9a355f6885dde15335cdbf1ed03ddd04b048/images/ESP32.png)

### Level Shifter

Used Level Shifter is a [TXS0108E](https://www.az-delivery.de/products/logiklevel-wandler-3-3v-5v).
* [Datasheet](https://cdn.shopify.com/s/files/1/1509/1638/files/TXS0108_Logiklevel_Converter_Datenblatt_AZ-Delivery_Vertriebs_GmbH.pdf?v=1608239085)
* Connection: 

![Wiring Level Shifter](https://github.com/hazet42/WLED4Martin/blob/ce2b215ba542548c4fd5ea46d93039bda0db3bd5/images/Level-Shifter.jpg)

## Kabelquerschnitte
Relevant bezüglich Spannungsabfall (Länge des Kabels) und thermischer Entwicklung (Querschnitt). Berechnungstools:
* [WLED-Calculator](https://wled-calculator.github.io): berechnet auf Basis Chip und Zahl LEDs und Kabellänge
* [Isolicht](https://www.isolicht.com/led-kabellaenge-querschnitt): Nachschlagetabellen zu Kabelquerschnitt und -länge

## Wiring for WS2815
The WS2815 has a redundant data line. According to the [information here](https://wled.discourse.group/t/wiring-of-ws2815-question/5626/3), the redundant data line is connected to GND at the first LED, all other LEDs are connected via DI-DO and BI-BO. Only one data line is therefore required from the controller to the LED strip.