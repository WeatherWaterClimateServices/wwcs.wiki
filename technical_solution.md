# System overview
The technical solution presented here only covers the automated meteorological measurements, not the manual measurements, not the dissemination activities or any other activities.

The system is made of inexpensive, small Automatic Weather Stations (AWS), a database to store all the collected data, a server-side system to handle the measured data and some services developed with this data. All these components are hosted in a [gitlab repository](https://code.wsl.ch/bavay/wwcs).

# detailed description
You can find an [abstract](https://meetingorganizer.copernicus.org/EMS2022/EMS2022-476.html) that was prepared for the [European Meteorological Society Annual Meeting 2022](https://www.emetsoc.org/events/event/ems-annual-meeting-2022/).

## Automatic Weather Stations
These stations are based on an [ESP32](https://en.wikipedia.org/wiki/ESP32) module associated with various sensors, hosted in a weatherproof box and powered by a solar panel and some rechargeable batteries. The design is open hardware and is found in the repository under Station/MainboardDesign. The firmware is open source and is also hosted in the repository.

## Database schema
The schema hosts both the manual measurements and the AWS data as well as the setup of meeting with local participants, but extracting the AWS-only components is easily achieved. It is based on a MySQL database engine. The schema has several goals:
+ safeguarding all data sent to the system as much as possible, including malformed data. This is achieved by storing the raw data in a temporary table before attempting to parse it and then either storing the parsed data in the final table or moving it to a "rejected" table.
+ decoupling the data logger from the measurement location. This is achieved by the "MachineAtSite" table that matches data loggers with deployment sites. If a data logger has to be repaired, it will then simply be replaced by another one and repaired in the lab. It can later be redeployed to another location.
+ offering a very simple (here even simplistic) schema to access the data. The measured fields are fixed, so queries are simple although it is well known that this kind of schema lacks flexibility. The rational is to expand (and complexify) this part of the schema later, when needed and when the project will have moved further.
+ establishing a parallel between the automatic measurements and the manual ones. Therefore the manual measurements tables are very similar, which helps in building queries that can work on both kinds of data.

![database schema](uploads/1febfca0420d76f15f2a4eed7fd4167d/WWCS_Database.drawio.png)


## Server side components

## Services
