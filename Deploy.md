# Hardware Setup

1. Connect DC-DC Converter, ESP32 and Logic-Level Converter
2. Adjust DC-DC output voltage to 5V 


# Compile and Download Code to ESP32

See [Kno.wled.ge Site](https://kno.wled.ge/advanced/compiling-wled/) for instructions. 

1. Compile Source-Code in Platform.IO, select either ESP32 or ESP8266_m2 environment (according to your hardware). If the code does not built select environment in platformIO status bar (footer) manually (env:esp32_dev or env:esp8266_m2).
2. Upload to Device (Upload button in status bar). Blue LED on board should be on permanently. A "WLED-AP" network should be visible on your WIFI networks.
3. Connect to "WLED-AP" Network via Smartphone / Computer. SSID `WLED-AP`, Password `wled1234`
4. Within the Application connect to your local WiFi 


