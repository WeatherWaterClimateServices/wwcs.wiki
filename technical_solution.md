# System overview
The technical solution presented here only covers the automated meteorological measurements, not the manual measurements, not the dissemination activities or any other activities.

The system is made of inexpensive, small Automatic Weather Stations (AWS), a database to store all the collected data, a server-side system to handle the measured data and some services developed with this data. All these components are hosted in a [gitlab repository](https://code.wsl.ch/bavay/wwcs).

# detailed description
## Automatic Weather Stations
These stations are based on an [ESP32](https://en.wikipedia.org/wiki/ESP32) module associated with various sensors, hosted in a weatherproof box and powered by a solar panel and some rechargeable batteries. The design is open hardware and is found in the repository under Station/MainboardDesign. The firmware is open source and is also hosted in the repository.

## Database schema
The schema hosts both the manual measurements and the AWS data as well as the setup of meeting with local participants, but extracting the AWS-only components is easily achieved. It is based on a MySQL database engine.

## Server side components

## Services
