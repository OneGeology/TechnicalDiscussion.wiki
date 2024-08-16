## OGC WMS and OGC WFS APIs

As per https://github.com/OneGeology/TechnicalDiscussion/issues/102 a service (technically more than one service) now exists for Geological Survey Organizations (GSOs) to provide further information on their projects and initiatives (activities) on climate action, geohazards, and net zero.  There are currently eight WMS layers, and one WFS feature type.  With data provided by Geoscience Australia (GA) and the Geological Survey of Japan (GSJ) so far.

`BGS_Global_EN_climate_hazards_QUERY` is a standard layer that provides access to all data; it is the layer that provides the WFS feature type.

`BGS_Global_EN_climate_hazards_CLUSTER` uses a clustering algorithm to count the number of features (i.e. activities at any location) in this case for all data (not filtered).

The other six layers are also cluster layers, with each showing features filtered to how the data has been classified using the [UNDRR/ISC Hazard Information Profiles](https://www.preventionweb.net/drr-glossary/hips) (HIPs) classification scheme. <sup>Note 1</sup>

The service can be used in any client that understands the WMS/WFS API standards, such as the [OneGeology portal](https://portal.onegeology.org/OnegeologyGlobal/)

Image below shows loading the service (importing) as an external service

![2024-08-07 18 54 49 portal onegeology org 9b0a0ebf14ad](https://github.com/user-attachments/assets/a7ebb648-62c4-41b1-a11c-f97c69aad095)

Image shows the `BGS_Global_EN_climate_hazards_QUERY` and `BGS_Global_EN_climate_hazards_CLUSTER` layers together.  You can see that there are 49 activities listed for GA and 13 for GSJ.  

![2024-08-07 19 00 22 portal onegeology org 8282975365a5](https://github.com/user-attachments/assets/0396d62d-52e2-44bb-9847-63cac0287441)

Image shows the `BGS_Global_EN_HIP_Geohazards_CLUSTER` layer on OpenTopoMap backdrop. Here we can see that 14 of the GA and 11 of the GSJ activates have been classified as relating to **_Geohazards_** using the HIP classification scheme

![2024-08-08 14 51 32 portal onegeology org 02b52b9e82c9](https://github.com/user-attachments/assets/c1982f75-9ea9-4514-ba2b-506d0e512110)

Image shows the `BGS_Global_EN_HIP_Environmental_CLUSTER` layer on the Bing Road backdrop.  Here we can see that 2 of the GSJ and 17 of the GA activities have been classified as relating to _**Environmental**_ using the HIP classification scheme.

![2024-08-08 14 55 01 portal onegeology org 5de3d9466c24](https://github.com/user-attachments/assets/83211f6c-eaea-4ba0-ad7e-568210ca8b90)


Image shows `BGS_Global_EN_HIP_Extraterrestrial_CLUSTER` and `BGS_Global_EN_climate_hazards_QUERY` layers on OpenStreetMap backdrop.  You can see that there are no GSJ activities classified as belonging to the **_Extraterrestrial_** HIP class, and two for GA.

Such as for feature `PID: ga_30` a classification of  `Geomagnetic Storm (including energetic particles related to space weather, and solar flare radio blackout [R Scale])`  See https://www.preventionweb.net/understanding-disaster-risk/terminology/hips/et0002 for further details of the classifier, and see https://ogc.bgs.ac.uk/cgi-bin/OneG_ClimateAction/ows?service=WMS&request=GetFeatureInfo&version=1.3.0&layers=BGS_Global_EN_HIP_Extraterrestrial_CLUSTER&CRS=EPSG:4326&bbox=-41.973936895860334,142.36858608734326,-28.33549118471578,156.0070317984878&styles&i=50&j=50&query_layers=BGS_Global_EN_HIP_Extraterrestrial_CLUSTER&bgcolor=0xFFFFFF&width=101&height=101&format=image/png&info_format=text/html&FEATURE_COUNT=50 for the WMS GetFeatureInfo request for this feature, showing further information on the activities.

![2024-08-07 19 20 54 portal onegeology org 9f4f5225b0a9](https://github.com/user-attachments/assets/c5802971-6ffe-4e27-9f0e-f3a1e4f8bc88)

## HIP classifiers
GSJ have used one of the following HIP classifiers to describe their activities:

|HIP Term|Type|Cluster|
|--------|----|-------|
|Ash/Tephra Fall (Physical and Chemical)|Geohazards|Volcanogenic|
|Geohazards (hazard type)|Geohazards|-|
|Environmental (hazard type)|Environmental|-|
|Sea Level Rise|Environmental|Environmental Degradation|
|Volcanogenic (cluster)|Geohazards|Volcanogenic|
|Earthquake Surface Rupture, Fissures, and Tectonic Uplift/Subsidence|Geohazards|Seismogenic (Earthquakes)|

GA have used:

|HIP Term|Type|Cluster|
|--------|----|-------|
|Geohazards (hazard type)|Geohazards|-|
|Earthquake|Geohazards|Seismogenic (Earthquakes)|
|Earthquake Surface Rupture, Fissures, and Tectonic Uplift/Subsidence|Geohazards|Seismogenic (Earthquakes)|
|Tsunami|Meteorological and Hydrological|Marine|
|Wildfires|Environmental|Environmental Degradation (Forestry)|
|Tropical Cyclone (Cyclonic Wind, Rain [Storm] Surge)|Meteorological and Hydrological|Wind Related|
|Fluvial (Riverine) Flood|Meteorological and Hydrological|Flood|
|Inland Water Ways|Technological|Transportation|
|Environmental Degradation (cluster)|Environmental|-|
|Coastal Erosion and Shoreline Change|Environmental|Environmental Degradation|
|Geomagnetic Storm (including energetic particles related to space weather, and solar flare radio blackout [R Scale])|Extraterrestrial|Extraterrestrial|
|Ash/Tephra Fall (Physical and Chemical)|Geohazards|Volcanogenic|
|Sea Level Rise|Environmental|Environmental Degradation|
|Not classified|-|-|

### Notes
[1] We have introduced  pseudo classes to cater for when the activities have a broader scope than a single term. Either `(hazard type)`  or `(cluster)`

## OGC Features API

We have also configured an OGC Feature service using the `BGS_Global_EN_climate_hazards_QUERY` view of data.  This can't be used in the OneGeology portal as support hasn't yet been added for this API, but provides it's own views of data through it's HTML interface.

See below for examples:

Geoscience Australia

![2024-08-16 14 53 32 ogc bgs ac uk a75cd4c8ddff](https://github.com/user-attachments/assets/fcc78fd7-22b0-49af-b4cb-6a6dcfa6979f)

Geological Survey of Japan

![2024-08-16 14 55 20 ogc bgs ac uk 91dc346e5ce8](https://github.com/user-attachments/assets/b9a67547-4ddb-4642-a65e-063dbbf4d91a)

  