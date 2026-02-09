# Quick Start Guide

## 🚀 Get Started in 5 Minutes

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Firebase
1. Create Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable Realtime Database
3. Copy `.env.example` to `.env.local` and fill in credentials

### 3. Seed Sample Data (Optional)
```bash
npm run seed
```

### 4. Start Development Server
```bash
npm run dev
```

### 5. Access Dashboard
- **Admin**: http://localhost:3000/admin
- **Order Page**: http://localhost:3000/order

---

## 🔌 ESP32 Quick Setup

### 1. Install Libraries
In Arduino IDE, install:
- Firebase ESP32 Client
- MFRC522
- Adafruit NeoPixel
- ESP32Servo

### 2. Configure Code
Edit `arduino/esp32_hanger_controller/esp32_hanger_controller.ino`:
- Wi-Fi SSID & Password
- Firebase Host & Auth
- Hanger ID

### 3. Wire Components
- RC522: SDA→GPIO5, SCK→GPIO18, MOSI→GPIO23, MISO→GPIO19, RST→GPIO4
- WS2812B: DIN→GPIO2
- SG90: Signal→GPIO16

### 4. Upload & Monitor
- Upload to ESP32
- Open Serial Monitor (115200 baud)

---

## 📊 Key Features

✅ Real-time inventory tracking  
✅ RED/GREEN status visualization  
✅ Automated hanger locking  
✅ RFID item identification  
✅ Sales analytics & trends  
✅ Out-of-stock notifications  

---

## 📚 Full Documentation

- **Setup Guide**: [SETUP_GUIDE.md](SETUP_GUIDE.md)
- **Hardware Schematic**: [docs/IOT_PINOUT_SCHEMATIC.md](docs/IOT_PINOUT_SCHEMATIC.md)
- **Main README**: [README.md](README.md)

---

**Need Help?** Check the troubleshooting section in SETUP_GUIDE.md

