# Forecasting Workstation
##  Overview

The forecasting dashboard is the integration the station monitoring service and the resulting calibrated forecasts that are computed with the EMOS and gEMOS routines. The purpose of this service is to function as a simple workstation for the operational duties of the Angecy for Hydrometeorology (TJHM) in Tajikistan. On the left, the map with the stations are displayed. In this example, it contains automatic weather stations and also manual stations from TJHM (square markers instead of round ones). The data from the stations are shown in the lower right, where the different variables can be selected and displayed then also on the map. Again, the key metadata of the stations can be accessed in the dashboard. 

On the upper right a meteogram of the next ten days is displayed. This meteogram shows the calibrated forecasts which blends the station data with the global ECMWF forecasts in red (named, WWCS). In this forecasts, the solid lines denotes the mean estimate of the forecasts which results from calibrating an ensemble of simulations from ECMWF. The shaded areas indicate the 66th and 95th percentile range of the forecast uncertainty which results from the inherent uncertainty of the weather forecasts. The observations, shown as a black line, should fall within these ranges at least 1/20 cases (assuming the 95th percentile range). The spatially calibrated forecast is shown in the background of the map, with the raster in different colors. By selecting a point on the map, you can also show the forecast at any location on the map based on this spatially calibrated forecast (select the map forecast tap in the meteogram)

The meteogram also shows the precipitation forecasts as blue columns for six-hourly sums. This forecasts is currently the raw ECMWF forecasts and not yet calibrated with the station data (longer time frames have to be gathered in order to correct also precipitation). For the cases where there is also the measured precipitation amounts, the obervations will also appear with another bar in a darker blue for the verification of the forecast. 

![dashboard](https://github.com/user-attachments/assets/526b3271-738b-4aa6-86ab-718eafc75c7f)

##  Weather Pictograms

![pictograms](https://github.com/user-attachments/assets/668f64ce-15b0-4ad7-9ccf-d821d2f692a9)

##  Forecast verification

![dashboard2](https://github.com/user-attachments/assets/dd6a14cd-768e-411b-9ff9-7f1bea077d72)

## Applications
![dashboard](https://github.com/user-attachments/assets/0c1c7cb6-c680-4b9c-b839-00b282d0b7a4)
![kiosk4](https://github.com/user-attachments/assets/79ed6c03-b408-43a4-902d-08e2ba924c83)
