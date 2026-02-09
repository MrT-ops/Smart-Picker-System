# Real-Time IoT Retail Inventory & Order Fulfillment System

A comprehensive full-stack solution for real-time inventory management in clothing retail, integrating a Next.js web application with ESP32-based IoT hardware for automated order picking and stock level monitoring.

## 🎯 Project Overview

This system provides:
- **Real-time inventory tracking** with instant status updates
- **Visual status indicators** (RED for ordered items, GREEN for available)
- **Automated hanger locking/unlocking** via servo motors
- **RFID-based item identification** for accurate tracking
- **Comprehensive analytics** with trend analysis
- **Out-of-stock notifications** for both users and admins

## 🏗️ Architecture

### Frontend/Backend
- **Framework**: Next.js 14 with React
- **Styling**: Bootstrap 5 + Custom CSS (Dark Theme)
- **Database**: Firebase Realtime Database (RTDB)
- **Charts**: Chart.js with react-chartjs-2

### IoT Hardware
- **Microcontroller**: ESP32 DevKit V1
- **RFID Reader**: RC522 Module
- **Status LED**: WS2812B Addressable RGB LED
- **Locking Mechanism**: SG90 Micro Servo Motor

## 📋 Prerequisites

- Node.js 18+ and npm/yarn
- Arduino IDE with ESP32 board support
- Firebase project with Realtime Database enabled
- Wi-Fi network for ESP32 connectivity

## 🚀 Installation

### 1. Clone and Install Dependencies

```bash
npm install
# or
yarn install
```

### 2. Firebase Configuration

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Realtime Database
3. Copy `.env.example` to `.env.local` and fill in your Firebase credentials:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key_here
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_DATABASE_URL=https://your_project_id-default-rtdb.firebaseio.com/
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

### 3. Firebase Database Rules

Set up your Realtime Database rules:

```json
{
  "rules": {
    "items": {
      "$itemId": {
        ".read": true,
        ".write": true
      }
    },
    "orders": {
      "$orderId": {
        ".read": true,
        ".write": true
      }
    },
    "notifications": {
      ".read": true,
      ".write": true
    },
    "iot": {
      "status": {
        "$hangerId": {
          ".read": true,
          ".write": true
        }
      }
    }
  }
}
```

### 4. Run Development Server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) to view the admin dashboard.

## 🔌 IoT Hardware Setup

### Required Components
- ESP32 DevKit V1
- RC522 RFID Reader Module
- WS2812B RGB LED (single or strip)
- SG90 Micro Servo Motor
- Jumper wires
- 5V power supply (2A+ recommended)

### Pin Connections

See detailed pinout schematic in [`docs/IOT_PINOUT_SCHEMATIC.md`](docs/IOT_PINOUT_SCHEMATIC.md)

**Quick Reference:**
- **RC522**: SDA=GPIO5, SCK=GPIO18, MOSI=GPIO23, MISO=GPIO19, RST=GPIO4
- **WS2812B**: DIN=GPIO2
- **SG90**: Signal=GPIO16

### Arduino Setup

1. Install Arduino IDE and ESP32 board support:
   - Add ESP32 board URL: `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
   - Install "ESP32 Dev Module" board

2. Install required libraries:
   - Firebase ESP32 Client by Mobizt
   - MFRC522 by GithubCommunity
   - Adafruit NeoPixel by Adafruit
   - ESP32Servo by Kevin Harrington

3. Open [`arduino/esp32_hanger_controller/esp32_hanger_controller.ino`](arduino/esp32_hanger_controller/esp32_hanger_controller.ino)

4. Configure:
   - Wi-Fi SSID and password
   - Firebase host and authentication
   - Hanger ID (unique for each hanger)

5. Upload to ESP32

## 📱 Usage

### Admin Dashboard

Navigate to `/admin` to access:
- **Inventory Dashboard**: View all items with real-time status
- **Order Management**: Process and fulfill orders
- **Analytics**: View sales trends and insights

### Item Status System

- **RED**: Item is ordered and awaiting fulfillment
- **GREEN**: Item is available in stock
- **WHITE/GRAY**: Item is out of stock or unknown status

### Order Fulfillment Workflow

1. Customer places order → Item status changes to `ORDERED`
2. Admin dashboard shows item in RED
3. ESP32 detects status change → LED turns RED, servo unlocks
4. Picker scans RFID tag → Confirms item removal
5. System updates → Item marked as `PICKED`, stock decremented

## 📁 Project Structure

```
├── components/          # React components
│   ├── ItemStatusCard.js
│   ├── InventoryDashboard.js
│   ├── OrderManagement.js
│   ├── AnalyticsDashboard.js
│   └── NotificationSystem.js
├── lib/                # Core libraries
│   └── firebase.js     # Firebase connection module
├── pages/              # Next.js pages
│   ├── admin/          # Admin dashboard
│   └── api/            # API routes
├── styles/             # Global styles
│   └── globals.css
├── arduino/            # ESP32 code
│   └── esp32_hanger_controller/
├── docs/               # Documentation
│   └── IOT_PINOUT_SCHEMATIC.md
└── README.md
```

## 🎨 Features

### Real-Time Synchronization
- Instant updates between web app and IoT devices
- Bi-directional communication via Firebase RTDB
- Low-latency status changes (< 1 second)

### Visual Feedback
- Smooth color transitions on status changes
- Pulsing animations for ordered items
- Modern dark theme UI

### Analytics Engine
- Sales trend analysis
- Top-selling items tracking
- Hourly/daily sales distribution
- Revenue insights

### Notification System
- Out-of-stock alerts
- Order placement notifications
- Real-time admin alerts

## 🔧 Customization

### Adding New Hangers

1. Update `HANGER_ID` in Arduino code
2. Assign unique GPIO pins if needed
3. Update Firebase item records with `hangerId` field

### Modifying Status Colors

Edit color definitions in:
- `styles/globals.css` (web UI)
- `arduino/esp32_hanger_controller/esp32_hanger_controller.ino` (LED colors)

### Extending Analytics

Add new analytics functions in `lib/firebase.js` and create corresponding charts in `components/AnalyticsDashboard.js`.

## 🐛 Troubleshooting

### ESP32 Not Connecting
- Verify Wi-Fi credentials
- Check Firebase host URL
- Ensure database rules allow connections

### LED Not Working
- Check GPIO pin connection
- Verify power supply (5V recommended)
- Add 470Ω resistor if missing

### Servo Not Moving
- Verify PWM pin connection
- Check power supply (servo needs 5V, 100-250mA)
- Use external power for multiple servos

### Firebase Sync Issues
- Check database rules
- Verify authentication credentials
- Monitor Serial output for error messages

## 📝 License

This project is provided as-is for educational and commercial use.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues.

## 📧 Support

For issues and questions, please open an issue on the repository.

---

**Built with ❤️ for modern retail inventory management**

