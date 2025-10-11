# WeatherMonitor

WeatherMonitor is an Arduino/ESP8266-based project that demonstrates how to connect to WiFi, read sensor data, and interact with Firebase Realtime Database using the [firebase-arduino-master](../libraries/firebase-arduino-master) library.

## Features

- Connects to WiFi using credentials defined in the source.
- Uses Firebase to store, update, retrieve, and remove data.
- Demonstrates basic usage of the FirebaseArduino API.
- Example code for setting and getting float and string values in Firebase.

## Folder Structure

- [`WeatherMonitor/WeatherMonitor.ino`](WeatherMonitor.ino): Main source code for the WeatherMonitor project.
- [`libraries/`](../libraries): Contains all required Arduino libraries, including:
  - [`firebase-arduino-master`](../libraries/firebase-arduino-master): Firebase client library for Arduino/ESP8266.
  - [`Adafruit_Sensor-master`](../libraries/Adafruit_Sensor-master): Unified sensor abstraction layer.
  - [`Adafruit_BMP085_Library`](../libraries/Adafruit_BMP085_Library): Barometric pressure sensor library.
  - [`Adafruit_BusIO`](../libraries/Adafruit_BusIO): I2C/SPI abstraction.
  - [`DHT-sensor-library-master`](../libraries/DHT-sensor-library-master): DHT temperature/humidity sensor library.

## Getting Started

### Hardware Requirements

- ESP8266-based board (e.g., NodeMCU, Wemos D1 Mini)
- (Optional) Sensors supported by included libraries (BMP085/BMP180, DHT11/DHT22, etc.)

### Software Requirements

- Arduino IDE
- Install the libraries listed above (copy to your `libraries` folder or use Arduino Library Manager).

### Configuration

Edit the following lines in [`WeatherMonitor/WeatherMonitor.ino`](WeatherMonitor.ino) to match your WiFi and Firebase credentials:

```cpp
#define FIREBASE_HOST "your-firebase-host"
#define FIREBASE_AUTH "your-firebase-auth-token"
#define WIFI_SSID "your-wifi-ssid"
#define WIFI_PASSWORD "your-wifi-password"
```

### Usage

1. Open [`WeatherMonitor/WeatherMonitor.ino`](WeatherMonitor.ino) in Arduino IDE.
2. Select your ESP8266 board and port.
3. Upload the sketch.
4. Open Serial Monitor at 9600 baud to view status and Firebase interactions.


