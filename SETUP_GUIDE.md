# Setup Guide - IoT Retail Inventory System

This guide will walk you through setting up the complete system from scratch.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Firebase Setup](#firebase-setup)
3. [Web Application Setup](#web-application-setup)
4. [IoT Hardware Setup](#iot-hardware-setup)
5. [Testing & Verification](#testing--verification)

---

## Prerequisites

### Software Requirements
- **Node.js** 18+ ([Download](https://nodejs.org/))
- **npm** or **yarn** package manager
- **Arduino IDE** ([Download](https://www.arduino.cc/en/software))
- **Git** (optional, for cloning)

### Hardware Requirements (per hanger)
- ESP32 DevKit V1
- RC522 RFID Reader Module
- WS2812B RGB LED (single or strip)
- SG90 Micro Servo Motor
- Jumper wires
- 5V 2A+ power supply
- Breadboard (optional, for prototyping)

---

## Firebase Setup

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project"
3. Enter project name (e.g., "iot-retail-inventory")
4. Enable Google Analytics (optional)
5. Click "Create project"

### Step 2: Enable Realtime Database

1. In Firebase Console, go to **Build** → **Realtime Database**
2. Click "Create Database"
3. Choose location (closest to your region)
4. Start in **Test Mode** (we'll update rules later)

### Step 3: Get Firebase Credentials

1. Go to **Project Settings** (gear icon)
2. Scroll to "Your apps" section
3. Click **Web** icon (`</>`)
4. Register app with nickname (e.g., "Web App")
5. Copy the configuration object

### Step 4: Configure Database Rules

1. Go to **Realtime Database** → **Rules**
2. Replace with these rules:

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

3. Click "Publish"

### Step 5: Get Database Secret (for ESP32)

1. Go to **Project Settings** → **Service Accounts**
2. Click "Database secrets" tab
3. Click "Show" and copy the secret (you'll need this for ESP32)

---

## Web Application Setup

### Step 1: Install Dependencies

```bash
npm install
```

### Step 2: Configure Environment Variables

1. Create `.env.local` file in project root:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key_here
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_DATABASE_URL=https://your_project_id-default-rtdb.firebaseio.com/
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

2. Replace all values with your Firebase project credentials

### Step 3: Seed Sample Data (Optional)

```bash
npm run seed
```

This will populate your database with sample items and orders for testing.

### Step 4: Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Step 5: Access Admin Dashboard

Navigate to [http://localhost:3000/admin](http://localhost:3000/admin)

You should see:
- Inventory Dashboard
- Order Management
- Analytics Dashboard

---

## IoT Hardware Setup

### Step 1: Install Arduino IDE & ESP32 Support

1. Download and install [Arduino IDE](https://www.arduino.cc/en/software)
2. Open Arduino IDE
3. Go to **File** → **Preferences**
4. Add to "Additional Board Manager URLs":
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
5. Go to **Tools** → **Board** → **Boards Manager**
6. Search for "ESP32" and install "esp32" by Espressif Systems
7. Select **Tools** → **Board** → **ESP32 Arduino** → **ESP32 Dev Module**

### Step 2: Install Required Libraries

Go to **Sketch** → **Include Library** → **Manage Libraries** and install:

- **Firebase ESP32 Client** by Mobizt
- **MFRC522** by GithubCommunity
- **Adafruit NeoPixel** by Adafruit
- **ESP32Servo** by Kevin Harrington

### Step 3: Wire Components

Follow the pinout diagram in [`docs/IOT_PINOUT_SCHEMATIC.md`](docs/IOT_PINOUT_SCHEMATIC.md)

**Quick Connections:**
- **RC522**: SDA→GPIO5, SCK→GPIO18, MOSI→GPIO23, MISO→GPIO19, RST→GPIO4
- **WS2812B**: DIN→GPIO2 (add 470Ω resistor)
- **SG90**: Signal→GPIO16

### Step 4: Configure Arduino Code

1. Open `arduino/esp32_hanger_controller/esp32_hanger_controller.ino`
2. Update these values:

```cpp
const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
#define FIREBASE_HOST "your_project_id-default-rtdb.firebaseio.com"
#define FIREBASE_AUTH "your_database_secret"
const String HANGER_ID = "HANGER_01";  // Unique for each hanger
```

3. Adjust servo positions if needed:
```cpp
#define SERVO_LOCKED_POS   90
#define SERVO_UNLOCKED_POS  0
```

### Step 5: Upload to ESP32

1. Connect ESP32 via USB
2. Select correct port: **Tools** → **Port** → (your ESP32 port)
3. Click **Upload** button
4. Open **Serial Monitor** (115200 baud) to see status

---

## Testing & Verification

### Web Application Tests

1. **View Inventory**
   - Go to `/admin` → Inventory tab
   - Verify items display with correct status colors

2. **Place Order**
   - Go to `/order`
   - Add items to cart
   - Place order
   - Verify item status changes to RED in admin dashboard

3. **Check Notifications**
   - Place order for out-of-stock item
   - Verify notification appears

4. **View Analytics**
   - Go to `/admin` → Analytics tab
   - Verify charts display correctly

### IoT Hardware Tests

1. **Wi-Fi Connection**
   - Check Serial Monitor for "Wi-Fi connected!"
   - Verify IP address is displayed

2. **Firebase Connection**
   - Check Serial Monitor for "Connected to Firebase!"
   - Verify no error messages

3. **RFID Reading**
   - Place RFID tag near RC522
   - Check Serial Monitor for "RFID Tag Detected: [UID]"

4. **LED Status**
   - When item is ORDERED: LED should be RED
   - When item is AVAILABLE: LED should be GREEN
   - When no item: LED should be WHITE

5. **Servo Movement**
   - When item is ORDERED: Servo should unlock (move to 0°)
   - When item is AVAILABLE: Servo should lock (move to 90°)

6. **Real-time Sync**
   - Place order via web app
   - Verify ESP32 LED changes to RED within 1-2 seconds
   - Verify servo unlocks

### End-to-End Test

1. **Complete Order Flow:**
   - Place order via `/order` page
   - Verify item turns RED in admin dashboard
   - Verify ESP32 LED turns RED
   - Verify servo unlocks
   - Scan RFID tag (or manually confirm)
   - Mark item as picked in admin dashboard
   - Verify stock decreases
   - Verify LED turns GREEN (if stock > 0)
   - Verify servo locks

---

## Troubleshooting

### Web App Issues

**Problem**: Firebase connection errors
- **Solution**: Verify `.env.local` has correct credentials
- **Solution**: Check Firebase database rules allow read/write

**Problem**: Items not displaying
- **Solution**: Run `npm run seed` to populate sample data
- **Solution**: Check browser console for errors

**Problem**: Orders not creating
- **Solution**: Verify API route is accessible
- **Solution**: Check Firebase database rules

### ESP32 Issues

**Problem**: Wi-Fi not connecting
- **Solution**: Verify SSID and password are correct
- **Solution**: Check Wi-Fi signal strength
- **Solution**: Try different Wi-Fi network

**Problem**: Firebase connection fails
- **Solution**: Verify FIREBASE_HOST is correct (include `-default-rtdb`)
- **Solution**: Verify FIREBASE_AUTH is the database secret (not API key)
- **Solution**: Check database rules allow ESP32 to write

**Problem**: RFID not reading
- **Solution**: Check all SPI connections
- **Solution**: Verify tag is within 5cm of reader
- **Solution**: Try different RFID tag

**Problem**: LED not working
- **Solution**: Check data pin connection (GPIO2)
- **Solution**: Verify power supply (5V recommended)
- **Solution**: Add 470Ω resistor if missing

**Problem**: Servo not moving
- **Solution**: Check PWM pin connection (GPIO16)
- **Solution**: Verify power supply (servo needs 5V, 100-250mA)
- **Solution**: Use external power supply for multiple servos

---

## Next Steps

1. **Customize Hanger IDs**: Update `HANGER_ID` in Arduino code for each hanger
2. **Add More Items**: Use admin dashboard or Firebase Console to add items
3. **Configure RFID Mapping**: Create mapping between RFID tag UIDs and item IDs
4. **Scale Up**: Add more hangers with unique IDs
5. **Production Deployment**: Deploy web app to Vercel, Netlify, or your server

---

## Support

For issues or questions:
1. Check the [README.md](README.md) for general information
2. Review [IOT_PINOUT_SCHEMATIC.md](docs/IOT_PINOUT_SCHEMATIC.md) for hardware details
3. Check Serial Monitor output for ESP32 debugging
4. Review browser console for web app debugging

---

**Happy Building! 🚀**

