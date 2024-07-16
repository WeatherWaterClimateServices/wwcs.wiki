This page documents how to assemble the physical stations from their parts. 

Since the Lilygo T-SIM7000G board only has two 3V3 pins, three GND and one SCL and SDA, and since we need these pins for almost every sensor (the 3V3 and GND for every sensor, and the SCL and SDA for all I2C sensors), we need to chain the different sensors. In order to do this you can solder some pins to a busboard (see the image below).

![solder](uploads/756d3ad89f2d58e4a3ba79fbf11e7016/solder.jpg)

Then, if you connect a 3V3 pin of the Lilygoboard to the busboard with a jumper wire, you can connect all the other sensors that need an input of 3.3V to the pins on the same line of the busboard. When everything is connected the result looks something like this: