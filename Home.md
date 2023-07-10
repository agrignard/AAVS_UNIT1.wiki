Welcome to the AAVS_UNIT1 Urban Rhytms wiki!
# CBD Toolkit

## Project Purpose
A Toolkit to allow people to use our simulation and data collected to analyse the Melbourne CBD to help members of the public and/or designers to help them inform their own design decisions

Variables:
1. Road Network (car, pedestrian, tram, bike, etc.)
2. Tree arrangement and placement

Items to Measure:
1. Population Number
2. Age Group
3. Nationality
4. Pollution

Constraints:
1. Budget (monetary value)
2. Energy required to power the network
3. Greenery (percentage)

Layout:
1. Click Map
2. Number slider for parameters

## Population 
### Demographic of Melbourne CBD: 
In this section, the demographic of the City of Melbourne is extracted and compiled based on the 2021 Census from [Australian Bureau of Statistics](https://abs.gov.au/census/find-census-data/quickstats/2021/POA3000) The information has gathered various demography from gender, age, Country of origin, and Indigenous status...

### Pedestrian Behaviour: 
This data is about Pedestrian Sensor Visualisation in Melbourne CBD, an automated [ Pedestrian Counting System](https://www.pedestrian.melbourne.vic.gov.au/#date=17-11-2022&sensor=Swa31T&time=11) to better understand pedestrian activity within the municipality. The information can be used to examine how people use different city locations at different times of day to better inform decision-making and plan for the future.

### External CBD Human Flow:
This data represents a tentative value of concentrated outside people who are not residents of CBD. The categories are jobholder, tourists, etc.

## Landuse
The Data is collected from the #Openstreetmap and edited according to #Googlemap to fill the missing and incorrect information
### Building:

* The building has the following types: carpark, church, construction, entertainment, mixed, park, public, residential, retail, roof, service, shelter, toilets, university, ventilation_shaf, warehouse, work
* Three main categories can be created from the building types: living places, work places, dining and entertainment places

### Network: 

* The Network has the following types: car_network, pedestrian_network, Tram_network
* Cars will use the car_network; Pedestrians will use the pedestrian_network; Trams will use the Tram_network; Bicycle can use both pedestrian_network and car_network

## Mobility: 
### Ratio of people：
In this section, the mode of transport proportion of Melbourne is extracted and compiled based on [Victorian_Cycling_Strategy_2018-28.PDF](https://github.com/agrignard/AAVS_UNIT1/files/11996877/Victorian_Cycling_Strategy_2018-28.PDF)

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
other：2%

* Combined：
Private vehicle: 72%
Walking：17%
Train：5%
Cycling：2%
Tram：2%
Bus：2%
other：1%

### Energy & Emissions
* Website to Energy use per Transport Mode in Melbourne: (https://www.ptua.org.au/myths/energy/)

LIFE-CYCLE EFFICIENCY OF TRANSPORT MODES (TRANSPORT MODE | ENERGY COMPONENT | ENERGY USE MJ/PKM)

| Transport Mode  | Energy Component | Energy Use (MJ/PKM) (low & high) |
| ------------- | ------------- | ------------- |
| Car (internal combustion)  | Operating  | 2.5 - 3.4 |
| Car (internal combustion)  | Manufacture | 0.5 - 1.0 |
| Car (internal combustion)  | Total | 3.0 - 4.4 |
| Car (electric)  | Operating  | 0.5 - 0.7 |
| Car (electric)  | Manufacture | 0.7 - 1.3 |
| Car (electric)  | Total | 1.2 - 2.0 |
| Train (Melbourne Metro)  | Operating  | 0.04 - 0.18 |
| Train (Melbourne Metro)  | Manufacture | 0.004 - 0.01 |
| Train (Melbourne Metro)  | Total | 0.05 - 0.2 |
| Bus (internal combustion)  | Operating  | 0.28 - 1.1 |
| Bus (internal combustion)  | Manufacture | 0.03 - 0.3 |
| Bus (internal combustion)  | Total | 0.3 - 1.4 |
| Bus (electric)  | Operating  | 0.06 - 0.25 |
| Bus (electric)  | Manufacture | 0.04 - 0.4 |
| Bus (electric)  | Total | 0.1 - 0.7 |
| Tram | Operating  | 0.15 - 0.6 |
| Tram | Manufacture | 0.02 - 0.17 |
| Tram | Total | 0.17 - 0.8 |
| Motorcycle | Operating  | 1.6 - 2.3 |
| Motorcycle| Manufacture | 0.2 - 0.5 |
| Motorcycle| Total | 1.8 - 2.8 |
| Bicycle| Operating  | 0 - 0 |
| Bicycle | Manufacture | 0.08 - 0.08 |
| Bicycle| Total | 0.08 - 0.08 |

* PDF of carbon dioxide emissions for each car type https://www.ntc.gov.au/sites/default/files/assets/files/Carbon-dioxide-emissions-intensity-for-new-Australian-light-vehicles-2019.pdf

* PDF of greenhouse gas emissions by sector (incl transport) [nggi-quarterly-update-march-2022.pdf](https://github.com/agrignard/AAVS_UNIT1/files/11996847/nggi-quarterly-update-march-2022.pdf)

## Vegetation:
* The data is collected from:
[Central City Urban Forest Precinct Plan 2013-2023](https://www.melbourne.vic.gov.au/SiteCollectionDocuments/UFPP_Central_City_Precinct.pdf)
[Trees, with species and dimensions (Urban Forest), City of Melbourne Open data ](https://data.melbourne.vic.gov.au/explore/dataset/trees-with-species-and-dimensions-urban-forest/information/)
* The attributes of a tree: species, family, genus, useful_life_expectancy, mature_canopy_area, plant_cost
* The category of species is divided based on different street types: 
1. Dominant species of large Deciduous Trees for Tram streets
2. Large evergreen Trees for Medians
3. Retail Core Feature Trees
4. Medium Trees for Footpaths in streets with Medians
5. Medium Trees for Footpaths in small streets and laneways
6. Large trees for “park” edges and reserves
# Visual Langage 

