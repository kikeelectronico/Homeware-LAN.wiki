In order to works, you need to use a Raspberry Pi and a hardware device like an ESP8266 or similar. Follow this steps:

1. Clone this repository on your Raspberry Pi. Clone it inside the ```pi``` user directory.
2. Run:
```
cd Homeware-LAN
```
```
sudo sh bash/install.sh
```
```
sudo systemctl start homeware
```
```
sudo systemctl start homewareMQTT
```
2. Open a web browser and go to your Raspberry Pi IP follow by ```:5001```. For example ```192.168.1.150:5001```.
3. Follow the assistant instructions that appear on the web browser.
4. Use the example at ESP8266example to connect to Homeware using an ESP8266. It is a simple MQTT.