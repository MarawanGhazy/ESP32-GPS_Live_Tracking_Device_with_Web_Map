# 🛰️ ESP32 GPS Live Tracker with Web Map

![ESP32](https://img.shields.io/badge/ESP32-WROOM--32-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00878F?logo=arduino&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet.js-199900?logo=leaflet&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A compact live GPS tracker built with an **ESP32-WROOM-32** and a **u-blox NEO-6M** GPS module. The ESP32 parses NMEA data from the GPS, shows its status on a **16x2 I2C LCD**, and hosts a **web page with a live Leaflet.js map** that any device on the same Wi-Fi network can open. Typical accuracy is about **6 meters**. Everything sits in a custom **3D-printed enclosure** designed in Autodesk Inventor.

![Live map served by the ESP32](assets/MAP.jpg)

---

## ✨ Features

- 📍 Real-time position from the u-blox NEO-6M over UART
- 🧮 Custom NMEA (`$GPGGA`) parser that converts coordinates to decimal degrees, without external GPS libraries
- 🌐 Web server on the ESP32 that serves a page with latitude, longitude, altitude, satellite count and a live map
- 🗺️ Interactive map using [Leaflet.js](https://leafletjs.com) and OpenStreetMap tiles, refreshed every 5 seconds
- 📟 LCD status messages: **"Waiting for GPS"**, then **"GPS Connected"** once a fix is acquired
- 📦 Custom 3D-printed housing with cutouts for the LCD, GPS antenna and power

---

## 🔌 Hardware

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main microcontroller, Wi-Fi and web server |
| u-blox NEO-6M | GPS module (UART, 9600 baud) |
| 16x2 LCD with I2C backpack (addr `0x27`) | Status display |
| 10 × 10 cm PCB / jumper wires | Wiring |
| 5 V supply (USB or battery) | Power |

### Pin connections

| ESP32 pin | NEO-6M GPS | LCD (I2C) |
|---|---|---|
| GPIO16 (RX2) | TX | — |
| GPIO17 (TX2) | RX (optional) | — |
| 3.3 V / 5 V | VCC | VCC |
| GND | GND | GND |
| GPIO21 (SDA) | — | SDA |
| GPIO22 (SCL) | — | SCL |

📐 Full wiring diagram: [`assets/GPS_TRACKER_SCHEMATICS.pdf`](assets/GPS_TRACKER_SCHEMATICS.pdf)

---

## ⚙️ How it works

```mermaid
flowchart LR
    GPS["u-blox NEO-6M"] -- "NMEA over UART" --> ESP["ESP32"]
    ESP -- "I2C" --> LCD["16x2 LCD status"]
    ESP -- "HTTP over Wi-Fi" --> Browser["Browser: Leaflet live map"]
```

1. The ESP32 reads NMEA sentences from the NEO-6M on `Serial2` and parses `$GPGGA` lines for latitude, longitude, altitude and satellite count.
2. The LCD shows **"Waiting for GPS"** until the first valid fix, then **"GPS Connected"**.
3. The ESP32 joins your Wi-Fi network and prints its IP address to the Serial Monitor.
4. Opening `http://<ESP32_IP>/` serves a page with the current data and a Leaflet map with a marker. The page reloads every 5 seconds.

> ℹ️ The ESP32 hosts the page itself, but the viewing device needs internet access to load the Leaflet library and OpenStreetMap tiles.

---

## 🎬 Demo

▶️ **[Watch the demo video](assets/VIDEO.mp4)** showing live tracking with LCD status updates and map refreshes.

---

## 🧱 3D-printed housing

The enclosure was modelled in **Autodesk Inventor** to fit the 10 × 10 cm PCB, the NEO-6M with antenna clearance, a front-facing LCD and power access. That makes the tracker small enough to mount on a bike, backpack or drone.

| Full assembly | Box | Lid |
|---|---|---|
| ![Full housing](assets/FULL%20BOX%20PREVIEW.png) | ![Box](assets/BOX%20PREVIEW.png) | ![Lid](assets/LID%20PREVIEW.png) |

Source CAD files are in [`assets/`](assets): `BOX.ipt`, `LID_FINAL.ipt` and the assembly `FULL BOX.iam`. Export them to STL to print. PLA+ works for indoor use and PETG for outdoor use.

---

## 🚀 Getting started

### 1. Arduino IDE setup
1. Install the latest [Arduino IDE](https://www.arduino.cc/en/software).
2. Add this URL under **File → Preferences → Additional Boards Manager URLs**:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Install **esp32** by Espressif from the **Boards Manager**.
4. Install **LiquidCrystal_I2C** from the **Library Manager**. `WiFi.h` and `WebServer.h` come with the ESP32 core.

### 2. Clone and configure
```bash
git clone https://github.com/MarawanGhazy/ESP32-GPS_Live_Tracking_Device_with_Web_Map.git
```
Open `assets/GPS_LIVE_TRACKING/GPS_LIVE_TRACKING.ino` and set your Wi-Fi credentials:
```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

### 3. Upload and run
1. Connect the ESP32 over USB, select **ESP32 Dev Module** and the correct COM port.
2. Upload the sketch and open the Serial Monitor at **115200 baud**.
3. Copy the IP address it prints and open `http://<ESP32_IP>/` in a browser on the same network.

> 💡 The first GPS fix outdoors can take a few minutes. The antenna needs a clear view of the sky.

---

## 📁 Repository structure

```
├── assets/
│   ├── GPS_LIVE_TRACKING/GPS_LIVE_TRACKING.ino   # Firmware
│   ├── GPS_TRACKER_SCHEMATICS.pdf                # Wiring schematic
│   ├── BOX.ipt, LID_FINAL.ipt, FULL BOX.iam      # Enclosure CAD (Autodesk Inventor)
│   ├── *.png, MAP.jpg                            # Renders and screenshots
│   └── VIDEO.mp4                                 # Demo video
├── LICENSE
└── README.md
```

---

## 🙌 Credits

Developed by **[Marawan Ghazy](https://github.com/MarawanGhazy)** and **[Anas Wagih](https://github.com/AnasWagih25)**.
Released under the [MIT License](LICENSE).
