I guarantee that there will be problems here.

Firstly, the folder /path/to/MudPy must be set to the environment variable "MUD".
Secondly, /path/to/MudPy/src/python must be added to the PYTHON path.

In bash, these are done using
export PYTHONPATH=$PYTHONPATH:/path/to/MudPy/src/python
export MUD=/path/to/MudPy

Next, we shall need to create python environments that contains the numpy and scipy modules (for FakeQuakes) matplotlib, pyproj, and geopandas (for visualisation), and pygmo and pandas (for the subsequent inversion).
If miniconda is installed, then this can be done using
`conda env create -f environment.yml`