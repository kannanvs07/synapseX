🧠 SynapseX

Intelligent Seizure Monitoring & Caregiver Alert System

SynapseX is an IoT-powered health monitoring application designed to support individuals living with epilepsy through real-time health monitoring, motion/activity tracking, and caregiver alerts.

The project aims to make seizure monitoring more accessible by connecting health-monitoring hardware with an Android application, helping caregivers stay informed about potential emergencies.

🚀 Key Features

- Real-Time Health Monitoring – Displays heart rate and SpO₂ readings.
- Motion & Activity Tracking – Monitors movement and activity patterns.
- Seizure Event Alerts – Provides alerts when a potential seizure event is detected by the monitoring system.
- Caregiver Notifications – Helps caregivers stay informed about detected events.
- Live Data Communication – Exchanges monitoring data between ESP32 hardware and the Android application.
- Android Dashboard – Provides a simple interface to view health readings and monitoring status.

🏗️ System Architecture

SynapseX consists of two primary components:

1. Hardware Layer

- ESP32 microcontroller
- Health-monitoring sensors
- Motion/activity monitoring
- Wireless communication

2. Software Layer

- Android application
- Kotlin
- Jetpack Compose
- Real-time IP-based local network communication

⚙️ Technology Stack

Component| Technology
Mobile Platform| Android
Programming Language| Kotlin
UI Framework| Jetpack Compose
Microcontroller| ESP32
Communication| Wi-Fi / Local IP
Development Environment| Android Studio

🔄 How It Works

1. The monitoring hardware collects health and movement-related readings.
2. ESP32 communicates the collected data to the Android application.
3. The application displays real-time monitoring information.
4. The system monitors potential seizure-related events.
5. When an event is detected, the application provides an alert to help notify the caregiver.

🎯 Project Objective

To explore an accessible, connected monitoring solution that can help improve awareness and response to potential seizure-related emergencies.

🔮 Future Enhancements

- Intelligent seizure-pattern analysis.
- Machine learning-based event detection.
- Improved caregiver notification mechanisms.
- Cloud-based monitoring and historical health data.
- Enhanced sensor integration and wearable support.

⚠️ Disclaimer

SynapseX is an experimental monitoring prototype intended for educational and research purposes. It is not a clinically validated medical device and must not replace professional medical diagnosis, treatment, or emergency care.

👨‍💻 Project Status

Prototype under development.

---

SynapseX — Connecting Technology with Care.