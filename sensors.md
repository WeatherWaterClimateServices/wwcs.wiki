The following sensors have been tested on the Lilygo T-SIM7000G board. The Lilygoboard has no 5V output pin, so all the sensor that have an operating voltage of 5V cannot be used directly with this board. However, they were still tested as the custom boards have a 5V pin. On the Lilygo board, the VIN_5V pin gives a 5V output when it's connected to a power supply via the USB-C port. More testing has been done anyways on the sensors that work with a 3.3V power supply. The prices of the sensors can vary depending on the website on which they are purchased. The prices listed below correspond to the sensors ordered in Switzerland from these two websites: [Conrad](https://www.conrad.ch/) and [Makersportal](https://makersportal.com/shop?tag=Sensors) .

## Snow height measurement
* ✓ Sensors approved:
     - Grove Ultrasonic Distance sensor v2.0, [Datasheet](https://files.seeedstudio.com/wiki/Grove_Ultrasonic_Ranger/res/Grove-Ultrasonic_Ranger_WiKi.pdf). Next steps: test temperature dependency of distance measurement in the cold lab (temperature dependency of sound travel velocity and of the measuring unit). If established necessary, correct the distance measurement with temperature measurement of BME280 sensor. Price: CHF 5.65
     - VL53L0X Laser rangefinder, [Datasheet](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.st.com/resource/en/datasheet/vl53l0x.pdf&ved=2ahUKEwis_aTS-8GGAxWc_rsIHReqAT8QFnoECBIQAQ&usg=AOvVaw2D772P0Ms66VJ7lbKKynB-). Next steps: same as for Grove ultrasonic distance sensor. Price: $10.00.
   - HC-SR04 Ultrasonic Distance sensor: needs 5V operating voltage. [Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) . Price: $6.00

## Soil Moisture measurement
* ✓ Sensors approved:
    - Capacitive Soil Moisture sensor v1.2, [Datasheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/2107/SEN0193_Web.pdf). Next steps: test the sensor in soil. Price: $8.00

* ✘ Sensor not approved:
   - Grove Moisture sensor: this is a resistive soil moisture sensor, it is not resistant to corrosion and therefore not durable for long-term outside use. Price: CHF 4.90

## Surface temperature measurement
* ✓ Sensors approved:
   - MLX90614 Non-Contact Infrared Temperature Sensor (GY-906 IR), [Datasheet](https://cdn-reichelt.de/documents/datenblatt/A300/SEN-IR-TEMP_MANUAL_2022-04-27.pdf). Next steps: calibrate the 'Ambient measurement' of the sensor with a separate precise thermometer. Price: $18.00

## Irradiance measurement/light sensors
* ✓ Sensors approved:
    - Adafruit TSL2591 - High Dynamic Range Digital Light Sensor, [Datasheet](https://cdn-shop.adafruit.com/datasheets/TSL25911_Datasheet_EN_v1.pdf). Next steps: Oversaturate the sensor by placing it perpendicularly to the sunbeam to get the highest measurable value (full spectrum and IR) (already done). Test how many layers of obscuring are needed to not reach oversaturation of the measurement unit in full sunlight (already done). Calibrate the sensor using simultaneous irradiance measurements of a weather station. Correct for the temperature dependency of the measurement (in the cold lab? How is it possible to have the exact same light source inside the lab and outside -> build a black box with a hole for a light?). Price: CHF 16.95

* ✘ Sensors not approved:
   - BH1750 Ambient Light sensor: measures only illuminance (Lux). It is not possible to derive irradiance from illuminance. Price: $6.00

## Rain Gauge
* ✓ Sensors approved:
    - Class Hall Magnetic Sensor(SE054): needs 5V operating voltage. [Datasheet](https://asset.conrad.com/media10/add/160267/c1/-/en/001485327DS01/datenblatt-1485327-iduino-1485327-hallsensor-passend-fuer-einplatinen-computer-arduino-1-st.pdf) . Price: CHF 2.45


## Documentation of problems encountered:
- I2C address conflict between VL53V0X and TSL2591: This sensor uses the I2C address 0x29, same as for the TSL2591 sensor. As opposed to the TSL2591 sensor where the address is fixed, for the VL53L0X the I2C address can be changes in software. After changing the address of the VL53L0X sensor (for example to 0x30) and after checking that the address was successfully changes thanks to an I2C address-scanner sketch, this sensors still fails to initialize when connected when the TSL2591 is also connected to the board. After many tries (for example after changing the I2C address in the header files, or using the XSHUT-pin to shut down the sensor while before initializing it with a different address), we decided to give up using this sensor, as we already have other two ultrasonic sensors that measure the distance. However, an advantage of using a laser sensor to measure snow height is that the sensor could have been placed in a protective glass casing, without influencing the distance measurement. The ultrasonic distance sensor can't be placed in a protective casing, otherwise it will measure the lid of the casing instead of the surface. The problem persisted also when both sensors where connected to the board, and when the VL53V0X was initialized before the TSL2591 (within the sketch, the code for the initialization of the VL53L0X was placed before the initialization of the TSL2591). The only way that has been found to make them work together was when the TSl2591 was connected to the board only after the VL53L0X was initialized. Clearly, this is only a temporary solution for testing and is not compatible with a working weather station, since every time the station boots up to take measurements, the sensors are again initialized (within the setup() function of the sketch). An option would be to find a function that shuts down the TSL2591 (something similar to the XSHUT-pin of the VL53L0X) during the initialization of the VL53L0X. Such function has yet to be found. This is the reason the VL53L0X sensor was excluded from the final selection of sensors that could be implemented in the future.

