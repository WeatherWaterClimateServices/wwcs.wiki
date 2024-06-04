The following sensors have been tested on the Lilygo T-SIM7000G board. The Lilygoboard has no 5V output pin, so all the sensor that have an operating voltage of 5V cannot be used directly with this board, and have therefore been excluded. The approved sensors all work with 3.3V (or more).

**Snow height measurement**

Sensors approved:
- Grove Ultrasonic Distance sensor v2.0
- VL53L0X Laser rangefinder

Sensors not approved:
- HC-SR04 Ultrasonic Distance sensor: needs 5V operating voltage

**Soil Moisture measurement**

Sensors approved:
- Capacitive Soil Moisture sensor v1.2

Sensor not approved:
- Grove Moisture sensor: this is a resistive soil moisture sensor, it is not resistant to corrosion and therefore not durable for long-term outside use.

**Surface temperature measurement**
- MLX90614 Non-Contact Infrared Temperature Sensor (GY-906 IR)

**Irradiance measurement/light sensors**

Sensors approved:
- Adafruit TSL2591 - High Dynamic Range Digital Light Sensor

Sensors not approved:
- BH1750 Ambient Light sensor: measures only illuminance (Lux). It is not possible to derive irradiance from illuminance.

**Rain Gauge**

Sensors not approved:
- Class Hall Magnetic Sensor(SE054): needs 5V operating voltage

