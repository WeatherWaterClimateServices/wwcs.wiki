This page documents how to assemble the physical stations from their parts. 

## Busboard

Since the [Lilygo T-SIM7000G](https://www.lilygo.cc/products/t-sim7000g) board only has two 3V3 pins, three GND and one SCL and SDA, and since we need these pins for almost every sensor (the 3V3 and GND for every sensor, and the SCL and SDA for all [I2C](https://www.i2c-bus.org/) sensors), we need to chain (daisy chain) the different sensors. In order to do this you can solder some pins to a busboard (see the image below).

![solder_small](uploads/c2d4c5567877a8bcf20ec9b77f782542/solder_small.jpg){width=200 height=200px}   ![pins_small](uploads/ac6d1563feb3269a75a3e61e9d09bd55/pins_small.jpg){width=200 height=200px}

Then, if you connect a 3V3 pin of the Lilygo board to the busboard with a jumper wire, you can connect all the other sensors that need an input of 3.3V to the pins on the same line of the busboard. When everything is connected the result looks something like this:

![kabeln](uploads/2c59da6ab2df01a4ec0379d626c65317/kabeln.jpg){width=500 height=500px}

## Solar panels

To choose adequate solar panels for this project, the following points have been considered:

- for the [Lilygo T-SIM7000G](https://www.lilygo.cc/products/t-sim7000g), solar panels that have a voltage between 4.4V and 6V are recommended. If this voltage is exceeded, the board could suffer from damage (click [here](https://github.com/Xinyuan-LilyGO/LilyGO-T-SIM7000G) to see notes in README on the Github of the board).
- the solar panels should have around 4W of power, to make the whole station work.
- the solar panels should be sturdy, to be able to be fixed on the station and to resist environmental influences.

After considering these points, a relatively cheap solar panel has been chosen and purchased, one that still looked trustworthy: This is the [DEBO SOLAR 5W](https://www.reichelt.de/de/de/entwicklerboards-solarpanel-5-w-debo-solar-5w-p266039.html?r=1) from [reichelt.de](https://www.reichelt.de). Actually if no 4W solar panel would be  available, it would also be possible to use two 2W solar panels with a parallel connection.

The cable ending of the solar panel has then been cut off to be able to solder the two wires to the wire connection provided with the Lilygo board, in order to be able to connect the solar panels to the solar panel port of the board.

### Board setup
The following scheme shows which pins of the Lilygo board were used and which interfaces of the board were connected to antennas, or other cables.

![Screenshot_2024-10-27_160412](uploads/c7e486340b7be52436f4ea631381252d/Screenshot_2024-10-27_160412.png){width=50%}

### Station setup
This is a scheme of how the station was setup on the Weissfluhjoch Versuchsfeld of SLF.
![station_setup](uploads/fc1efcf5c482bf30c1881979e763e5d6/station_setup.png){width=75%}

### Test station on Weissfluhjoch

In the following section are some pictures of the test station, mounted on the Weissfluhjoch test field.

The casing with the ultrasonic distance sensor (left) and the casing with the surface IR-temperature sensor (right):

![station_grove](uploads/f69c118ccc9ad801a528b60aaf08c32a/station_grove.jpg){width=40%}
![station_mlx](uploads/5bbeeb29114afd91a033a63f81358a95/station_mlx.jpg){width=40%}

The whole station, up-close on the right:

![station2](uploads/ba68ce3a5093f65e21b6edfd66f48756/station2.jpg){width=40%}
![station_close](uploads/dac5a603408ed1633257f9c1f5595e2e/station_close.jpg){width=40%}