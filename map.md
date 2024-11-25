The primary service application is the station monitoring application, accessible via `[yourdomain]/map`. This application displays the status of various stations, with color-coded indicators: red for down, orange for down for over two hours, and green for running. Additionally, it shows the latest temperature measurements in order to get an overview of the situation and compare different stations. 

The current implementation also includes data from the Agency for Hydrometeorology of Tajikistan, represented by dark and light blue markers. This feature is an extension that is not included in the repository but can be controlled by defining a different `type` in the `SitesHumans.Sites` table. 

![station_map](https://github.com/user-attachments/assets/196cacb8-7a45-4213-be2a-b61ca175356a)

By clicking on the markers, users can view time series data for different variables. The different variables can be overlayed and shown for different time periods. The data can also be displayed as a tabled and downloaded in an .xslx format. The tab of the metadata shows the different properties of the station (loggerID, localation, altidue) etc. and maintenance provides specific information on the key variables for monitoring (battery voltage, mobile signal and the voltage of the solar panel). 

![station_monitoring](https://github.com/user-attachments/assets/8891d16e-37aa-45a8-858b-2e21ac18da9f)
