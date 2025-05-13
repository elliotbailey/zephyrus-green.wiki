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
## Hardware Architecture
![hardware system overview diagram](https://github.com/user-attachments/assets/52f95fe5-ec09-4330-87be-ef3bf03504a6)


# Sensor Integration

# Wireless Network Communication

# Algorithms

# DIKW Pyramid

# Project Management

# Equipment