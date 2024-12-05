# Early Warning Map 

The automatically calibrated forecasts allow for reliable warning for unusual events which exceed a threshold that results in some sort of livelihood or health impacts. These warnings take into account the calibrated forecast uncertainty and are classified in three categories: 1) `red` / high risk = 70% of forecast probability indicates an exceedance of the threshold. 2) `yellow` / moderate risk = Between 70% and 40% of the forecast probability exceeds the threshold. 3) `green` / low risk = The probability to exceed the threshold is below 40%. These warning levels are then displayed on the map for each district (based on the spatial forecast) and for each station which is selected for a predefined warning window. 

![ews](https://github.com/user-attachments/assets/53686bcc-2cd7-4b49-abf4-ccd6f2acee0d)

The threshold for the warnings can be configured in the shiny application of the warning platform defining three different thresholds for low and three for hot levels. These can be defined for each district seperatively taking into account different impact dynamics. For each district there is also an indication of the topographic height until which the spatial forecasts are considered. By default this is set to 3000 m, assuming that there are no assets above that range that are impacted. This is important, since high elevations obviously will reduce the average temperature in a district and hence shift the forecast. 

![warning_thresholds](https://github.com/user-attachments/assets/1efe90d2-d714-43f1-ac76-b71c476fc5cc)

# Warning Verification

The accuracy of the warnings is typically measured through two key metrics: The False Alarm Ratio (FAR) and the Probability Of Detection (POD). The FAR measures the frequency of cases where a warning is issued for a threshold yet now events unfolds. The POD measures the opposite case, namely the frequency where an events has been predicted and one indeed occurred. The verification of both scores are shown in the provided figure for cold events between February - May 2022. The dashed lines show the requirements of FAR and POD set to MeteoSwiss, which are a FAR lower than 0.3 and a POD of at least 0.9. As shown in the figure these thresholds are reached by the warning service 

![far_pod_ews](https://github.com/user-attachments/assets/3d89c078-4c9b-4eb6-bb6a-b93ed17b1cf4)

# User of Warning Information
![warning_men](https://github.com/user-attachments/assets/b9ea52c2-808b-4bee-b428-8ef666c1d9c5)
