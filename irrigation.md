![irrigation_man](https://github.com/user-attachments/assets/ea409b3b-8ec8-43a3-ad81-22a2d72b45c9)

# Irrigation advisory service

The irrigation service allows for weather-informed and crop-specific irrigation scheduling which optimizes the water use and the crop yield at the same time. The underlying approach has been developed by [ICARDA ](https://icarda.org/) and within the WWCS Tajikistan project this sheet has been integrated into automatic calculations which allows to scale the service to large number of users. The full details of the algorithm would excess the level of detail of this wiki, but a conceptual description is provided as the following: 

## Plant needs based irrigation

The method behind relies on the crop specific indicators which take into account the water need at different stages of the crop growth, as well as its capability for water uptake and infiltration due to growing root depths. This water need is then combined with the estimated available moisture in the soil. This moisture availability depends strongly on past weather, hence how much rain has fallen and how much water has evaporated due to the atmospheric temperature. Using the low-cost weather stations these parameters can be derived allowing the generation of the following overview graph showing the irrigation need and state of the soil moisture. 

The irrigation is consequently advised if the soil moisture falls below a threshold soil moisture. As visible on the graph, this stage may arise quiet quickly after a irrigation in hot and arid areas of Tajikistan. In this case a renewed irrigation may not be possible due to labor scheduling or availability of water for irrigation. The user has hence to decide based on this information when she or he can apply the next irrigation. 

![irrigation](https://github.com/user-attachments/assets/eaec0aa3-f235-41ea-8f47-5024e55ecf6d)

## Irrigation service and trials in Lakhsh

The service and the overlying shiny application require the crop specification for each location where the service is provided. In addition, land specific parameters such as initial soil moisture and land area are required. The following table shows an overview of the data base with which the shiny application can interact and adjust the values. 

![irrigation_scheduling](https://github.com/user-attachments/assets/0b044d1a-6f54-425f-8aaa-1a6bf03390dc)

The irrigation service has been tested for three consecutive years (2022 - 2024) in a trial site of Lakhsh up to a total of eleven sites for comparison with traditional irrigation methods. The results demonstrate according to Caritas Switzerland a consistent two-fold increase of potato yield and a reduction of the water usage by 50%. The interaction with the farmers has been established originally through a mobile application (not part of the repository) and later on by a telegram bot, in order to improve the scalability of the approach. 



