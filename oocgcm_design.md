### Overall architecture of oocgcm

#### Existing submodules

 - `modelgrids`: deals with operations that require information on the grid
       - differential operators
       - integration on surfaces, in volumes

 - `datasets` : provide tools for more easily creating xarrays out of a netcdf
 database stored on a machine

#### Other methods to organize
 - a module with the time filters
 - a module with the spatial filters
 - a module with the combined space-time analyses (inc. eofs)
 - ...
