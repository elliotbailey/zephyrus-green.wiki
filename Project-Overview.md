# Scenario
The goal of this project is to develop a real-time plane traffic monitor for Brisbane Airport, where planes are tracked using an RTL2832U to receive ADS-B transponder packets. To inform the user of traffic information, a speaker will announce relevant information such as flight codes and take-off/landing information. As the user may desire control over the speaker volume, an ultrasonic sensor will be used to implement gesture detection for convenient control. Meanwhile, plane position information will be visualised using mapping software.

# Deliverables and Key Performance Indicators
The four main elements of this project are the RTL2832U node, the ultrasonic node, the speaker node and the visualisation software. To evaluate whether the elements have been implemented effectively, the following Key Performance Indicators were developed:

1. **Speaker volume** - speaker volume can be accurately adjusted using hand gestures detected by the ultrasonic sensor. The algorithm interpreting raw data from the sensor allows the user to easily control the volume without harsh transitions.
2. **Announcements** - the speaker can correctly announce traffic information such as the flight code of a plane taking off or landing. Audio should be clear and understandable.
3. **Reliable communication** - communication using MQTT must be reliable and function when connected to WiFi. UART connections must also function reliably. Packets sent by one device should be received and actioned within 100ms by another.
4. **Plane tracking** - combining a Kalman filter with incoming ADS-B packets from the SDR should result in a smooth model of real-time aircraft position and velocity. Tracking should not be jittery or inaccurate.
5. **Dashboard** - the locations of planes should update frequently (>1Hz) on the dashboard and the dashboard must allow for clear and convenient viewing of nearby traffic. Information on the dashboard must be synchronised with announcements made by the speaker.

# System Overview
### Hardware Architecture
![hardware system overview drawio](https://github.com/user-attachments/assets/6478c334-f95d-4e4a-ab25-44b2a494c416)

# Sensor Integration
The two data sources in this project are the RTL2832U SDR and an ultrasonic sensor. The SDR receives ADS-B packets which contain information about aircraft in its vicinty including aircraft position, velocity and operational status. The ultrasonic sensor is used to collect distance information which will be used to interpret hand gesture motions to control the speaker volume.

### RTL2832U
Packets will be received from the RTL2832U dongle by the Nucleo L496ZG board over a USB connection. The packets will be locally parsed, and then useful metrics such as positional information attached to plane codes will be forwarded to the base node over a wired UART connection.

### Ultrasonic Ranger
The ultrasonic ranger will be integrated by connecting it to GPIO pins on the Disco L475 IOT01 board. Data will be processed on the board, and then resulting volume adjustment information will be forwarded to the base node over Wifi using MQTT.

# Wireless Network Communication

# Algorithms

# DIKW Pyramid
The following DIKW Pyramid abstraction was developed 
### Data
- Timestamped raw ADS-B transponder packets received by the SDR
- Ultrasonic ranger pulse duration measurements

### Information
Parsing transponder packets can reveal the following information:
- Aircraft latitude and longitude
- Aircraft velocity information
- Aircraft general information such as ICAO address and operation status

Processing the ultrasonic ranger data gleans:
- Distance of object from ultrasonic ranger

### Knowledge
- Aircraft history through time-ordered sequence of positional and operational information
- Hand movement over time based on ultrasonic distance readings

### Wisdom
- Prediction of future flight path
- Announcements of important events such as plane taking off/landing
- Calculated intent of user based on hand movement over time and corresponding speaker level adjustment (e.g., lowering hand indicates reducing the speaker volume)


# Project Management

# Equipment