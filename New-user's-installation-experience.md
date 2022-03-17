## Clone `tinerator` repository

`git clone git@github.com:lanl/tinerator.git`

## Locally build Jigsaw and ExodusII

Minimal environment needed 

`conda create -n tpls -c conda-forge python=3.8 numpy scipy cmake gfortran hdf5 netcdf4`

`conda activate tpls`

Use tool in `tinerator`:

`cd tinerator/util/tpls`

Set some environment variables needed by the tool:

`export CONDA_PREFIX=<path to miniconda>`

`export TPL_ROOT_DIR=<parent repo directory>/tinerator/util/tpls`

Build jigsaw

`./build-tpls.sh -j`

Build ExodusII

`./build-tpls.sh -e`

## Create local conda environment with *most* needed packages

The following took me awhile (~1hr) to solve the environment, but it got there.

```
conda create -n tinerator -c conda-forge python=3.7 numpy boost scipy matplotlib pandas \
requests sortedcontainers attrs libarchive h5py netCDF4 xarray datashader colorcet rich \
gdal geopandas cartopy pyepsg descartes richdem \
meshpy meshio \
vtk \
plotly jupyter-dash
```

Issues:

 - `import osgeo.gdal` does not work, get [error described here](https://gis.stackexchange.com/questions/316682/gdal-installation-on-mac-osx-via-conda-fails-linked-due-to-libpoppler-and-font)
