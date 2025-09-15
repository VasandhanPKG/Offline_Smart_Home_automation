# Offline Smart Home Assistant with Voice Control & UI Monitoring (Raspberry Pi)

## 🔹 Project Overview
This project implements a **fully offline smart home system** using Raspberry Pi.  
It allows users to control and monitor appliances with **voice commands** and a **web-based UI**,  
without requiring an internet connection. The Raspberry Pi acts as a **local hotspot**,  
enabling communication between appliances, sensors, and the user interface.

---

## 🔹 Features
- Works **completely offline** (Raspberry Pi as Wi-Fi hotspot).
- **Voice Control** using VOSK/Rhasspy for offline speech recognition.
- **UI Dashboard** (Flask/React/HTML) for device monitoring & manual control.
- **Appliance Control** via relays (wired) or ESP32/ESP8266 (wireless).
- **MQTT Protocol** (Mosquitto broker) for reliable device communication.
- **Automation Rules** (Node-RED / custom rule engine).
- **Secure Communication** (WPA2 hotspot, MQTT auth, user login).

---

## 🔹 System Architecture
```
[ User (Voice/UI) ]
        ↓
[ Raspberry Pi (Hotspot + Controller) ]
        ↓
[ Appliances (Relays / ESP Modules) ] <-> [ Sensors (Temp/Humidity) ]
```

---

## 🔹 Circuit Diagram (Relay Control)
```
           +-----------+      +-----------+
           | Raspberry |      |  Appliance|
           |    Pi     |      | (Light/Fan)|
           +-----------+      +-----------+
 GPIO 17 ----> Relay IN
  5V    ----> Relay VCC
  GND   ----> Relay GND
 Relay OUT ----> Appliance Line (cut switch)
```
*(Use proper relay modules with opto-isolation and fuse protection for safety.)*

---

## 🔹 Pseudo Code
```python
Start Raspberry Pi
Setup Wi-Fi hotspot (hostapd + dnsmasq)
Start MQTT broker (Mosquitto)
Initialize database (SQLite) for devices and logs

Loop:
    If voice command detected:
        Convert speech to text (VOSK)
        Parse intent (turn on/off, set temperature, etc.)
        Publish MQTT command to device

    If UI action received:
        Publish MQTT command to device

    Devices send status updates → store in database
    UI fetches status from DB or via MQTT

    If automation rule triggered:
        Execute corresponding MQTT command

End Loop
```

---

## 🔹 Software Stack
- Raspberry Pi OS
- Python 3
- VOSK / Rhasspy (offline STT)
- Flask / FastAPI (backend)
- Mosquitto MQTT broker
- SQLite (local storage)
- Node-RED (optional for automation)
- HTML/JS/React (UI dashboard)

---

## 🔹 References & Research Work
- [VOSK Offline Speech Recognition](https://alphacephei.com/vosk/)  
- [Rhasspy Voice Assistant](https://rhasspy.readthedocs.io/)  
- [Mosquitto MQTT Broker](https://mosquitto.org/)  
- [Node-RED Automation](https://nodered.org/)  
- [Raspberry Pi Relay Guide](https://projects.raspberrypi.org/en/projects/physical-computing)  

---

## 🔹 Future Enhancements
- Add Zigbee/BLE device support.
- Multi-language voice commands.
- AI-based predictive automation.
- Integration with local mobile apps.

---

## 🔹 Team
Hackathon Project by **[Your Team Name]**
