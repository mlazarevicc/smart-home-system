# Smart Home IoT System

## Overview

This project implements a **Smart Home IoT system** developed as part of the *Internet/Web of Things Software Engineering* course (2025/2026).

The system manages multiple smart home devices connected to three Raspberry Pi controllers. Sensors and actuators communicate via the **MQTT** protocol, while data is stored in **InfluxDB** and visualized using **Grafana** dashboards.

> [!TIP]
> The project supports both real hardware devices and simulated components, allowing the system to run even without physical sensors.

---

## 🏗️ System Architecture

The system consists of the following main components:

### 🎮 Raspberry Pi Controllers

Each Raspberry Pi runs a Python script responsible for:

* Reading sensor data & controlling actuators
* Sending measurements via MQTT
* Supporting device simulation

**Controllers:**

* **PI1** – Smart Door System
* **PI2** – Kitchen System
* **PI3** – Bedroom & Living Room System

### 📡 Infrastructure

* **MQTT Broker:** Distributes sensor measurements and system events.
* **Backend Server:** A Flask application that processes incoming MQTT messages and stores them in InfluxDB.
* **InfluxDB:** Time-series database for sensor measurements, device states, and events.
* **Grafana:** Dashboard for real-time visualization and historical analysis.

---

## 🛠️ Technologies Used

* **Language:** Python 🐍
* **Protocol:** MQTT (Mosquitto)
* **Database:** InfluxDB
* **Visualization:** Grafana
* **Containerization:** Docker
* **Web Framework:** Flask

---

## 🔌 Hardware Components

### PI1 – Smart Door System

* **Sensors:** Door Button (DS1), Motion (DPIR1), Ultrasonic (DUS1), Membrane Switch (DMS).
* **Actuators:** Door LED (DL), Door Buzzer (DB).
* **Other:** Door Web Camera (WEBC).

### PI2 – Kitchen System

* **Sensors:** Door Button (DS2), Ultrasonic (DUS2), Motion (DPIR2), Kitchen Button (BTN), Temp/Hum (DHT3), Gyroscope (GSG).
* **Actuators:** 4-Digit 7-Segment Timer Display (4SD).

### PI3 – Bedroom & Living Room System

* **Sensors:** Bedroom Temp/Hum (DHT1), Master Bedroom Temp/Hum (DHT2), IR Receiver (IR), Living Room Motion (DPIR3).
* **Actuators:** RGB Light (BRGB), Living Room LCD Display.

---

## 📡 MQTT Communication

Sensor data is sent using the MQTT protocol with support for batching and asynchronous publishing.

**Example MQTT Payload:**

```json
{
  "pi_id": "PI1",
  "device_name": "SmartDoor",
  "sensor_type": "door_distance",
  "sensor_code": "DUS1",
  "value": 185.2,
  "simulated": true
}

```

---

## 🚨 Security Alarm Logic

The system includes an automated security mechanism triggered by:

* Motion detected when the house is empty.
* Doors remaining unlocked for > 5 seconds.
* Unauthorized entry or significant movement (Gyroscope).

**Actions:** Activates buzzers, notifies the user via web app, and logs events.
**Deactivation:** Requires a valid PIN code (Membrane Switch) or web interface command.

---

## 🚀 Running the System

### 1. Start Infrastructure

Ensure you have Docker installed, then run:

```bash
docker compose up -d

```

This starts the MQTT Broker, InfluxDB, and Grafana.

### 2. Run Raspberry Pi Controller

Example for starting PI1:

```bash
python PI1.py

```

**Interactive Console Menu:**

```text
1. Read all sensors
2. Turn light ON
3. Turn light OFF
4. Toggle light
5. Short beep
6. Long beep
0. Exit

```

---

## 📈 Future Improvements

* Full web control panel integration.
* Mobile application development.
* AI-based anomaly detection for security.
* Voice assistant integration (Alexa/Google Home).

---

## 👥 Authors

* **Milan Lazarević** SV4/2022
* **David Stakić** SV15/2022

**Course:** Software Engineering for Internet/Web of Things

**Academic Year:** 2025/2026
