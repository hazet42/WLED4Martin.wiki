## Energiebedarf, Kabelquerschnitte
Voraussetzung: 
* Einspeisung alle 4m. 
* 5V Spannungslage ist keine Option, bleiben 12V oder 24V
* Zuleitungslängen bis zu 8m


### Notwendige Kabelquerschnitte gegen zu hohen Spannungsabfall 
Die Kabelquerschnitte sind abhängig von der Kabellänge. Die meisten Seiten sprechen von einem max. Spannungsabfall von 4-5%.

| Spannungslage | IC-Variante | LEDs / m | Leistung | Kabelquerschnitt | LED Strip Variante |
| -------- | -------- | -------- | -------- | -------- | -------- |
| 12 V | WS2815| 60 LEDs / m | [0,3W / LED](https://www.123-led.de/products/ws2815-12v-led-stripe-mit-doppelter-datenleitung?variant=42887358644470) = 72W / 4m | [4mm<sup>2</sup> (AWG11)](https://wled-calculator.github.io) | z.B. WS2815 12V RGB 60 LEDs/m (s.u.) |
| 12 V | WS2815| 30 LEDs / m | [0,3W / LED](https://www.123-led.de/products/ws2815-12v-led-stripe-mit-doppelter-datenleitung?variant=42887358644470) = 36W / 4m | [2,5mm<sup>2</sup> (AWG13)](https://wled-calculator.github.io) | z.B. WS2815 12V RGB 30 LEDs/m(s.u.) |


### Notwendige Kabelquerschnitte gegen thermische Belastung
Für die Absicherung der thermischen Belastung sehen wir separate Schmelzsicherungen vor, z.B. bei 2,5 mm<sup>2</sup> Kabeln 3A.




## LED Strips (Auswahl)

### 24 V Einzel-LEDs (60 LEDs / m)

| Type | Tech Data | Source | Kosten | Bewertung | Stromaufnahme |
| -------- | -------- | -------- | ------- | ------- | ----- |
| WS2811 24V RGB 60 LEDs/m je 6 LED adressierbar | 24V, RGB, WS2811, 60 LEDs/m (Fa. BTW) | [Amazon](https://www.amazon.de/BTF-LIGHTING-adressierbare-Traumfarbe-wasserdicht-Spannungsabfall/dp/B07X42467V/) | 5,09 / m | nur 10cm Sekt., [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 72W / 4m |
| ws2811 je 6 leds adressierbar 8mm band 108 leds/m IP 30 (China) | 24V, RGB, WS2811, 108 LEDs/m (Fa. BTW) | [AliExpress](https://de.aliexpress.com/item/1005006702886981.html?pdp_npi=4%40pre%21EUR%21€%2019%2C58%21%21€%2014%2C69%21%2120.80%2115.60%21%4021015b7d17106998792688777e2e9d%2112000038050695980%21sh%21DE%210%21&spm=a2g0o.store_pc_allItems_or_groupList.new_all_items_2007522128777.1005006702886981&gatewayAdapt=glo2deu) | 2,94 Eur / m | 5,5 cm Sekt., [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 56 W / 4m |
| RGBW 24V DC 60 LEDs/m 5m IP20 Schnitt alle 10cm (Fa. Ledkia) | 24V, RGBW, Controller zu klären!, 60 LEDs/m | [Ledkia.com](https://www.ledkia.com/de/kaufen-tiras-led-24v-dc/75820-der-led-streifen-rgbw-24v-60ledm-5m-ip20.html?utm_source=google&utm_medium=pmax&utm_campaign=DE_Técnico_Tiras_GoogleCSS_Max_Valor&gad_source=1&gclid=EAIaIQobChMIjIDs38z7hAMVRYODBx3ymAoHEAQYASABEgL3UfD_BwE) | 4,70 Eur / m | nur 10cm Sekt., [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 48W / 4m |
| FCOB RGB IC LED Strip WS2811 Addressable 720 LEDs Dream Full Color 12mm 24V (Fa. BTW) | 24V, RGB, WS2811, 720 LEDs/m | [BTF Lighting (China)](https://www.btf-lighting.com/products/fcob-rgb-ic-light-strip-ws2811-addressable-720-leds-dream-full-color-12mm-24v-high-density-flexible-fob-cob-ra90?variant=44877537116386) | 7 Eur / m | nur 5cm Sekt., [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 84W / 4m |
| FCOB RGB IC LED Strip WS2811 Addressable 720 LEDs Dream Full Color 12mm 24V (Fa. BTW) | 24V, RGB, WS2811, 720 LEDs/m | [Amazon.de](https://www.amazon.de/-/en/BTF-LIGHTING-Flexible-Waterproof-Decoration-Controller/dp/B0BN7DG2Q8/ref=sr_1_6?crid=JIUX71BJVEME&dib=eyJ2IjoiMSJ9.F-qZp7wL-zI7gG2tV7ZROWzBi_YSGDq44_9VC8NqyIJ36qrpIcivQRkPdPA--ysoT0VFD3dPTebXmu33jRrUK0rjv7Y1nEXf_fJfnZOmN18dQ9y-2sGIawQNtdUlX-hFzTjyfpgt4_ycQu6syoLTjIlRgRXZnTHyred6zZj7vQcyATF5mi2f0GR6Ij647sjvPRHCa5kxNcf7qj8wHYkF36Bm4DpnzoePim9M43PofzxWItSm_6voLyH44nqT-MIu89nPeaKheEqkpMUMGvBsLphYh84Y_EO7FQgUour638s.ukurtY8tU_UrhmojgKPkIjxUSARGPnaqNhZGjR5bBo8&dib_tag=se&keywords=Btf+lightning+24v&qid=1710689228&s=lighting&sprefix=btf+lightning+24v%2Clighting%2C232&sr=1-6) | 9,20 Eur / m | nur 5cm Sekt., [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 84W / 4m |
| FCOB COB WS2811 IC RGB Flexibel Hohe Dicht LED Streifen 5m DC24V 630LEDs/m 50IC 10mm Sekt. Weiß PCB (Fa. COB) | 24V, RGB, WS2811, 630 LEDs/m | [Amazon.de](https://www.amazon.de/Flexible-Density-630LEDs-Uniform-Included/dp/B0CD7Q4GW3/ref=sr_1_25_sspa?crid=2XV4BG2VR3VBZ&dib=eyJ2IjoiMSJ9.llnz5PqTt2hDVqtEp8w3myU_4mh4xayfCAfwVYZ7rwlOMlsctR8vNvvv-LqZRyevdW0wYLbb3RrUvsrBaMn6MZ2kpquIK_6uHIrlqJK40P8.I1TOc2LWWHN9fiklfZLTWTEIJMa6DndZ85haZcadMGo&dib_tag=se&keywords=24v%2Bws2811&qid=1710689481&s=lighting&sprefix=btf24v%2Bws2811%2Clighting%2C1509&sr=1-25-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGZfbmV4dA&th=1) | 8,00 Eur / m | 10 cm Sekt., [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 56W / 4m |



### Sonstige (nicht in meiner näheren Auswahl)

| Type | Tech Data | Source | Kosten | Bewertung | Stromaufnahme |
| -------- | -------- | -------- | ------- | ------- | ----- |
| WS2811 COB 24V     | 24V, RGB, WS2811     | [123-LED](https://www.123-led.de/products/ws2811-cob-24v?_pos=3&_sid=891c1497f&_ss=r)     | | | Stromaufnahme |
| WS2815 12V RGB 60 LEDs/m je 3 LED adressierbar | 12V, RGB, WS2815, 60 LEDs/m | [123-LED](https://www.123-led.de/products/ws2815-12v-led-stripe-mit-doppelter-datenleitung) | | | 72W / 4m |
| WS2815 12V RGB 60 LEDs/m einzeln adressierbar | 12V, RGB, WS2815, 60 LEDs/m | [Amazon](https://www.amazon.de/BTF-LIGHTING-aktualisiert-individuell-adressierbare-RGB-Dual-Signal-LED/dp/B07LG5ZT9C/) | 10,40 / m | Datenmenge kritisch?, [Leistung zu hoch](https://www.isolicht.com/led-kabellaenge-querschnitt) | 72W / 4m |
| WS2815 12V RGB 30 LEDs/m einzeln adressierbar | 12V, RGB, WS2815, 30 LEDs/m | [Amazon](https://www.amazon.de/BTF-LIGHTING-aktualisiert-individuell-adressierbare-RGB-Dual-Signal-LED/dp/B07LG5ZZX4/) | 6,40 / m | Datenmenge kritisch?, [Leistung ok](https://www.isolicht.com/led-kabellaenge-querschnitt) | 36W / 4m |



### Netzteile
Da wir die Helligkeit der LEDs über die Datenleitung und den WS28xx Chip steuern, brauchen wir nicht notwendigerweise ein dimmbares Netzteil.

Eine Auswahl dafür wäre:

* [200 W Netzteil (Reichelt)](https://www.reichelt.de/led-netzteil-199-2-w-24-v-dc-8-3-a-t-v-geprueft-ip67-glp-gpv-200-24-p247129.html?&trstct=pos_11&nbc=1), ca. 60 Eur.
* [250 W Trafo (Reichelt)](https://www.reichelt.de/led-trafo-250-w-24-v-10-4-a-slt250-24vlg-e-p349647.html?&trstct=pol_9&nbc=1), ca. 63 Eur
* [MW HLG-320H-24B LED-Trafo, 320 W, 24 V DC](https://www.reichelt.de/led-trafo-320-w-24-v-dc-1330-ma-mw-hlg-320h-24b-p124077.html?&trstct=pol_0&nbc=1), ca. 85 Eur.
* [Mean Well HLG-240H-24B LED-Treiber, LED-Trafo Konstantspannung, Konstantstrom 240 W 10 A 12 - 24 V/DC dimmbar](https://www.conrad.de/de/p/mean-well-hlg-240h-24b-led-treiber-led-trafo-konstantspannung-konstantstrom-240-w-10-a-12-24-v-dc-dimmbar-pfc-scha-1297420.html) - Conrad, ca. 66 Our
* [Mean Well HLG-240H-24A LED-Treiber, LED-Trafo Konstantspannung, Konstantstrom 240 W 10 A 24 V/DC PFC-Schaltkreis](https://www.conrad.de/de/p/mean-well-hlg-240h-24a-led-treiber-led-trafo-konstantspannung-konstantstrom-240-w-10-a-24-v-dc-pfc-schaltkreis-ueberl-1297402.html) - Conrad, ca. 66 Eur.






