# Land use change

Land use change can be simulated by providing a map which indicates where the land use change and to which existing land use class, as defined in the original land use map in the General tab. So if afforestation is being simulated, where shrubland (class 1) is replaced by forest (class 2), then the land use change map should have a value of 2 in all the area where the original land use map has a value of 1. All other values can either be 0 or missing value. Using this map, the model will update the original land use map and assign the land use specific values to the new land use map (e.g. the values defined in the tables of the Vegetation and Erosion tabs). Moreover, when the Vegetation module is used, the NDVI values of the changed land use areas will be changed. As for the example of afforestation. The average NDVI of forest of the original land use map will be projected to the new forest area.

A lookup table should be created in case new land use classes are being created with respect to the original land use map. Each new land use class should get a row in this table. in the second column the related land use class of the original land use map should be indicated. This table will be used to correctly translate the NDVI and organic matter values from an existing land use class to the newly created land use class. Format should be as shown below. 

**Table 1: Vegetation cover table**

| ID | Existing land use class |
| :--- | :--- |
| -99 | 1 |
| 1 | value1 |
| etc | etc |

Leave this field empty when no new land use classes are being simulated.