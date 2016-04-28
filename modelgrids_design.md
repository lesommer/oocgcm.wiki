### The making of `modelgrids.py`

#### Purpose of the submodule
- same as PyDom.gridutils


#### Notes : 
 - xarrays will have standart names following : http://pycomodo.forge.imag.fr/norm.html
 - the grid placement of a given xarray.DataArray is therefore known. 
 - grid placements will be checked by the methods (implemented with decorators?)
 - keep a 2D grid version and a 3D grid version. 
 - the methods (grad, div, integrate  etc...) will return xarray.DataArray with appropriate standart names.
 - this will be implemented with decorators 
 - time dependent vertical metrics should be supported.
 - spatial intergration should be performed with [where](http://xarray.pydata.org/en/stable/indexing.html#masking-with-where)

#### Todo list

 - [ ] allow the used to specify the dtype of numpy arrays
 - [ ] clean method for infering the shape of the grids
 - [x] chunk with xarrays (is there a map overlap method ?)
 - [x] pbm with speed of executing with xarray grids
 - [ ] a clean procedure for rechunking dask grids
 - [x] a specification of boundary conditions with d_i and d_j :not needed

#### Open questions
 - [x] dealing with 2D versus 3D grids
 - [x] remove numpy grids and keep only dask grids ? : use xarray
 - [x] dask array from files instead of from arrays ? : use array
 - [ ] ambiguity between grid arrays and input/output arrays ?  
 - [  ] should output arrays  have the same type as input arrays whenever possible (numpy array, masked array, xarray.array, dask. array) ? 
