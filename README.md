
# MotorSense AI
### AI-Based Smart Electric Motor Monitoring & Predictive Maintenance System

![Project Status](https://img.shields.io/badge/Status-Planning-orange)
![Domain](https://img.shields.io/badge/Domain-Electrical%20Engineering-blue)
![Technology](https://img.shields.io/badge/Technology-AI%20%7C%20IoT-green)

---

## 1. Project Overview

MotorSense AI is an intelligent electric motor monitoring prototype that combines electrical engineering, embedded systems, Internet of Things (IoT), and Artificial Intelligence.

The system collects real-time operating data using multiple sensors and applies machine learning techniques to detect abnormal operating conditions and support predictive maintenance.

## 2. Problem Statement

Unexpected electric motor failures can lead to production downtime, maintenance costs, and reduced industrial efficiency.

Traditional maintenance approaches may not identify abnormal operating conditions early enough.

MotorSense AI aims to develop an intelligent monitoring solution that continuously analyzes motor operating parameters and identifies potential anomalies.

## 3. Project Objectives

- Monitor electrical current and voltage.
- Measure motor surface temperature.
- Analyze mechanical vibration.
- Acquire real-time sensor data.
- Transmit data through Wi-Fi using MQTT.
- Develop an IoT monitoring dashboard.
- Implement AI-based anomaly detection.
- Evaluate system performance under different operating conditions.

## 4. System Architecture

The proposed system consists of five main layers:

1. **Physical Layer:** Electric motor and measurement sensors.
2. **Embedded Layer:** ESP32 microcontroller.
3. **Communication Layer:** Wi-Fi and MQTT.
4. **Application Layer:** Data storage and monitoring dashboard.
5. **Intelligence Layer:** Machine learning-based anomaly detection.

## 5. Hardware Components

| Component | Function |
|---|---|
| ESP32 | Main microcontroller |
| MPU6050 | Vibration and acceleration measurement |
| DS18B20 | Temperature measurement |
| INA219 | DC voltage and current measurement |
| 12V DC Motor | Experimental motor |
| 12V Power Supply | Motor power source |
| OLED Display | Local data visualization |

## 6. Software and Technologies

- Arduino IDE
- C/C++
- Python
- Pandas and NumPy
- Scikit-learn
- MQTT
- Node-RED
- Grafana
- Git and GitHub

## 7. Methodology

### Phase 1: Research and System Design
Study motor condition monitoring, select components, and develop the system architecture.

### Phase 2: Hardware Implementation
Connect the sensors to the ESP32 and validate individual measurements.

### Phase 3: Data Acquisition and IoT
Collect sensor data and transmit it through MQTT.

### Phase 4: Dashboard Development
Build a real-time monitoring interface.

### Phase 5: Artificial Intelligence
Develop and evaluate an anomaly detection model.

### Phase 6: Testing and Validation
Test the system under normal and controlled abnormal operating conditions.

### Phase 7: Documentation and Deployment
Publish technical documentation, experimental results, and a demonstration.

## 8. Expected Results

- Functional hardware prototype.
- Real-time motor monitoring dashboard.
- Experimental sensor dataset.
- Machine learning anomaly detection model.
- Technical validation report.

## 9. Project Deliverables

1. Electrical circuit diagram.
2. Hardware prototype.
3. ESP32 firmware.
4. Data acquisition software.
5. Monitoring dashboard.
6. AI model and evaluation results.
7. Technical documentation.
8. Demonstration video.

## 10. Future Improvements

- Three-phase AC motor monitoring.
- Advanced vibration analysis.
- Fault classification.
- Remaining Useful Life (RUL) estimation.
- Cloud-based monitoring.
- Industrial SCADA integration.

---

**Project Author:** Lahcene Bekhedidja

**Field:** Electrical Engineering

**Project Type:** Academic and Technical Portfolio Project

**Current Status:** Planning and System Design
