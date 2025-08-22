## Configuration Local MQTT
The configuration of local MQTT is only necessary for the Zendure Legacy devices: Hyper2000, Hub2000, Hub1200 and Ace1500. The newer devices SF800, SF800Pro and SF2400 do not need this, since they can communicate via zenSDK. In order to make local Mqtt work, you have to install a Mqtt broker. The most common option for this is the [Mosquitto Addon](https://www.home-assistant.io/integrations/mqtt/). But other options like for example EMQX is also possible.

## Zendure Integration Configuration
In order to start using local Mqtt, you have to (re-)configure the Zendure Integration. In the first screen you have to select "use Local MQTT", which will, after you press submit, will show a second screen.

<img width="449" height="508" alt="image" src="https://github.com/user-attachments/assets/585759e1-0f3d-4c53-afa0-88b54d0f9725" />

In the second screen you have to enter all fields in order for MQTT to work!

<img width="438" height="618" alt="image" src="https://github.com/user-attachments/assets/c58fb2f4-bc5b-4895-acae-a36adc5e6bb7" />

The following data is necessary:
* mqttserver: is the IP address of your MQTT broker. If you use Mosquitto, please do not enter: core-mosquitto!!
* mqttport: 1883 (standard-port)
* mqttuser: Username for authentication on the server
* mqttpsw: Password for authentication on the server
* Wifi SSID
* Wifi Passwort: these last to entries are necessary to reconfigure the zendure devices

## Bluetooth Integration
The home assistant bluetooth integration should be installed, and your zendure devices should be visible

![image](https://github.com/user-attachments/assets/9120d907-6378-4c23-8b2d-2088f607e79b)

In the Bluetooth configuration, all available devices are visible in the Advertisement monitor.

## Device configuration
Per device you have to select the connection type, which can be cloud or local

<img width="464" height="61" alt="image" src="https://github.com/user-attachments/assets/22d47ed4-b7f7-491d-abfa-888d55edeca4" />

Whenever you change this setting, the MQTT server of the device will be changed to the new value, and the device will reboot, so all the settings are set properly. This whole process can take upto 15 seconds, and can fail due to several causes. Once this process is ready, a notification will be added to the Home Assistant Notifications, with the result of the process. 

<img width="237" height="51" alt="image" src="https://github.com/user-attachments/assets/8b28cbee-320c-42a1-8460-0a8f3bcb358e" />

Once you open the notification, it will show in case of an error:

<img width="457" height="179" alt="image" src="https://github.com/user-attachments/assets/583f116d-0eef-4d44-bb9d-cd2057027796" />

If it fails you can use the MQTT reset button to start the process again, it might take several trys, depending on the Bluetooth connection:

<img width="469" height="56" alt="image" src="https://github.com/user-attachments/assets/1278befb-8989-4f56-944c-085de8f85edf" />

And if it is succesful show this:

<img width="458" height="168" alt="image" src="https://github.com/user-attachments/assets/7c9b5bc3-2936-4d04-9db7-9faaf65bb4b3" />

## Zendure App
Once you are using local MQTT, the integration relays the messages to the cloud if a request from the App comes in. This should enable the possibility to use the app for changing settings and even firmware updates. Allthough I personally use bluetooth for that. 




