# zephyrus-green
***A real-time RTL-SDR based ferry monitor***

Real-time ferry traffic will be monitored by detecting ADS-B transponder packets. Ferry docking information will be announced using a speaker whose volume can be controlled using hand gestures. Ferry locations will be visualised in a map-based software.

## Team Members
### Travis Graham
Travis will be responsible for developing and integrating the speaker node. This includes ensuring that the speaker accurately announces relevant traffic information such as flight codes and statuses, with clear audio. Travis will also integrate gesture-based volume control using data from the ultrasonic sensor. Additionally, he will assist in implementing system-wide MQTT communication and ensure that speaker announcements remain synchronised with the dashboard.

### Mitchell Boyne
Mitchell will establish an MQTT connection between the Antenna, Speaker and Base nodes as well as the PC and will be responsible for applying a machine learning model to detect gestures with the ultrasonic ranger. The model will be trained so that it is able to detect and differentiate between two unique gestures, one for increasing the volume of the speaker and the other for decreasing the volume of the speaker. The model will also recognise when there is no movement, so if an object was placed close to the ranger, it will not get picked up as a gesture. The relevant command ('Volume Up' or 'Volume Down') will be sent to the MQTT server by the esp32.

### Elliot Bailey
Elliot will be responsible for receiving and parsing packets sent by ADS-B transponders. The RTL2832U module will be used to receive packets which will be parsed by a Nucleo L496ZG development board. Information will be forwarded to the base node over UART. Elliot will also be implementing the PC visualisation software to graphically display plane locations on a map.