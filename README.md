# Simple Logger

Simple Logger is a small Arduino/PlatformIO project for ESP32 boards that prefixes serial log messages with the current date and time. The device connects to Wi-Fi, synchronizes its clock from an NTP server, and prints timestamped messages such as:

```text
2026-07-03 14:05:09 Hello, World!
```

## Features

- ESP32 Arduino project configured for the `nodemcu-32s` board.
- Wi-Fi connection setup before logger initialization.
- NTP time synchronization through `pool.ntp.org`.
- Lightweight `Logger` class that returns timestamped `String` messages.
- Fallback behavior that returns the original message if local time cannot be read.

## Project structure

```text
.
├── include/
│   └── Credentials.h          # Wi-Fi SSID and password used by the sample app
├── lib/
│   └── simple_logger/
│       ├── simple_logger.cpp  # Logger implementation
│       └── simple_logger.h    # Logger API and NTP constants
├── src/
│   └── main.cpp               # Example ESP32 sketch
├── docs/                      # Screenshot of the current implementation
└── platformio.ini             # PlatformIO environment configuration
```

## Requirements

- [PlatformIO](https://platformio.org/) installed locally, or the PlatformIO extension for Visual Studio Code.
- An ESP32 development board compatible with the `nodemcu-32s` PlatformIO target.
- A Wi-Fi network with internet access so the board can reach the configured NTP server.
- USB cable and serial drivers for your ESP32 board.

## Configuration

### Wi-Fi credentials

Update `include/Credentials.h` with the SSID and password for your network:

```cpp
struct {
    const char* ssid = "YOUR_WIFI_NAME";
    const char* password = "YOUR_WIFI_PASSWORD";
} credentials;
```

> **Security note:** avoid committing real Wi-Fi credentials to source control. For shared projects, replace this file with a local-only example or add the real credentials file to `.gitignore`.

### Time settings

The logger's NTP settings are defined in `lib/simple_logger/simple_logger.h`:

```cpp
const char* ntpServer = "pool.ntp.org";
const long gmtOffset_sec = 10800;
const int daylightOffset_sec = 0;
```

Change `gmtOffset_sec` and `daylightOffset_sec` to match your local timezone and daylight-saving requirements. For example, UTC uses `gmtOffset_sec = 0`.

## Build and upload

From the repository root, run:

```bash
pio run
pio run --target upload
pio device monitor
```

The serial monitor is configured for `115200` baud in `platformio.ini`.

## Usage

Create a `Logger` instance, initialize it after Wi-Fi is connected, and wrap messages with `logg()` before printing or forwarding them:

```cpp
#include <Arduino.h>
#include <WiFi.h>

#include "Credentials.h"
#include "simple_logger.h"

Logger logger;

void setup() {
  Serial.begin(115200);
  // Connect to Wi-Fi here.
  logger.init();
}

void loop() {
  Serial.println(logger.logg("Hello, World!"));
  delay(1000);
}
```

The included `src/main.cpp` demonstrates the complete flow:

1. Start the serial port.
2. Connect to Wi-Fi using `include/Credentials.h`.
3. Initialize NTP time through `Logger::init()`.
4. Print a timestamped message once per second.

## Current implementation

![Implementation screenshot](docs/Screenshot%20from%202023-02-08%2016-11-35.png)

## Troubleshooting

- **The device stays in the Wi-Fi connection loop:** confirm the SSID and password in `include/Credentials.h`, and verify that the ESP32 is within range of the access point.
- **No timestamp appears:** make sure the ESP32 has internet access and can reach `pool.ntp.org`.
- **Timestamp uses the wrong timezone:** update `gmtOffset_sec` and `daylightOffset_sec` in `lib/simple_logger/simple_logger.h`.
- **Serial output is unreadable:** ensure your serial monitor is set to `115200` baud.

## Notes for future improvements

- Move secrets out of committed source files and provide a `Credentials.example.h` template.
- Rename `logg()` to `log()` or `format()` for a clearer public API.
- Add a timeout to `Logger::init()` so startup cannot block forever if NTP is unavailable.
- Add automated checks or tests for timestamp formatting logic.
