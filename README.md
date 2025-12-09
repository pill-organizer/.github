# Smart Pill Organizer

## Overview
The Smart Pill Organizer is an IoT-driven medication management system designed to improve medication adherence, storage safety, and caregiver oversight. It combines an ESP8266 NodeMCU, an Arduino Uno, Firebase cloud services, and a Flutter mobile application to provide secure access control, automated reminders, environmental monitoring, and real-time notifications.

The prototype implements essential features such as medication reminders, temperature and humidity monitoring, secure PIN-based unlocking, and cloud synchronisation. The system is modular and prepared for future development, including automated pill dispensing and multi-user support.

---

## Features

### Device-Level
- **Accurate medication reminders** using DS3231 RTC with NTP sync  
- **Secure access control** via keypad; PIN stored as a SHA hash  
- **Solenoid lock control** through relay with auto-lock timeout  
- **Environmental monitoring** (temperature and humidity) via DHT11  
- **Buzzer alerts** with dismissal button  
- **LCD display** showing time, environmental data, WiFi status, and next pill reminder  
- **Efficient data handling**:
  - Sensor checks every 3 minutes  
  - Cloud upload once per hour or instantly if thresholds exceeded  
  - Configuration sync only when changed or every 6 hours if unchanged  

### Cloud-Level
- **Firebase Realtime Database** for schedules, configuration, environmental logs, and device state  
- **Firebase Authentication** for secure user access  
- **Firebase Cloud Functions**:
  - Sends push notifications (pill reminders, alerts)  
  - Generates daily environmental summaries  
  - Detects threshold violations  
  - Cleans old data  
- **Firebase Cloud Messaging (FCM)** for remote alerts  

### Mobile Application (Flutter)
- Configure schedules, thresholds, PIN, and device settings  
- View real-time environmental data and historical charts  
- Receive reminders and alerts directly on mobile devices  
- Cross-platform support (Android & iOS)  
- Smooth integration with Firebase using native SDKs  

## License
This project is for educational purposes and coursework demonstration.
