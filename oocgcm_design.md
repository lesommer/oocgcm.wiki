### Overall architecture of oocgcm

#### Existing submodules

 - `modelgrids`: tools for all the operations that require information on the
 grid
       - differential operators
       - integration on surfaces, in volumes

 - `datasets` :  tools for more easily creating xarrays out of a netcdf
 database stored on a machine. This module should provide tools for building
 easily wildcards for a particular dataset.

#### Other methods to organize
 - a module with the time filters
 - a module with the spatial filters
 - a module with the combined space-time analyses (inc. eofs)
 - a folder with examples : .py and .pynb 
 - ...
