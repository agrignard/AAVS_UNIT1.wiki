Welcome to the AAVS_UNIT1 Urban Rhythms wiki!
# CBD Toolkit V.1.0

## Project Info & Purpose
A Toolkit to allow people to use our simulation and data collected to analyse the Melbourne CBD to help members of the public and/or designers to enable them to learn about an issue and identify approaches for addressing them.

Developed by members of the AAVS Unit 1 team. 

## Population 
### Demographic of Melbourne CBD: 
In this section, the demographic of the City of Melbourne is extracted and compiled based on the 2021 Census from [Australian Bureau of Statistics](https://abs.gov.au/census/find-census-data/quickstats/2021/POA3000) The information has gathered various demography from gender, age, Country of origin, and Indigenous status...

In this section, the demographic of Melbourne is extracted and compiled on

### Pedestrian Behaviour: 
This data is about Pedestrian Sensor Visualisation in Melbourne CBD, an automated [ Pedestrian Counting System](https://www.pedestrian.melbourne.vic.gov.au/#date=17-11-2022&sensor=Swa31T&time=11) to better understand pedestrian activity within the municipality. The information can be used to examine how people use different city locations at different times of day to better inform decision-making and plan for the future.

### Daily Population Melbourne CBD:
The daily population is an indicator of the number of people visiting or present in our city on an average weekday and on an average weekend day. It is also an indicator of activity and growth. Link: https://www.melbourne.vic.gov.au/SiteCollectionDocuments/daily-population-estimates-summary-infographic-2019.pdf
* Weekdays：
Total Population：413,200
Residents：46,747
Outsider：366,453

* Weekends：
Total Population：276,800
Residents：46,747
Outsider：230,053

## Heat Map:
Image of temperature differences between different surfaces in the municipality
https://data.melbourne.vic.gov.au/explore/dataset/thermal-image-2012/information/


## Land Use
The following data is collected from the #Openstreetmap and edited according to #Googlemap to fill in the missing and incorrect information:
[Land Use GIS Data](https://github.com/agrignard/AAVS_UNIT1/tree/main/GAMA/MELB%20CITY/includes/GIS)

### Building:

* The building has the following types: carpark, church, construction, entertainment, mixed, park, public, residential, retail, roof, service, shelter, toilets, university, ventilation_shaf, warehouse, work
* Three main categories can be created from the building types: living places, work places, dining and entertainment places

### Network: 

* The Network has the following types: car_network, pedestrian_network, Tram_network
* Cars will use the car_network; Pedestrians will use the pedestrian_network; Trams will use the Tram_network; Bicycle can use both pedestrian_network and car_network

## Mobility 
### Mode of Transport proportion：
In this section, the mode of transport proportion of Melbourne is extracted and compiled based on [Victorian_Cycling_Strategy_2018-28.PDF](https://github.com/agrignard/AAVS_UNIT1/files/11996877/Victorian_Cycling_Strategy_2018-28.PDF). The information has gathered various modes of transport and its proportion.

* Melbourne CBD：
Private Vehicle：74%
Public Transport：18%
Walking：4%
Cycling：2%
other：3%

* Regional：
Private Vehicle：89%
Public Transport：2%
Walking：5%
Cycling：1%
other：3%

* Combined：
Private vehicle: 72%
Walking：17%
Train：5%
Cycling：2%
Tram：2%
Bus：2%
other：1%

### Energy & Emissions:
* Website to Energy use per Transport Mode in Melbourne: (https://www.ptua.org.au/myths/energy/)

To view the statistics used please see:
[Transport_EnergyUse_MEL.csv](https://github.com/agrignard/AAVS_UNIT1/files/11997779/Transport_EnergyUse_MEL.csv)

* PDF of carbon dioxide emissions for each car type https://www.ntc.gov.au/sites/default/files/assets/files/Carbon-dioxide-emissions-intensity-for-new-Australian-light-vehicles-2019.pdf

* PDF of greenhouse gas emissions by sector (incl transport) [nggi-quarterly-update-march-2022.pdf](https://github.com/agrignard/AAVS_UNIT1/files/11996847/nggi-quarterly-update-march-2022.pdf)

## Vegetation
* The data is collected from:
[Central City Urban Forest Precinct Plan 2013-2023](https://www.melbourne.vic.gov.au/SiteCollectionDocuments/UFPP_Central_City_Precinct.pdf)
[Trees, with species and dimensions (Urban Forest), City of Melbourne Open data ](https://data.melbourne.vic.gov.au/explore/dataset/trees-with-species-and-dimensions-urban-forest/information/)

[Trees As Infrastructure](https://provocations.darkmatterlabs.org/trees-as-infrastructure-1dd94e1cfedf)

* The attributes of a tree: species, family, genus, useful_life_expectancy, mature_canopy_area, plant_cost
* The category of species is divided based on different street types: 
1. Dominant species of large Deciduous Trees for Tram streets
2. Large evergreen Trees for Medians
3. Retail Core Feature Trees
4. Medium Trees for Footpaths in streets with Medians
5. Medium Trees for Footpaths in small streets and laneways
6. Large trees for “park” edges and reserves

## Community/User Engagement
Public User Values Survey: https://x4oo6rygrrg.typeform.com/to/Yl7Lng0S

## Visual Language
UI：https://docs.google.com/presentation/d/115XFUAnMqBspQIL4HLZvc1k7iZrXndn_ob5b-XhoZEw/edit#slide=id.g258b0ae037c_1_1 
* UI color: (236,102,44)
* UI color&people: (13,13,7)
* car: (231, 44, 17)
* bike: (22,121,171)
* tram: (15,135,82)
* background: (251,227,190)

groups of people:
* (237,179,140)
* (217,145,93)
* (161,106,69)
* (112,76,50)
* (13,13,7)
