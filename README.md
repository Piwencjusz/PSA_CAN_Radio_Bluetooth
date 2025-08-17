# Bluetooth Audio Module for Peugeot 207 (CAN Bus Low Speed, ESP32, PCM5102A)

This project is an **open-source Bluetooth audio module** designed for the Peugeot 207.  
It enables wireless music streaming via Bluetooth and integrates with **steering wheel controls** using the **CAN Bus Low Speed** (125 kbps) protocol.

The system is based on an **ESP32-WROOM** microcontroller, with the following additional components:
- **CAN transceiver TJA1055T/3** – provides reliable communication with the vehicle's low-speed comfort CAN bus.  
- **DAC PCM5102A** – delivers high-quality stereo audio output.  

---

## ✨ Features
- Bluetooth A2DP audio streaming.  
- Steering wheel button control via CAN Bus Low Speed.  
- Compatible with Peugeot 207 CAN Comfort network (125 kbps).  
- High-quality audio using external DAC PCM5102A.  
- Open-source, low-cost alternative to OEM solutions.  

---

## 🛠 Hardware Setup
### Required Components
- ESP32-WROOM module  
- TJA1055T/3 CAN transceiver  
- PCM5102A DAC module  
- 12V → 5V/3.3V DC-DC converter (for automotive power supply)  

### Wiring Overview
- ESP32 ↔ TJA1055T/3 for CAN bus communication.  
- ESP32 I²S interface ↔ PCM5102A for audio output.  
- Vehicle CAN Comfort Bus ↔ TJA1055T/3 (pins CANH, CANL).  
- Audio output from PCM5102A → AUX input / amplifier.  

> ⚠️ Note: Make sure to use proper automotive-grade power filtering to avoid noise.  

---

## 💻 Firmware
The firmware is based on the **ESP-IDF / Arduino framework** for ESP32.  
It includes:
- **Bluetooth A2DP sink** for audio streaming.  
- **CAN Bus parser** to read steering wheel control frames.  
- **Audio pipeline** to send I²S data to the PCM5102A DAC.  
