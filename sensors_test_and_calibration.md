---
title: Sensors test and calibration
---

## Capacitive soil moisture sensor:
This sensor was tested indoors at ambient temperature as well as completely submerged in water, to determine the minimum and maximum possible measured values (considering ambient air has a certain value of relative humidity). This would provide a sort of calibration of the sensor, as the later taken measurements are put into a range between the lowest (air) and the highest (water) measurement. After some time testing the sensor (optimizing the code snippet and integrating it in the weather station program), the sensor started measuring increasingly lower values, until the point it only measured a moisture value of 0. The exact same thing happened to the other identical capacitive soil moisture sensor I was using. After some investigating, it was clear that the problem lies in a defective/loose contact of the cable’s connection to jumper wires.  Some twisting of the wires’ connections made the sensor measure increasingly higher moisture values. In conclusion, if the cables’ endings/connections can’t be replaced by hand, it is advised not to use this type of sensor for this project. 

## Solar radiation sensor (TSL2591)
### Darkened foil on transparent casing of TSL2591
As the light sensor TSL2591 is primarily designed for indoor use, it tends to rapidly oversaturate when placed outside in direct sunlight. To be able to measure even outdoors in direct sunlight, a dark transparent foil was placed on the inside of the transparent lid of the casing for the TSL2591 sensor. For this purpose, we used blocking foil for car windows. To find out how many layers of obscuring foil were necessary, the full spectrum measurements were first transformed into a percentage (between 0 and the oversaturated value, which is 37889). Several measurements were then taken with increasing layers of obscuring foil, providing an average percentage of measured solar radiation per number of foil layers.

![Foil_plot](uploads/388cd46037342298d9597fefacf86b74/Foil_plot.png "TITOLO"){width=75%}

As the first foil layer already reduced the measured solar radiation by approximately 60%, we decided that one foil layer was sufficient. 
The foil layer was placed on the transparent lid of the enclosure for the sensor, secured with double-sided tape.
