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

## Using Conda

The necessary packages are available from the conda-forge channel, so it should
be added to the list of default channels for easier use of the various commands

```
conda config --add channels conda-forge
conda create -n gef "python>=3.11"
conda activate gef
conda install numpy scipy sympy mpi4py matplotlib netcdf4 pybind11
# On the Science network, we need to use the already-installed MPI library:
conda install numpy scipy sympy mpi4py matplotlib netcdf4 pybind11 mpi=*=mpich
```

To be able to use NetCDF in parallel (for faster writing to disk) [Optional]

```
conda install netcdf4=*=mpi*
```

If you want the visualization capabilities of WxFactory:

```
conda install cartopy
```

To visualize profiles from python applications, install `snakeviz`:

```
conda install snakeviz
```

## Using Pip / python virtual environment

Before installing anything, you need to create a python virtual environment and activate it:
```
python -m venv [name_of_environment]
source [name_of_environment]/bin/activate
```

Install the packages
```
pip install numpy scipy sympy mpi4py matplotlib netcdf4 pybind11
```
**Note**: The `mpi4py` module requires a compiler and an MPI library. They must be available in the environment before doing the install command.


If you want the visualization capabilities of WxFactory:

```
pip install cartopy
```

To visualize profiles from python applications, install `snakeviz`:

```
pip install snakeviz
```

Once the environment is completely set up, it only needs to be activated to run WxFactory in another terminal:
```
source [name_of_environment]/bin/activate
```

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
