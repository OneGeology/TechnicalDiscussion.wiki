As per https://github.com/OneGeology/TechnicalDiscussion/issues/102 a service now exists for Geological Survey Organizations (GSOs) to provide further information on their projects and initiatives (activities) on climate action, geohazards, and net zero.  There are currently eight WMS layers, and one WFS feature type.  With data provided by Geoscience Australia (GA) and the Geological Survey of Japan (GSJ) so far.

`BGS_Global_EN_climate_hazards_QUERY` is a standard layer that provides access to all data; it is the layer that provides the WFS feature type.


`BGS_Global_EN_climate_hazards_CLUSTER` uses a clustering algorithm to count the number of features (i.e. activities at any location) in this case for all data (not filtered).

The other six layers are also cluster layers, with each showing features filtered to how the data has been classified using the [UNDRR/ISC Hazard Information Profiles](https://www.preventionweb.net/drr-glossary/hips) (HIPs) classification scheme.


