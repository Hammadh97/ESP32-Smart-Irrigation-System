# MRH Innovation
## ESP32 IoT Smart Irrigation System

### 1. Requirements

Before starting, prepare:

- ESP32 DevKit V1
- Soil Moisture Sensor
- DHT11 Sensor
- OLED Display (I2C)
- Single-Channel Relay Module
- Water Pump
- LEDs and Buzzer
- Connecting Wires

### 2. Software Requirements

Install:

- Arduino IDE
- ESP32 Board Package
- DHT Sensor Library
- Adafruit GFX Library
- Adafruit SSD1306 Library

### 3. Install Required Libraries

1. Open Arduino IDE.
2. Go to Sketch → Include Library → Manage Libraries.
3. Search for DHT sensor library and install it.
4. Search for Adafruit GFX Library and install it.
5. Search for Adafruit SSD1306 and install it.
6. Install any required dependencies when prompted.

### 4. Upload the Code

1. Download the project source code.
2. Open the .ino file in Arduino IDE.
3. Select your ESP32 board.
4. Select the correct COM port.
5. Verify the code.
6. Connect your ESP32 using USB.
7. Upload the program.

### 5. Start the System

1. Power on the ESP32.
2. Check the Serial Monitor.
3. Follow the Wi-Fi connection instructions configured in the code.
4. Open the dashboard address printed in Serial Monitor.
5. Monitor sensor readings and pump status.

### 6. Operating Modes

AUTOMATIC MODE:
- Monitors soil moisture.
- Starts watering at or below 35%.
- Stops watering at or above 45%.

MANUAL MODE:
- Allows pump control through the dashboard.

### 7. Safety Features

- Maximum pump running time: 10 seconds per activation.
- Pump timeout protection.
- Sensor monitoring.

### 8. Troubleshooting

If the OLED does not work:
- Check SDA and SCL connections.
- Check the display address.

If the DHT11 does not work:
- Check the sensor wiring.
- Check the selected DHT type.

If the dashboard does not open:
- Check the Wi-Fi connection.
- Check the IP address in Serial Monitor.

---

Created by MRH Innovation.
