### The making of `grids` modules

#### Purpose of the submodule
- same as PyDom.gridutils


#### Notes : 
 - xarrays will have standart names following : http://pycomodo.forge.imag.fr/norm.html
 - the grid placement of a given xarray.DataArray is therefore known. 
 - grid placements will be checked by the methods (implemented with decorators?)
 - keep a 2D grid version and a 3D grid version. 
 - the methods (grad, div, integrate  etc...) will return xarray.DataArray with appropriate standart names. this will be implemented with decorators. 
 - time dependent vertical metrics should be supported (key for NEMO with vvl). not clear yet whether this should be the default case. 
 - spatial integration should be performed with [where](http://xarray.pydata.org/en/stable/indexing.html#masking-with-where)


