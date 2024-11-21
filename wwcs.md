# Weather, Water and Climate Services (WWCS)
## Overview
Data from the lowcost weather stations enable the development of local and reliable weather forecasts by blending in global forecast information from the European Centre for Medium Range Weather Forecasting (ECWMF). While ECMWF offers operational forecasts at a coarser spatial model resolution, these forecasts are freely available today.  Utilizing methodologies known as post-processing, as depicted in Figure 2, these forecasts can be refined and downscaled. 

The adopted approach is known as ensemble model output statistics, a statistical multivariate model that combines raw ensemble forecast information with the observed measurement and retrains itself continuously when new data becomes available. This allows to provide a post-processed temperature forecast already two weeks after the deployment of a new station which is significantly more accurate compared to the raw forecasts as shown in the figure. Apart from correcting the biases and the daily variability, post-processing also calibrates the uncertainty of the forecast (shading) to account for inherent forecasting uncertainty. 

The adopted approach allows for the first to time to provide reliable weather forecast information in the remote valleys of Tajikistan. For example, a cold wave hitting on January 11th 2023 was anticipated ten days in advance and five days in advance with high certainty. The accuracy of the forecast was improved between 5 – 10 °C in comparison to freely available forecasts, which critically impacts decision making for crop and livelihood protection. This is particularly the case in areas of complex topography which dominates the territory of Tajikistan. 

![overview_pp](https://github.com/user-attachments/assets/ed29e144-7e33-41f2-88e1-f1c72f128777)

Post-processing can also explicitly address topographic influences and thereby provide a corrected spatial forecast at locations lacking station data. Figure 3 provides an illustration of the cold wave in January 2023 in the raw ECMWF model (left) and the spatially corrected forecast leveraging the data from all the stations and topographic features. The resulting high-resolution forecast (500 m) captures the complex valley structures. Such a refined forecast provides information in high pasture areas where early warning of extreme temperatures is critical for herding activities. The spatially corrected forecast enables also automated early warning at a district level (figure 4), where regional civil defense organizations can monitor the general warning situation in area of interest. 

![image](https://github.com/user-attachments/assets/5b9674f7-d230-4d70-a1d5-26157d85032b)

Since 2022, the project has successfully deployed 200 low-cost weather stations (by November 2024). These stations provide data and forecasts directly supporting the operational activities of the Agency for Hydrometeorology of Tajikistan. The organization now integrates this information on stations and forecasts into their daily forecasting business via a dedicated dashboard alongside the information from Hydromets’ own network. The maintenance of the stations has been successfully institutionalized with staff managing them increasingly independently.

![wwcs_home](https://github.com/user-attachments/assets/45ea4ec3-ddba-42ea-a768-106072dbc846)

Moreover, a suite of agrometeorological services has been co-developed and tested to enhance irrigation practices, offer planting and harvesting advisories, and provide early warnings for extreme heat and cold events. The impact of these services has been exemplified by a doubling of potato production at a testing site, while simultaneously reducing irrigation requirements by 30%. Similarly, advice on planting and harvesting dates has doubled women-led chickpea production, thanks to early harvest which avoided an upcoming heatwave. 

## Architecture and data flows

The following graphic illustrates the data-flow and routines that compute the WWCS in the repository. There are two key APIs that control the data-flow: One which handles the incoming station data (station_api.py) and one the delivery of services and the interaction with users (wwcs_api.py). Both use the Python FastAPI framework which allows for high-performance handling of large number of request. Particularly for the high number of incoming station data this framework has proven useful. 

The station data is stored in an MariaDB with the name Machines, see the [following](https://github.com/WeatherWaterClimateServices/wwcs/wiki/technical_solution) overview to relate to the data base structure. 

![data_flows](https://github.com/user-attachments/assets/3e8ab260-1c87-42ef-95f0-6debe131668d)
