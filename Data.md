Welcome to the CSL_HCMC Data!

# STRUCTURE OF DATA FOLDER

#### The Data folder includes all data needed for the CSL_HCMC project. Some terms we will use for this project:
- Model area: trips outside this area are not modeled
- Simulation area: agents are explicit simulated and visualized in this area
- Interaction area: the user can manipulate land uses and mobility modes 
<img src="https://github.com/dangbuingochan/MIT-project/blob/main/Screen%20Shot%202021-06-17%20at%2021.54.30.png?raw=true" width="300">

- Scenario 0: Model area as really is in 2021.
- Scenario 1: Model area as it is but with 2030 population.
- Scenario 2: Vision towards 2030. Approved in 2014.
- Scenario 3: Utopian Vision Autonomous resilient communities. Human scaled cities (SDMC + ARC + CS MIT ML) - 2021.


| No | Name of folder | Name of sub-folder   | Note                           | Preview   |
| :--| :------------- | :------------------- | :------------------------------| :---------|
| 1. | Scenario0      | Landuse_scenario_0   | This folder has: the shapefile land use for the model area in 2021. This shapefile includes 6 fields: (1)**TypeCode** - Classification code of land use function, (2) **LandUseTyp** - land-use type, (3) **Storey** - Maximum number of storeys, (4) **Height** = Maximum height in the planning (meter), (5) **BCR**, (6) **FAR** | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario0/LandUse_0.PNG?raw=true" width="400"> |
| 2. |  | Building_scenario_0 | This folder has: the shapefile building for model area in 2021. This layer includes 7 fields: (1) **TypeCode**, (2) **LanUseTyp**, (3) **Storey**, (4) **Heigh**, (5) **BCR**, (6) **FAR**, (7) **B_Area** - Building footprint (m2). | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario0/Building_0.PNG?raw=true" width="300"> |
| 3. |  | Roadnetwork_scenario_0 | This folder has: the shapefile road network for model area in 2021. This layer includes 5 fields: (1) **Name** - Road name, (2) **Start** - start point of road, (3) **End** - end point of road, (4) **Type** - Type of road: bridge, road, tunnel, (5) **District**. |  <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario0/RoadNetwork_0.PNG?raw=true" width="300"> |
| 4. | Scenario1 | Landuse_scenario_1; Building_scenario_1; Roadnetwork_scenario_1   | This folder has 3 shapefiles for the model area was duplicated from sceranio 0. | |
| 5. | Scenario2 | Landuse_scenario_2   | This folder has: the shapefile land use for the model area with changing in interaction area (Vision towards 2030. Approved in 2014). This shapefile includes 6 fields: (1)**TypeCode** - Classification code of land use function, (2) **LandUseTyp** - land-use type, (3) **Storey** - Maximum number of storeys, (4) **Height** = Maximum height in the planning (meter), (5) **BCR**, (6) **FAR** | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario2/LandUse_2.png?raw=true" width="300"> |
| 6. |  | Building_scenario_2 | This folder has: the shapefile building for the model area with changing in interaction area (Vision towards 2030. Approved in 2014). This layer includes 7 fields: (1) **TypeCode**, (2) **LanUseTyp**, (3) **Storey**, (4) **Heigh**, (5) **BCR**, (6) **FAR**, (7) **B_Area** - Building footprint (m2). | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario2/Building_2.PNG?raw=true" width="300"> |
| 7. |  | Roadnetwork_scenario_2 | This folder has: the shapefile road network for the model area with changing in interaction area (Vision towards 2030. Approved in 2014). This layer includes 5 fields: (1) **Name** - Road name, (2) **Start** - start point of road, (3) **End** - end point of road, (4) **Type** - Type of road: bridge, road, tunnel, (5) **District**. |  <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario2/RoadNetwork_2.PNG?raw=true" width="300"> |
| 8. | Scenario3 | Landuse_scenario_3   | This folder has: the shapefile land use for the model area with changing in interaction area (Vision towards 2030. Sasaki planning). This shapefile includes 6 fields: (1)**TypeCode** - Classification code of land use function, (2) **LandUseTyp** - land-use type, (3) **Storey** - Maximum number of storeys, (4) **Height** = Maximum height in the planning (meter), (5) **BCR**, (6) **FAR** | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario3/LandUse_3.png?raw=true" width="300"> |
| 9. |  | Building_scenario_3 | This folder has: the shapefile building for the model area with changing in interaction area (Vision towards 2030. Sasaki planning). This layer includes 7 fields: (1) **TypeCode**, (2) **LanUseTyp**, (3) **Storey**, (4) **Heigh**, (5) **BCR**, (6) **FAR**, (7) **B_Area** - Building footprint (m2). | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario3/Building_3.PNG?raw=true" width="300"> |
| 10. |  | Roadnetwork_scenario_3 | This folder has: the shapefile road network for the model area with changing in interaction area (Vision towards 2030. Sasaki planning). This layer includes 5 fields: (1) **Name** - Road name, (2) **Start** - start point of road, (3) **End** - end point of road, (4) **Type** - Type of road: bridge, road, tunnel, (5) **District**. |  <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Scenario3/RoadNetwork_3.PNG?raw=true" width="300"> |
| 11. | Bus |  |  This folder has 2 shapefiles: bus route and bus stop. Layer `BusRoute` covers all bus routes in model area. This layer includes 11 fields: (1) **BusID** - eg: bus No14 forward (14D) and backward (14V) route, (2) **NameRoute** - Name of bus route, (3) **Distance** - total length of bus route (meter), (4) **Wait_time** - Bus route interval time (minute), (5) - **Ope_Time** - Operation time of the bus route, (6) **NomalTic** - Bus route ticket price, (7) **StudentTic** - Ticket price for student, (8) **MonthlyTic** - Ticket price for month (combo), (9) **Orgs** - Organization, (10) **Time_Trip** - Route duration (minute), (11) **Total_trip** - Total trip per day. Layer `BusStop` covers all bus station in model area. This layer includes 4 fields: (1) **NameBusSto** - Name of bus stop, (2) **NameBusRou** - Name of bus route go through bus station, (3) **Address** - Address of bus station, (4) **District**. | <img src="https://github.com/CityScope/CSL_HCMC/blob/main/Data/GIS/Bus/Bus.PNG?raw=true" width="300"> |


 

