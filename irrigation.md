![irrigation_man](https://github.com/user-attachments/assets/ea409b3b-8ec8-43a3-ad81-22a2d72b45c9)

# Irrigation Advisory Service

The irrigation advisory service enables weather-informed and crop-specific irrigation scheduling, optimizing both water usage and crop yield. This approach was developed by [[ICARDA](https://icarda.org/)](https://icarda.org/) and has been integrated into automated calculations within the WWCS Tajikistan project, allowing it to scale efficiently for a large number of users. While the full details of the algorithm exceed the scope of this wiki, a conceptual overview is provided below.

## Plant Needs-Based Irrigation

This method relies on crop-specific indicators that account for water requirements at different growth stages, as well as the crop's ability to uptake and infiltrate water based on root depth development. These water needs are combined with estimates of available soil moisture, which is heavily influenced by past weather conditions—specifically, the amount of rainfall and evaporation driven by atmospheric temperature.

Using low-cost weather stations, these parameters can be monitored, generating the following overview graph that illustrates irrigation needs and soil moisture levels.

Irrigation is advised when soil moisture falls below a defined threshold. As shown in the graph, this condition can occur rapidly after an irrigation event, particularly in the hot and arid regions of Tajikistan. In such cases, immediate re-irrigation may not be feasible due to labor constraints or limited water availability. Users must assess this information to determine the optimal timing for the next irrigation.

![irrigation](https://github.com/user-attachments/assets/eaec0aa3-f235-41ea-8f47-5024e55ecf6d)

## Irrigation Service and Trials in Lakhsh

The service, along with the underlying Shiny application, requires crop specifications for each location where it is deployed. Additionally, land-specific parameters such as initial soil moisture and land area are necessary inputs. The following table provides an overview of the database that the Shiny application interacts with to adjust values accordingly.

![irrigation_scheduling](https://github.com/user-attachments/assets/0b044d1a-6f54-425f-8aaa-1a6bf03390dc)

The irrigation service has been tested over three consecutive years (2022–2024) at a trial site in Lakhsh, expanding to a total of eleven sites for comparison with traditional irrigation methods. According to Caritas Switzerland, the results consistently demonstrate a two-fold increase in potato yield while reducing water usage by 50%. Initially, farmer interaction was facilitated through a mobile application (not included in this repository), later transitioning to a Telegram bot to enhance scalability.