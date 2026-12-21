Smart IoT Factory Monitoring System

Project Overview

The Smart IoT Factory Monitoring System is an IoT-based project designed to monitor factory environments and equipment conditions in real time.

The system uses Arduino UNO, PICSimLab, and the ThingsBoard IoT platform to collect sensor data, monitor industrial parameters, and provide remote monitoring through an IoT dashboard.

Project Objectives

- Monitor factory environmental conditions.
- Collect real-time sensor data.
- Monitor production line and warehouse conditions.
- Control actuators based on monitoring conditions.
- Provide remote monitoring through an IoT dashboard.
- Support equipment condition monitoring and predictive maintenance.

Hardware Components

- Arduino UNO
- DHT22 Temperature and Humidity Sensor
- LM35 Temperature Sensor
- Relay Module
- Vibration Sensor
- W5500 Ethernet Module
- Connecting wires and other supporting components

Software and Tools

- Arduino IDE
- PICSimLab
- ThingsBoard IoT Platform
- MQTT Communication
- C/C++ Programming

Project Modules

1. Production Line Monitoring

Monitors the production line environment and equipment conditions using connected sensors.

2. Warehouse Monitoring

Monitors warehouse environmental conditions and provides sensor data for remote observation.

Working Principle

1. Sensors collect environmental and equipment-related data.
2. Arduino UNO processes the collected sensor values.
3. Sensor data is communicated through the Ethernet and IoT communication setup.
4. ThingsBoard receives and displays the data on the IoT dashboard.
5. Relay-based actuator control supports the monitoring system.
6. Vibration monitoring helps observe equipment conditions.

IoT Dashboard

ThingsBoard is used to visualize the collected sensor data and monitor the factory system remotely.

Project Structure

- "node1_ino/" – Arduino source files for Node 1.
- "node2_ino/" – Arduino source files for Node 2.
- "productionlinenew" – Production line PICSimLab workspace.
- "wearhousenew" – Warehouse PICSimLab workspace.

Project Outcome

Developed an IoT-based factory monitoring prototype integrating sensor monitoring, actuator control, and remote dashboard visualization.

Future Enhancements

- Add more industrial sensors.
- Improve equipment fault detection.
- Introduce advanced predictive maintenance.
- Expand monitoring to additional factory sections.

Internship

Developed as part of an online IoT internship at Emertxe.

---

Technologies: Arduino UNO | PICSimLab | ThingsBoard | MQTT | IoT
