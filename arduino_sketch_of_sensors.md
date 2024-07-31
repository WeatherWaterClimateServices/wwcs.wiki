This page includes the code for the new sensors, some problems and bugs encountered and general information relative to the programming of the weather station.

## TSL2591 solar irradiance sensor


## Problems encountered during programming
- The latest versions of [arduino-esp32](https://github.com/espressif/arduino-esp32) and [SSLClientESP32](https://github.com/alkonosst/SSLClientESP32) aren't compatible anymore: The new releases of the Arduino core for the ESP32 (from version 3.0.0 onwards) are not compatible with the latest version of the SSLClientESP32 library (v2.0.3). There is a bug with a header file of the Mbed-TLS library, which is included in the following header file ssl_lib_client.h of the SSLClientESP32 library. Some workarounds have been tried, but none of them with a positive outcome yet. A bug-report has been created on the github of the SSLClientESP32 library. For now, it is advised to stick to the older version of the Arduino core for the ESP32, namely v2.0.17.