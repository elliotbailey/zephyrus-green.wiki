# Project Progress
This document will be act as a changelog and be updated when contributions are made to the project.

## 13/05/2025
Git repository wiki created and initial project overview outlined.

## 16/05/2025
More of milestone outlined.

## 17/05/2025
Initial work with TV-tuner done. Packets able to be read via a laptop and decoded in Python. Basic plotting of detected ferries on a map.

## 22/05/2025
Ultrasonic node able to DNS resolve and connect to wifi, but unable to connect to HiveMQ (Error with authentication certificate).

## 23/05/2025
Base node able to connect to wifi.

## 24/05/2025
Authentication proved to be too difficult as there appeared to be problems with certificate verification. It was decided that mosquito's test server would be sufficient for the purposes of this task, as this would enable us to bypass the authentication process. As a result, full MQTT functionality (publish and receive) was achieved on the esp32s.

## 27/05/2025
Speaker able to make simple tones after a modification was made to the speaker setup. The machine learning ultrasonic gesture detection model was trained and transformed into c/c++ code ready to be embedded into zephyr.

## 28/05/2025
Disco board wifi connection capabilities refined. DNS resolving attempted however no success at this point.