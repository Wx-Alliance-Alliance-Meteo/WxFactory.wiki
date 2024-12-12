# Installation

## Requirements

WxFactory was built for `Python 3.11` (at least). It also requires an MPI implementation.

Python packages can be installed with the package management system of your
Linux distribution or with `pip`.  A few distribution specific instructions
are given below.

### Mandatory packages

* `numpy` Scientific tools for Python
* `scipy` Python-based ecosystem of open-source software for mathematics, science, and engineering
* `sympy` Python library for symbolic mathematics
* `mpi4py` Python interface for MPI
* `netcdf4` Python/NumPy interface to the netCDF C library (MPI version)
* `matplotlib` A python plotting library, making publication quality plots
* `pybind11` Python library to compile Python, C and cuda code and link them

### Other libraries

* `netcdf4` Library to handle netCDF files. There is an MPI version of it, if you want parallel output
* `sqlite` To be able to store solver stats.

### Optional

* `cupy`     Scientific tools on gpu for Python
* `cartopy`  A cartographic python library with matplotlib support for visualisation
* `tqdm`     Progress bar when generating matrices
* `snakeviz` A tool for visualizing profiling output

# Running WxFactory

```
# With the cubed sphere as a grid:
mpirun -n 6 ./WxFactory config/case6.ini

# With the 2D cartesian grid:
./WxFactory config/gaussian_bubble.ini
```

# Profiling WxFactory

You can generate an execution profile when running WxFactory by adding the `--profile` flag to the main command. For example:
```
mpirun -n 6 python3 ./WxFactory --profile config/case6.ini
```

This will generate a set of `profile_####.out` files, one for each launched process, that can be viewed with `snakeviz`. _You need to be able to open a browser window from the terminal to use this command_:
```
snakeviz ./profile_0000.out
```
