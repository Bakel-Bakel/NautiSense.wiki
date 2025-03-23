# Sensor Integrations

## 📡 Ultrasonic Sensor (HC-SR04) Integration Overview

The **HC-SR04 ultrasonic sensor** has been integrated into our cloud computing framework, initially using simulated sensors and devices from [MyDevices.com](https://mydevices.com). This simulation-based approach allowed us to test and refine the system logic without relying on hardware during early development phases.

The physical sensor is intended to be deployed using **ESP8266 microcontrollers**, offering a low-cost and Wi-Fi-enabled solution for real-world sensing. The HC-SR04 was chosen for its high accuracy in measuring distances, making it ideal for applications like **object detection** and **proximity sensing**.

In the simulated setup, sensor data is transmitted using **MQTT**, a lightweight and efficient communication protocol perfect for IoT deployments. This data is received by our **Node-RED** cloud platform (hosted on **FlowFuse**), which processes the input and responds accordingly. When a certain distance threshold is breached, the system outputs a **noise signal or alarm** to indicate detection; otherwise, the alarm remains off.

---

## 📊 Data Processing and Visualization (Ultrasonic)

As the system transitions from simulation to full real-world deployment with **ESP8266**, sensor data will be reliably transmitted over **MQTT** to **Node-RED**. The ESP8266 microcontroller reads data from the HC-SR04, converts it into a readable format, and publishes it to designated **MQTT topics**.

**Node-RED**, running on **FlowFuse**, subscribes to these topics and processes incoming data in real time. The dashboard is dynamically updated to reflect the **distance parameter**, enabling intuitive and immediate insight into the sensor environment. If an object comes within a critical range, a visual or audible alert is triggered on the dashboard.

---

## ⚓ Tilt Sensor (Milesight EM310) Integration Overview

The **Milesight EM310 Tilt Sensor** was integrated into the same cloud infrastructure to replicate the function of an **MPU6500 IMU** — specifically to monitor the **heel angle or tilt** of a marine vessel. Initially, simulations were used to mimic real sensor behavior and validate the data flow logic before physical deployment.

The EM310 was selected due to its industrial-grade accuracy and stability, ideal for critical marine applications such as **vessel heel monitoring** and **stability control**. It continuously measures tilt angles and sends the data via **LoRaWAN**, which is then bridged into the system using **MQTT** to maintain compatibility with the Node-RED environment on FlowFuse.

If the tilt value exceeds a predefined safety threshold, an **alarm signal is triggered** to notify of a potential hazard. Otherwise, the system remains idle and continuously monitors the vessel's state.

---

## 📈 Data Processing and Visualization (Tilt Sensor)

During real-world deployment, the **EM310 sensor** transmits data via LoRaWAN, which is bridged into **MQTT** topics using a network server or gateway (e.g., ChirpStack or The Things Network). The system listens to these topics via **Node-RED** and performs real-time monitoring and logic processing.

The incoming tilt data is parsed and visualized on a custom **dashboard**, showing the **heel angle** in degrees. When the angle exceeds the configured safe range, Node-RED triggers a notification or alert, simulating the behavior of an onboard **IMU-based stability warning system**.

This integration enables real-time vessel motion monitoring and provides a modular, scalable solution for marine autonomy and safety-critical applications.

---

## 🧠 Summary

| Sensor          | Function                   | Transmission | Platform      | Output           |
|----------------|----------------------------|--------------|---------------|------------------|
| HC-SR04         | Distance/Proximity         | MQTT (via ESP8266) | Node-RED (FlowFuse) | Alarm / Dashboard |
| Milesight EM310 | Vessel Tilt / Heel Angle   | LoRaWAN → MQTT | Node-RED (FlowFuse) | Alarm / Dashboard |

Both sensor integrations serve as foundational components of our **IoT-powered vessel monitoring system**, supporting real-time data collection, processing, and alerting using FlowFuse + Node-RED.
