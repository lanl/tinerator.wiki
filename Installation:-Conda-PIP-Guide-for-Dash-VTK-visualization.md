
## Table of Contents

 1. [Background](#background)
 1. [Dependencies](#dependencies)
 1. [Installation Guide](#installation)
 1. [Testing](#testing)

<a name="headers"/>

## TINerator Background and Workflow

TINerator works with various GIS related input data formats (e.g., rasters of digital elevation models (DEMs), soil maps, land use/land cover maps, etc.) to create model input for the Advanced Terrestrial Simulator (ATS).  The ATS reads this information via an ExodusII unstructured mesh with auxillary data included (e.g., face sets, material ids etc.).

So the typical workflow is something like:

 * collect GIS related data
 * load a DEM of the region of interest (map to desired standard coordinate system)
 * visualize the DEM
 * process the DEM and determine mark features of interest
   * e.g., stream networks, could be computed, or come from a given shape file
 * create a surface mesh from the DEM
   * uses meshpy, jigsaw, lagrit
   * refinement will be around requested features
 * decide on layer structure of the model
   * in most cases we just use terrain following layers
   * its possible we have different surfaces for different stratigraphic layers
 * extrude the mesh honoring the layer structure
   * we may mark layers with different material ids.
 * visualize the mesh
 * add features (face sets or element sets) to the mesh, e.g., 
   * outflow for the stream
   * depressions or sinkholes
   * well locations
 * visualize the added features
 * write the mesh (with the added features) out as an Exodus file
   * file extension is *.exo
   * file can be read directly by paraview
   * file writer is provided by SEACAS library


<a name="dependencies"/>

## Dependencies

Given the workflow there are a large number of dependencies for TINerator.  Here we try to break them down around specific parts of the workflow with idea this should help us design appropriate tests.

### Generic

  * numpy
  * boost
  * scipy
  * matplotlib
  * pandas
  * requests (generic html requests - could be for visualization or downloading data)
  * sortedcontainers
  * attrs
  * libarchive
  * h5py
  * netCDF4
  * xarray
  * datashader
  * colorcet
  * rich
  * snowy

### GIS related

  * gdal
  * geopandas
  * cartopy
  * pyepsg
  * descartes
  * richdem

### Meshing

  * meshpy
  * meshio
  * Jigsaw - needs to be installed separately (see Dockerfile)
  * Exodus (via SEACAS) - needs to be installed separately (see Dockerfile)

### Integration of Visualization with Jupyter Lab

#### vtk, vtk-dash
In the latest version the visualization uses vtk, and uses dash/jupyter-dash to integrate with Jupyter Lab.
This creates a dependence on

 * plotly
 * dash
 * dash-renderer
 * dash-html-components
 * dash-core-components
 * dash-bootstrap-components
 * jupyter-dash

and a few packages that may only be on pip.

 * vtk
 * pyvista
 * dash-vtk

#### Jupyter-Dash Setup

The jupyter-dash setup requires 

  * nodejs (version 12.x)

which may be installed on the system or through conda (I couldn't get conda stuff to work). 

Once these are installed you then need to rebuild jupyterlab

```
jupyter lab build
```

Check that it is installed:

```
jupyter labextension list
```
Should show something like

```
moulton@pn2003009 repos % jupyter labextension list
JupyterLab v3.2.9
/packages/anaconda/Anaconda3-2021.11/share/jupyter/labextensions
        jupyterlab-plotly v5.6.0 enabled OK
        @jupyter-widgets/jupyterlab-manager v3.0.0 enabled OK (python, jupyterlab_widgets)

Other labextensions (built into JupyterLab)
   app dir: /Volumes/Data/packages/anaconda/Anaconda3-2021.11/share/jupyter/lab
        jupyterlab-dash v0.4.1 enabled OK
```
<a name="installation"/>

## Installation

### Conda/PIP

### TPLs: Jigsaw and ExodusII

Daniel wrote a script that is pretty straightforward to drive the standard installation of Jigsaw and ExodusII (from SEACAS). The script is util/build-tpls.sh.  In most cases you just need to set two environment variables

```
TPL_ROOT_DIR - where you want the tpl downloads, build, and install to be located.
CONDA_PREFIX - where your conda installation is located
``` 
Run the script and as 

```
./build-tpls.sh -j -e
```

to build jigsaw and ExodusII libraries/modules. To test see the TINerator test below. 


<a name="testing"/>

## Testing
It's not clear if there's any real builtin testing within the TINerator code base.  But to get started there are a couple of smoke tests you can do before jumping into the notebooks that highlight capabilities.

### GDAL
GDAL is a translator library for raster and vector geospatial data formats. It provides a python interface, but some folks have written parts of their own interface (e.g., fiona, rasterio), which can cause some awkward problems.  We don't use fiona directly, but richdem does, so that may cause some issues.  

We don't have a good sense for what version works best with which Anaconda/python environment. But the most basic smoke test is to be able to load the module. For example, can you run

```
moulton@pn2003009 data % ipython
Python 3.8.12 | packaged by conda-forge | (default, Jan 30 2022, 23:33:09)
Type 'copyright', 'credits' or 'license' for more information
IPython 8.1.1 -- An enhanced Interactive Python. Type '?' for help.

In [1]: import osgeo.gdal

In [2]: from osgeo import ogr, gdal, gdal_array

```
It would be great if there were some tests to exercise the code too, but I haven't found them yet.

### Jupyter-Dash
To test the jupyter-dash configuration, run the ``Getting Started`` notebook from their website

```
git clone https://github.com/plotly/jupyter-dash
```

Then start jupyter lab inside the repo directory

```
cd jupyter-dash
jupyter lab 
```

From Jupyterlab, go into notebooks folder and run getting_started.ipynb (skip the step of detecting the proxy).  You should have a basic visualization inlined, and you should be able to see it separately in the browser as well.

**NOTE: I have not got jupyter-dash to start the dash server (http://127.0.0.1:8050/) when I'm on LANL VPN.**


### TINerator
With all of the above working, it's time to see if you can load the tinerator module.  Make sure you set your python path

```
   export PYTHONPATH=<TINerator_REPO_DIR>/src:${PYTHONPATH}
```

Then you should be able to load the tinerator module

```
moulton@pn2003009 data % ipython
Python 3.8.12 | packaged by conda-forge | (default, Jan 30 2022, 23:33:09)
Type 'copyright', 'credits' or 'license' for more information
IPython 8.1.1 -- An enhanced Interactive Python. Type '?' for help.

In [1]: import tinerator as tin
   ...: from tinerator import examples
OMP: Info #271: omp_set_nested routine deprecated, please use omp_set_max_active_levels instead.
```

At this point you can run JupyterLab and take a look at one of the notebooks

```
cd <TINerator_REPO_DIR>
jupyter lab
```
This will bring up jupyter lab in a web browser. You can then go into examples and try to run examples/notebooks/CaseStudy-Borden.ipynb.  This appears to be almost working (if VPN is off).  Although, it's not clear how openstreetmap affects things here, as we don't really have any location for Borden in it's metadata.  






