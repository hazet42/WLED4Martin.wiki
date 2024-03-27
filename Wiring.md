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

### RS485 Modul

Um die Kommunikationen über sehr lange Busleitungen zu ermöglichen wird das TTL Signal auf RS485 Kommunikation umgesetzt. Durch differentielle Pegel ist ist eine gewisse Störsicherheit gegeben.

Die Umsetzung erfolgt [über ein fertiges Modul](https://www.roboter-bausatz.de/p/max485-modul-rs-485-ttl-auf-rs485-modul?sPartner=8&gad_source=1&gclid=CjwKCAjw7-SvBhB6EiwAwYdCATe9A5sHaNtutTBIAF5_YSjdx96V0Rw9hacYp5N99uWhZIm-d9jWlRoCjfQQAvD_BwE) auf Basis des MAX485 Chipsatzes (Datenblatt [zum Beispiel hier](https://ecksteinimg.de/Datasheet/CP12006.zip)).

Nahe am ESP32 sitzt das eine Modul, nahe an der LED das zweite. Die Module können je nach Beschaltung als Treiber (TTL auf RS485) oder als Receiver (RS485 auf TTL) verwendet werden. 

Die Beschaltung des Treiber- / Sendermoduls (TTL auf RS485) ist wie folgt:

| Pin | Funktion | Beschaltung |
| --- | -------- | ----------- |
| VCC | Positive Supply 4.74V < Vcc < 5.25 V | 5V |
| GND | Ground | GND |
| DI  | Driver Input. A low on DI forces output Y low and output Z high. Similarly, a high on DI forces output Y high and output Z low. | Daten von ESP32 (nach Levelshifter) Data Out |
| DE  | Driver Output Enable. The driver outputs, Y and Z, are enabled by bringing DE high. They are high impedance when DE is low. If the driver outputs are enabled, the parts function as line drivers. While they are high impedance, they function as line receivers if –R—E– is low. | 5V |
| RE | Receiver Output Enable. RO is enabled when –R—E– is low; RO is high impedance when –R—E– is high. | 5V |
| A | Noninverting Receiver Input and Noninverting Driver Output | Pol 1 für Datenübertragung lange Strecke |
| B | Inverting Receiver Input and Inverting Driver Output | Pol 2 für Datenübertragung lange Strecke | 
| RO | Receiver Output: If A > B by 200mV, RO will be high; If A < B by 200mV, RO will be low. | nc | 


Die Beschaltung des Receivermoduls (RS485 auf TTL) ist wie folgt:

| Pin | Funktion | Beschaltung |
| --- | -------- | ----------- |
| VCC | Positive Supply 4.74V < Vcc < 5.25 V | 5V |
| GND | Ground | GND |
| DI  | Driver Input. A low on DI forces output Y low and output Z high. Similarly, a high on DI forces output Y high and output Z low. | nc |
| DE  | Driver Output Enable. The driver outputs, Y and Z, are enabled by bringing DE high. They are high impedance when DE is low. If the driver outputs are enabled, the parts function as line drivers. While they are high impedance, they function as line receivers if –R—E– is low. | GND |
| RE | Receiver Output Enable. RO is enabled when –R—E– is low; RO is high impedance when –R—E– is high. | GND |
| A | Noninverting Receiver Input and Noninverting Driver Output | Pol 1 für Datenübertragung lange Strecke |
| B | Inverting Receiver Input and Inverting Driver Output | Pol 2 für Datenübertragung lange Strecke | 
| RO | Receiver Output: If A > B by 200mV, RO will be high; If A < B by 200mV, RO will be low. | Output Data an LED | 


Wiring:

![Wiring Scetch MAX485 Boards](https://github.com/hazet42/WLED4Martin/blob/3358079f7b2d60f2d15c59e85d12bb8270fa6242/images/Wiring_MAX485.png)


Testaufbau:

![Testaufbau auf Breadboard](https://github.com/hazet42/WLED4Martin/blob/950bf4f98f3b03220a4872c3797fb78a5dbc3d82/images/MAX485-Testaufbau.png)


Um Platz zu sparen kann die auf den Modulen verwendeten Klemmen aufgelötet werden. Die Beschaltung erfolgt dann rein über die Stiftleisten. 



## Kabelquerschnitte
Relevant bezüglich Spannungsabfall (Länge des Kabels) und thermischer Entwicklung (Querschnitt). Berechnungstools:
* [WLED-Calculator](https://wled-calculator.github.io): berechnet auf Basis Chip und Zahl LEDs und Kabellänge
* [Isolicht](https://www.isolicht.com/led-kabellaenge-querschnitt): Nachschlagetabellen zu Kabelquerschnitt und -länge


## Absicherung
Absicherung durch Schmelzsicherung je Einspeisepunkt:
* Sicherungshalter 

## Wiring for WS2815
The WS2815 has a redundant data line. According to the [information here](https://wled.discourse.group/t/wiring-of-ws2815-question/5626/3), the redundant data line is connected to GND at the first LED, all other LEDs are connected via DI-DO and BI-BO. Only one data line is therefore required from the controller to the LED strip.