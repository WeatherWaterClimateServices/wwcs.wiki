The primary service application is the station monitoring application, accessible via `[yourdomain]/map`. This application displays the status of various stations, with color-coded indicators: red for down, orange for down for over two hours, and green for running. Additionally, it shows the latest temperature measurements in order to get an overview of the situation and compare different stations. 

The current implementation also includes data from the Agency for Hydrometeorology of Tajikistan, represented by dark and light blue markers. This feature is an extension that is not included in the repository but can be controlled by defining a different `type` in the `SitesHumans.Sites` table. 

![station_map](https://github.com/user-attachments/assets/4931e624-7384-463c-bbd2-8b15a7bdcb43)

By clicking on the markers, users can view time series data for different variables. The different variables can be overlayed and shown for different time periods. The data can also be displayed as a tabled and downloaded in an .xslx format. The tab of the metadata shows the different properties of the station (loggerID, localation, altidue) etc. and maintenance provides specific information on the key variables for monitoring (battery voltage, mobile signal and the voltage of the solar panel). 

![station_monitoring_1](https://github.com/user-attachments/assets/b602e29d-2481-4fe1-b6f2-fb95cf6ca064)
![station_monitoring3](https://github.com/user-attachments/assets/ee2b0b1c-3588-4d40-a29f-a7e7987fae57)
![station_monitoring_2](https://github.com/user-attachments/assets/4a371c82-6616-4348-bfaa-00fdf7f33a16)
