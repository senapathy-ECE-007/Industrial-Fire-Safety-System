# 🔥 Industrial Fire Safety System — ESP32

> L&T EduTech | Microcontroller Based Industrial Applications

## 🎥 Demo Video
[![Watch Demo](https://drive.google.com/file/d/1AcFpE-s0fqtWBeDgh0sCAGBoVyr7Qdhv/view))

---

## 📌 Overview
A real-time fire safety monitoring system built on the ESP32 DevKit V1. 
Detects smoke and high temperatures, triggers local alarms, 
and sends cloud alerts via MQTT over WiFi.

---

## 🔧 Hardware Used
| Component | Details |
|---|---|
| Microcontroller | ESP32 DevKit V1 |
| Smoke Sensor | MQ-2 → GPIO34 |
| Temp/Humidity | DHT22 → GPIO4 |
| Display | SSD1306 OLED 128×64 (I2C) |
| Buzzer | Active Buzzer via BC547 → GPIO25 |
| Alarm LED | Red LED → GPIO26 |
| Status LED | ESP32 Onboard LED → GPIO2 |

---

## 📚 Libraries Required
- `Adafruit SSD1306`
- `DHT sensor library`
- `PubSubClient`

---

## ⚙️ Setup
1. Install the required libraries in Arduino IDE
2. Open `Industrial_Fire_Safety_System_Code.ino`
3. Update WiFi credentials:
```cpp
const char* WIFI_SSID     = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

MQTT Topics
        Topic	                           Data
industry/fire_safety/smoke         -	Smoke ADC value
industry/fire_safety/temperature	 - Temperature °C
industry/fire_safety/alert	       - Fire / Warning / Safe



📄 Report
See 
final l and t report.pdf
 for full documentation.
