### The making of `modelgrids.py`

#### Purpose of the submodule
- same as PyDom.gridutils

#### General rules of coding
 - output arrays should have the same type as input arrays whenever possible
 (numpy array, masked array, xarray.array, dask. array)

#### Todo list

 - [ ] allow the used to specify the dtype of numpy arrays
 - [ ] clean method for infering the shape of the grids
 - [x] chunk with xarrays (is there a map overlap method ?)
 - [ ] pbm with speed of executing with xarray grids
 - [ ] a clean procedure for rechunking dask grids
 - [ ] specification of boundary conditions with d_i and d_j

#### Open questions
 - [ ] dealing with 2D versus 3D grids
 - [ ] remove numpy grids and keep only dask grids ?
 - [ ] dask array from files instead of from arrays ?
 - [ ] ambiguity between grid arrays and input/output arrays ?  
