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

## Software Flow Charts
### SDR Node
```mermaid
%%{init: {
  "theme": "neo-dark",
  "themeVariables": {
    "fontSize": "8px"
  },
  "flowchart": {
    "nodeSpacing": 20,
    "rankSpacing": 20
  }
}}%%

flowchart TD
        A([Initialise UART and USB communication protocols])
        A --> B{"ADS-B Packet Received?"}
        B --> |Yes|C("Filter and Process Packet")
        B --> |No|B
        C --> D(["Send Processed Packet to Base Node via UART"])
        D --> B
        
```
### Base Node
```mermaid
%%{init: {
  "theme": "neo-dark",
  "themeVariables": {
    "fontSize": "8px"
  },
  "flowchart": {
    "nodeSpacing": 20,
    "rankSpacing": 20
  }
}}%%

flowchart TD
        A(["Initialise Packet Parsing Thread"])
        A --> B(["Initialise UART"])
        B --> C(["Initialise MQTT"])
        C --> D{"SDR Packet Received?"}
        D --> |Yes|E(["Store buffer and update desired values"])
        D --> |No|F(["Apply Kalman Filter Correction and Prediction"])
        E --> F
        F --> G{"Is plane predicted to land/take off?"}
        G --> |Yes|H(["Communicate event and plane identification to Speaker Node through MQTT"])
        G --> |No|I(["Update Dashboard"])
        H --> I
        I --> D
```
### Speaker Node
```mermaid
%%{init: {
  "theme": "neo-dark",
  "themeVariables": {
    "fontSize": "8px"
  },
  "flowchart": {
    "nodeSpacing": 20,
    "rankSpacing": 20
  }
}}%%
flowchart TD
    A[Start] --> B[Parse WAV Header]
    B --> C{Header Valid?}
    C -->|No| D[Error: Invalid Header]
    C -->|Yes| E[Initialize Memory Slab]
    E --> F[Configure I2S Interface]
    F --> G{Configuration Success?}
    G -->|No| H[Error: I2S Config Failed]
    G -->|Yes| I[Open WAV File]
    I --> J[Check ultrasonic volume]
    J --> K[Read File Data]
    K --> L[Fill Memory Slab Blocks]
    L --> M[Start I2S Transmission]
    M --> N[Write Data to I2S]
    N --> O{More Blocks?}
    O -->|Yes| N
    O -->|No| P{Drain I2S Queue}
    P --> Q{More Data in File?}
    Q -->|Yes| K
    Q -->|No| R[Close File]
    R --> S[Send Playback Status via MQTT]
    S --> T[End]
    D --> T
    H --> T
```
### Ultrasonic Node
```mermaid
%%{init: {
  "theme": "neo-dark",
  "themeVariables": {
    "fontSize": "8px"
  },
  "flowchart": {
    "nodeSpacing": 20,
    "rankSpacing": 20
  }
}}%%

flowchart TD
        A(["Initialise Ultrasonic Ranger"])
        A --> B["Set TRIG Pin High"]
        B --> C["Calculate Time that ORIG pin is High (us)"]
        C --> D["Convert measured time to a distance separation and to a desired volume"]
        D --> E["Communicate desired volume to speaker"]
        E --> F["Wait 1 second"]
        F --> B
```
### Dashboard
```mermaid
%%{init: {
  "theme": "neo-dark",
  "themeVariables": {
    "fontSize": "8px"
  },
  "flowchart": {
    "nodeSpacing": 20,
    "rankSpacing": 20
  }
}}%%

flowchart TD
        A([Initialise MQTT and Dashboard Display])
        A --> B{"MQTT Received?"}
        B --> |Yes|C(["Update Dashboard"])
        B --> |No|B
        C --> B
```
# Sensor Integration
The two data sources in this project are the RTL2832U SDR and an ultrasonic sensor. The SDR receives ADS-B packets which contain information about aircraft in its vicinty including aircraft position, velocity and operational status. The ultrasonic sensor is used to collect distance information which will be used to interpret hand gesture motions to control the speaker volume.

### RTL2832U
Packets will be received from the RTL2832U dongle by the Nucleo L496ZG board over a USB connection. The packets will be locally parsed, and then useful metrics such as positional information attached to plane codes will be forwarded to the base node over a wired UART connection. The ADS-B packets contain information derived from a variety of sensors measurements such as latitude and longitude from GPS data, altitude from pressure measurement and the velocity from accelerometers, doppler velocity sensors and pitot tubes. The Kalman filter will be used to smooth out data readings and obtain an accurate velocity and direction measurement by fusing the velocity measurement from the plane with the dynamic changes in latitude, longitude and altitude measurements over the time between measurements. Since different sensors are used to obtain the data used in the fusion, we can be confident in the velocity, direction and position obtained from the Kalman filter.



### Ultrasonic Ranger
The ultrasonic ranger will be integrated by connecting it to GPIO pins on the Disco L475 IOT01 board. Data will be processed on the board, and then resulting volume adjustment information will be forwarded to the base node over Wifi using MQTT.

# Wireless Network Communication
The MQTT protocol will be used to communicate between each node and the viewing PC. The MQTT broker will be a HiveMQ cloud server. The base node will be responsible for handling incoming data from the ultrasonic node and the SDR node (although the latter will communicate over UART). It will then publish MQTT messages to the PC viewing software and the speaker node. Low latency is desirable (<100ms). The maximum USB data rate supported by the Nucleo board is 12 Mb/s (USB full speed mode). Then, the incoming SDR data will be processed and likely reduced in size as irrelevant information is discarded. Remaining data will be transferred to the base node over UART which, at 115200 baud, will have a data rate of 0.1152 Mb/s. Thus, this is the maximum rate that the wireless network would have to support.

A message protocol diagram is provided below:
![message protocol diagram](https://github.com/user-attachments/assets/be6307eb-d244-497a-aec7-11f4afb25384)

# Algorithms
Aircraft positional and velocity data will be input into a Kalman filter to allow smooth and reliable estimates for aircraft tracking, avoiding jittery or inaccurate data resulting from missed packets. In particular, this may aid in tracking planes towards the edge of the SDR's range. Position change and velocity measurements will be fused through the Kalman filter to account for inconsistent sensor measurement.

Kalman filtering will also be used on the data collected by the ultrasonic node to smooth out physical noise in the user's gestures and ensure that volume settings remain steady unless there is a clear desire for change. 

# DIKW Pyramid
The following DIKW Pyramid abstraction was developed 
### Data
- Timestamped raw ADS-B transponder packets received by the SDR
- Ultrasonic ranger pulse duration measurements

### Information
Parsing transponder packets can reveal the following information:
- Aircraft latitude and longitude from the plane's GPS Measurement
- Aircraft altitude from the plane's barometric pressure sensors
- Aircraft velocity information from a variety of the plane's sensors that could consist of accelerometers, doppler velocity sensors and pitot tubes
- Aircraft general information such as ICAO address and operation status

Processing the ultrasonic ranger data gleans:
- Distance of object (user's hand) from ultrasonic ranger

### Knowledge
- Aircraft history through time-ordered sequence of positional and operational information
- Velocity and direction based on data fusion of position change and velocity measurement
- Aircraft status (Take-off / Landing / Emergency)
- Hand movement over time based on ultrasonic distance readings

### Wisdom
- Prediction of future flight path
- Announcements of important events such as plane taking off/landing
- Calculated intent of user based on hand movement over time and corresponding speaker level adjustment (e.g., lowering hand indicates reducing the speaker volume)


# Project Management
```mermaid
---
config:
  theme: neo
---
gantt
    title CSSE4011 Project Timeline (Starting May 12, 2025)
    dateFormat  YYYY-MM-DD
    excludes    weekends
    section Planning
    Research and Planning                    :done, 2025-05-12, 3d
    Project Milestone Prep                   :crit, 2025-05-13, 2025-05-16
    section Audio System
    Speaker driver & volume control          :2025-05-14, 3d
    Announcements over speaker               :2025-05-16, 2d
    Volume control w/ Ultrasonic     :2025-05-19, 3d
    section Ultrasonic System
    Ultrasonic gesture recognition           :2025-05-14, 3d
    section SDR and Plane Tracking
    RTL2832U dongle driver                   :2025-05-14, 4d
    Kalman filter with SDR + ADS-B           :2025-05-19, 3d
    Plane tracking w/ Kalman filter          :2025-05-22, 4d
    section Communication and UI
    Dashboard display >1Hz                   :2025-05-27, 3d
    MQTT node communication                  :2025-05-21, 4d

    section Milestones
    Project Milestone Presentation           :milestone, 2025-05-16, 0d
    Submission                               :milestone, 2025-05-30, 0d
```

# Equipment
- RTL2832U SDR USB dongle with antenna
- 2x ESP32-C3-DevKit
- Nucleo L496ZG development board
- Disco L475 IOT01 development board
- Mono Enclosed Speaker
- MAX98357A audio amplifier