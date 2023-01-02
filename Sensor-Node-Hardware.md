Todo: Power Supply
WEMOS D1 Mini 3,3V or 4-6V 
ESP32 DevKit V1 V4 -- 4 ... ? V

gpio0=D3 = flash if high at boot
gpio2=D4 = LED
GPIO 16 = D0 = deep sleep
NodeMCU 

https://smarthome-blogger.de/blog/esp32-projekte/esp32-vs-esp8266

Sensor Nodes

https://www.mischianti.org/2021/04/26/wemos-d1-mini-high-resolution-pinout-and-specs/

https://www.mischianti.org/wp-content/uploads/2021/04/WeMos-D1-mini-esp8266-pinout-mischianti.png

![https://www.mischianti.org/wp-content/uploads/2021/04/WeMos-D1-mini-esp8266-pinout-mischianti.png](https://www.mischianti.org/wp-content/uploads/2021/04/WeMos-D1-mini-esp8266-pinout-mischianti.png)

Detailed Spec and Schematic
https://escapequotes.net/esp8266-wemos-d1-mini-pins-and-diagram/
https://www.mischianti.org/2021/04/26/wemos-d1-mini-high-resolution-pinout-and-specs/

![https://www.wemos.cc/en/latest/_static/files/sch_d1_mini_v3.0.0.pdf](https://www.wemos.cc/en/latest/_static/files/sch_d1_mini_v3.0.0.pdf)

Don't use Pins on WEMOS D1 Mini

--> Don't use Pins are used by ESP8266 in order to drive it into the programming mode. In case those pins are used, the ESP8266 mode at startup depends on the sensor status or it requires a proper sensor design, so that the pin mode (high/low level) at start up is always properly designed. 

--> for Maker purposes it is better to use real generap purpose pin on the ESP
--> Those pins are: 
* 
* 
* 

https://wolles-elektronikkiste.de/wemos-d1-mini-boards

![https://wolles-elektronikkiste.de/wp-content/uploads/2020/08/Pinbelegung_D1_Mini.png](https://wolles-elektronikkiste.de/wp-content/uploads/2020/08/Pinbelegung_D1_Mini.png)

Do use pins on WEMOS D1 Mini

TX/RX for IR transmission and reception
