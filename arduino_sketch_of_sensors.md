This page includes the code for the new sensors, some problems and bugs encountered and general information relative to the programming of the weather station.

## In-detail code explanation
The code for the new test station with added sensors is based on the programm-code for the Lilygo board, which can be found in the wiki repository, under: Station>FirmwareLilygo>ttgo_sim7000g_sht30_bme280.ino
The code for the new station can be found in the wiki repository as well, under the following path:
Station>FirmwareLilygo>ttgo_sim7000g_tsl2591_GPS.ino
This paragraph goes into the different code snippets that have been added for the new sensors.



## Problems encountered during programming
- The latest versions of [arduino-esp32](https://github.com/espressif/arduino-esp32) and [SSLClientESP32](https://github.com/alkonosst/SSLClientESP32) aren't compatible anymore: The new releases of the Arduino core for the ESP32 (from version 3.0.0 onwards) are not compatible with the latest version of the SSLClientESP32 library (v2.0.3). There is a bug with a header file of the Mbed-TLS library, which is included in the following header file ssl_lib_client.h of the SSLClientESP32 library. Some workarounds have been tried, but none of them with a positive outcome yet. A bug-report has been created on the github of the SSLClientESP32 library. For now, it is advised to stick to the older version of the Arduino core for the ESP32, namely v2.0.17.