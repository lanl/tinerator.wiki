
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

<a name="testing"/>

## Testing
It's not clear if there's any real builtin testing within the TINerator code base.  But to get started there are a couple of smoke tests you can do before jumping into the notebooks that highlight capabilities.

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








