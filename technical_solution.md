# System overview
The technical solution presented here only covers the automated meteorological measurements, not the manual measurements, not the dissemination activities or any other activities.

The system is made of inexpensive, small Automatic Weather Stations (AWS), a database to store all the collected data, a server-side system to handle the measured data and some services developed with this data. All these components are hosted in a [gitlab repository](https://code.wsl.ch/bavay/wwcs).

# detailed description
You can find an [abstract](https://meetingorganizer.copernicus.org/EMS2022/EMS2022-476.html) that was prepared for the [European Meteorological Society Annual Meeting 2022](https://www.emetsoc.org/events/event/ems-annual-meeting-2022/).

## Automatic Weather Stations
These stations are based on an [ESP32](https://en.wikipedia.org/wiki/ESP32) module associated with various sensors, hosted in a weatherproof box and powered by a solar panel and some rechargeable batteries. The design is open hardware and is found in the repository under Station/MainboardDesign. The firmware is open source and is also hosted in the repository.

<!---![wwcs-board__2_](uploads/e14746c9a71a7227551538a29db0cc1b/wwcs-board__2_.jpg)--->
<img src="uploads/e14746c9a71a7227551538a29db0cc1b/wwcs-board__2_.jpg" width="40%" height="40%" alt="Latest version of the custom designed board">

The board has a [SIM card](https://en.wikipedia.org/wiki/SIM_card) holder in order to be able to send the measured data to the data repository, some onboard storage so if there is no data transfers for a while, the acquired data won't be lost and an [I2C bus](https://en.wikipedia.org/wiki/I%C2%B2C).

The I2C bus is used to communicate with the sensors. The current version of the board has two temperature sensors (one in the enclosure, the other one outside to measure the air temperature), two relative humidity sensors (similarly to the temperature sensor), one air pressure sensor and the voltage of the battery and of the solar panel. After an experimental deployment next to a high quality AWS, a commercial radiation shield has been installed on the air temperature sensor, since low costs shields (such as 3D printed) did not manage to properly shield the sensor from radiative heating.

## Firmware flashing tool
The AWS is controlled by an embedded firmware that is customized for the board that is targeted, for the mobile internet providers, etc Therefore it is important that those deploying the AWS can easily update or change the firmware. In order to streamline and foolproof the flashing process, a graphical tool has been developed that offers a few options to customize the firmware and then handles the whole flashing process. This cross platform tool is written in Python and [Qt](https://www.qt.io/qt-for-python).

<!---![Flashing tool "Flashgordon"](uploads/d79ea830e73af7d5efae2f1a8cbccbcb/flashgordon.jpg)--->
<img src="uploads/d79ea830e73af7d5efae2f1a8cbccbcb/flashgordon.jpg" width="30%" height="30%" alt="Flashgordon flashing tool screenshot">

## Database schema
The schema hosts both the manual measurements and the AWS data as well as the setup of meeting with local participants, but extracting the AWS-only components is easily achieved. It is based on a MySQL database engine. The schema has several goals:
+ safeguarding all data sent to the system as much as possible, including malformed data. This is achieved by storing the raw data in a temporary table before attempting to parse it and then either storing the parsed data in the final table or moving it to a "rejected" table.
+ decoupling the data logger from the measurement location. This is achieved by the "MachineAtSite" table that matches data loggers with deployment sites. If a data logger has to be repaired, it will then simply be replaced by another one and repaired in the lab. It can later be redeployed to another location.
+ offering a very simple (here even simplistic) schema to access the data. The measured fields are fixed, so queries are simple although it is well known that this kind of schema lacks flexibility. The rational is to expand (and complexify) this part of the schema later, when needed and when the project will have moved further.
+ establishing a parallel between the automatic measurements and the manual ones. Therefore the manual measurements tables are very similar, which helps in building queries that can work on both kinds of data.

![database schema](uploads/1febfca0420d76f15f2a4eed7fd4167d/WWCS_Database.drawio.png)

## Server side components

## Client side components
There is a mobile application to get irrigation data from the users: when a field is irrigated, the amount of water can be declared in the app so it will be saved into the database.
<!---![Screenshot_2022-08-25-13-26-57-460_com.example.irrigationmanager](uploads/e3278ac66eda13e68dfb16a3a566d494/Screenshot_2022-08-25-13-26-57-460_com.example.irrigationmanager.jpg)--->
<img src="uploads/e3278ac66eda13e68dfb16a3a566d494/Screenshot_2022-08-25-13-26-57-460_com.example.irrigationmanager.jpg" width="10%" height="10%" alt="Kiosk for dissemination">

A channel to distribute the results is provided by kiosks, installed at the cooperatives. 
<!---![Dissemination](uploads/277219e93ca62fd4ee17841f8528d4ad/Dissemination.jpg)--->
<img src="uploads/277219e93ca62fd4ee17841f8528d4ad/Dissemination.jpg" width="30%" height="30%" alt="Kiosk for dissemination">


## Services

