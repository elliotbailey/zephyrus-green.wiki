# zephyrus-green
***A real-time RTL-SDR based traffic monitor for Brisbane Airport***

Real-time traffic at Brisbane Airport will be monitored by detecting ADS-B transponder packets from nearby planes. Traffic information will be announced using a speaker which can be controlled using hand gestures. Plane locations will be visualised in a map-based software.

## Team Members
### Travis Graham

### Mitchell Boyne

### Elliot Bailey
Elliot will be responsible for receiving and parsing packets sent by ADS-B transponders. The RTL2832U module will be used to receive packets which will be parsed by a Nucleo L496ZG development board. Information will be forwarded to the base node over MQTT via a Disco L475 IOT01 board. Elliot will also be implementing the PC visualisation software to graphically display plane locations on a map.