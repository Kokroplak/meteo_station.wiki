### **Vítejte v dokumentaci k meteo stanice pomocí mikročipu ESP8266.**

Moje meteo stanice s přístupem na internet s pomocí mikročipu ESP8266 s použitím Homie a frameworku PLATFORMIO.
Pro svůj projekt jsem si vybral visual studio code pro napsání kódu. Pro MQTT jsem si vybral mosquitto.


**Konfigurátor:**
http://marvinroger.github.io/homie-esp8266/

**Zdroje:**
https://github.com/marvinroger/homie-esp8266
https://platformio.org/
https://learn.adafruit.com/wifi-weather-station-with-tft-display/overview

pio run -t upload -> upload na esp

pio run -t uploadfs -> upload konfigurační stránku

pio device monitor -> monitoruje ve VS code terminálu

mosquitto_pub -t homie/18fe34d8a419/switch/on/set -m "false" -> vypne ledku (true zapne)

mosquitto_sub -t "#" -v -> vypíše mqtt

sudo apt install mosquitto

sudo apt install mosquitto clients -> sub a pub

mosquitto_sub -h test.mosquitto.org -t esp/temperature -v (-v ukazuje cestu)

mosquitto_pub -h test.mosquitto.org -t esp/temperature -m něco