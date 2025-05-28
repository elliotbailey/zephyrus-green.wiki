# Project Progress
This document will be act as a changelog and be updated when contributions are made to the project.

## 13/05/2025
Git repository wiki created and initial project overview outlined.

## 16/05/2025
More of milestone outlined.

## 17/05/2025
Initial work with TV-tuner done. Packets able to be read via a laptop and decoded in Python. Basic plotting of detected ferries on a map.

## 20/05/2025
Initial framework of MQTT laid out, required CONFIGS collated, #defines created and MQTT functions written. Not yet functional.

## 22/05/2025
Ultrasonic node able to DNS resolve and connect to wifi, but unable to connect to HiveMQ (Error with authentication certificate).

## 23/05/2025
Base node able to connect to wifi.

## 24/05/2025
Authentication proved to be too difficult as there appeared to be problems with certificate verification. It was decided that mosquito's test server would be sufficient for the purposes of this task, as this would enable us to bypass the authentication process. As a result, full MQTT functionality (publish and receive) was achieved on the esp32s.

## 27/05/2025
Speaker able to make simple tones after a modification was made to the speaker setup. The machine learning ultrasonic gesture detection model was trained and transformed into c/c++ code ready to be embedded into zephyr. The model was able to run but this somehow caused the interrupt triggered in ultrasonic measuring to not work (resulting in measurements of 0m distances).

## 28/05/2025
Disco board wifi connection capabilities refined. DNS resolving attempted however no success at this point. 

The problem with the ultrasonic interrupt was resolved and the model correctly determines a 'Volume Down' motion. A 'Volume Up' motion is also detected but sometimes mistaken for a 'Volume Down' gesture. When this was combined with necessary MQTT, there were issues with RAM usage on the esp32. A plan to chain the nucleo board to the esp32 has been devised, as this should enable the esp32 (At 90% RAM capacity with MQTT included) to simply focus on MQTT operations whilst the nucleo board can focus on the ultrasonic machine learning model, also allowing more room for a more intricate model to be used. MQTT code was incorporated into the speaker node, and now the speaker can correctly raise and lower the volume as directed via MQTT. The ultrasonic and speaker nodes can effectively communicate with each other via MQTT as required.

Successful HTTP get request sent from disco board. Works with known IP addresses but thus far no DNS resolving capabilities.

## 29/05/2025
Base node can now receive ship coordinates from web server. Base node can send volume changes to web server by post request, and in turn web server can forward these to MQTT broker.