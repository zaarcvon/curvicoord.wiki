Here is a short tutorial on how to convert Cartesian CRS to Curvilinear CRS with this plugin.
## Input data
To perform the conversion, you need 4 initial layers - 
* **Measurements** - the actual data that you'd like to interpolate in Curvilinear CRS for the next steps. It has to be point layer.
* **Bounding polygon** - this polygon is used to determine the spatial extent of the curved body. It has to be a polygon layer.
* **Centerline** - The most important part of the algorithm.  This line is used as a reference line for the coordinate transformation. future S coordinate is along this line, and the future N coordinate is orthogonal to this line. It has to be a polyline layer.
* **Regular point grid** - The points that will be used as grid cell centre points. It has to be a point layer.

The last three objects could be generated rn the CurviCoord plugin with limited functionality.

## Processing workflow
1. Specify the measurement points

2. Specify bounding polygon. You could generate it using the right panel. It uses the QGIS _Concave hull (alpha shapes)_ processing algorithm with only one parameter - alpha (threshold). The bigger the alpha, the more "corner-cutted" result is obtained. The tiny alpha could lead to dissecting the polygon into a series of small polygons. 

3. Specify centerline. You can draw the centerline by yourself, create it with other QGIS tools, or use fast generation from the plugin's main window. Here GRASS _v.voronoi.Skeleton_ processing algorithm is used. The functionality is limited, and only one parameter - smoothness is available.  
_Important note!_ This line must cross the bounding polygon defined in the previous step from two sides. The algorithm is based on the approach when all the space around the centerline is divided on the right and left sides (with positive and negative N coordinates, respectively).

4. Specify regular points grid. You can create it yourself or use fast generation from the plugin's main window. The quick way to get the extent from the bounding polygon and define point spacing is to have it equal to the interpolated raster.

5. Transformation. Before this step, it is necessary to specify output files. 
_Important note!- These files must be kept from QGIS as it can corrupt all the transformations.
There are two options for saving transformed date depending on how you will use them later.  First option - "Coordinates - XY, attributes - SN" This option is good if you perform interpolation in CurviCoord plugin or use python console and python packages.
Another option is "Coordinates - SN, attributes - XY". In this case, original SN coordinates will be replaced with transformed SN coordinates, and XY coordinates will remain in attribute columns. In this case, when opening the file in QGIS or other GIS software, all the points appear in the "flattened" mode in the centre of the coordinate grid (0,0). 
This option is helpful if you perform interpolation using classical QGIS methods. 















