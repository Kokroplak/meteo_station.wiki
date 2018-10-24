### **Vítejte v dokumentaci k meteo stanice pomocí mikročipu ESP8266.**

Moje meteo stanice s přístupem na internet s pomocí mikročipu ESP8266 s použitím frameworku Homie a PLATFORMIO.
Pro svůj projekt jsem si vybral visual studio code


**Konfigurátor:**
http://marvinroger.github.io/homie-esp8266/

**Zdroje:**
https://github.com/marvinroger/homie-esp8266
https://platformio.org/
https://learn.adafruit.com/wifi-weather-station-with-tft-display/overview

pio run -t upload -> upload na esp

pio run -t uploadfs -> upload na mqtt

pio device monitor -> monitoruje ve VS code terminálu

mosquitto_pub -t homie/18fe34d8a419/switch/on/set -m "false" -> vypne ledku (true zapne)

mosquitto_sub -t "#" -v -> vypíše mqtt

sudo apt install mosquitto

sudo apt install mosquitto clients -> sub a pub