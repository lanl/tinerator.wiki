## TINerator Background and Requirements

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

 
## Dependencies

Given the workflow there are a large number of dependencies for TINerator.  Here we try to break them down around specific parts of the workflow with idea this should help us design appropriate tests.

### 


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













# 