# Forecasting Workstation
##  Overview

The forecasting dashboard integrates the station monitoring service with calibrated forecasts computed using the EMOS and gEMOS routines. This service is designed to function as a simple workstation for the operational duties of the Agency for Hydrometeorology (TJHM) in Tajikistan. On the left side of the dashboard, a map displays the stations. In this example, the map includes both automatic weather stations and manual stations from TJHM, represented by square markers instead of round ones. Data from the stations are displayed in the lower-right section, where users can select different variables to view. These variables can also be visualized on the map. Additionally, key metadata for the stations can be accessed directly from the dashboard.

In the upper-right section, a meteogram displays the weather forecast for the next ten days. This meteogram shows calibrated forecasts that blend station data with global ECMWF forecasts (referred to as WWCS) and are represented in red. In these forecasts, the solid lines denote the mean estimates derived from calibrating an ensemble of ECMWF simulations. The shaded areas indicate the 66th and 95th percentile ranges of forecast uncertainty, reflecting the inherent variability in weather predictions. Observations, shown as a black line, are expected to fall within these ranges in at least 95% of cases (assuming the 95th percentile range). The spatially calibrated forecast is depicted as a color-coded raster in the background of the map. Users can click any point on the map to view location-specific forecasts based on this spatial calibration by selecting the "Map Forecast" tab in the meteogram.

The meteogram also includes precipitation forecasts, represented as blue bars showing six-hourly precipitation sums. Currently, these forecasts are derived directly from raw ECMWF data and are not yet calibrated with station data, as longer datasets are required for precipitation calibration. When measured precipitation data is available, observations will appear as additional, darker blue bars, allowing for forecast verification.

![dashboard](https://github.com/user-attachments/assets/526b3271-738b-4aa6-86ab-718eafc75c7f)

##  Weather Pictograms

The meteogram shows for each day a weather pictogram which is a summary of the average weather condition in the forecast. The identification of these pictograms follows a suite of different routines which are within the service file [process_pictos.R](https://github.com/WeatherWaterClimateServices/wwcs/blob/main/WWCS/dashboard/service/forecasts/process_pictos.R) 

. Based on a number of different physical variables and decision trees one pictogram for each hour is selected on a set of a total of 42 pictograms (see image). These hourly pictograms can then be aggregated through additional decision trees to any other temporal aggregation. In the current code the aggregation of six-hourly pcitograms and daily pictograms is implemented. The whole documentation of the decision trees is a MeteoSwiss internal document, but based on the functions described the flow can be reproduced. Also, the weather pictograms are MeteoSwiss protected files which need to be replaced with an external open set of icons and reproducing the decision trees. 

![pictograms](https://github.com/user-attachments/assets/668f64ce-15b0-4ad7-9ccf-d821d2f692a9)

##  Forecast verification

![dashboard2](https://github.com/user-attachments/assets/dd6a14cd-768e-411b-9ff9-7f1bea077d72)

## Applications
![dashboard](https://github.com/user-attachments/assets/0c1c7cb6-c680-4b9c-b839-00b282d0b7a4)
![kiosk4](https://github.com/user-attachments/assets/79ed6c03-b408-43a4-902d-08e2ba924c83)
