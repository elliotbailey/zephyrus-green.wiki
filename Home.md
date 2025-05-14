# zephyrus-green
***A real-time RTL-SDR based traffic monitor for Brisbane Airport***

Real-time traffic at Brisbane Airport will be monitored by detecting ADS-B transponder packets from nearby planes. Traffic information will be announced using a speaker which can be controlled using hand gestures. Plane locations will be visualised in a map-based software.

## Team Members
### Travis Graham
Travis will be responsible for developing and integrating the speaker node. This includes ensuring that the speaker accurately announces relevant traffic information such as flight codes and statuses, with clear audio. Travis will also integrate gesture-based volume control using data from the ultrasonic sensor. Additionally, he will assist in implementing system-wide MQTT communication and ensure that speaker announcements remain synchronised with the dashboard.

### Mitchell Boyne
Mitchell will establish an MQTT connection between the Antenna, Speaker and Base nodes as well as the PC and will be responsible for applying the Kalman filter to fuse the data contained in the ADS-B transponder packets within the base node. The Kalman filter will make a prediction on future flight paths based on the fused data and the flight path data will be communicated to the dashboard over MQTT. Similarly, events such as predicted landings and take-offs will be communicated to the speaker.

### Elliot Bailey
Elliot will be responsible for receiving and parsing packets sent by ADS-B transponders. The RTL2832U module will be used to receive packets which will be parsed by a Nucleo L496ZG development board. Information will be forwarded to the base node over MQTT via a Disco L475 IOT01 board. Elliot will also be implementing the PC visualisation software to graphically display plane locations on a map.