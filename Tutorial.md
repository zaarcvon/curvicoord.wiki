Here is a short tutorial on how to convert Cartesian CRS to Curvilinear CRS with CurviCoord plugin.
# Transformation
## Input data
To perform the conversion, you need four initial layers - 
* **Measurements** - point layer. The actual data that you'd like to interpolate in Curvilinear CRS for the next steps. 
* **Bounding polygon** - polygon layer. This polygon is used to determine the spatial extent of the curved body.
* **Centerline** - polyline layer. The most important part of the algorithm.  This line is used as a reference line for the coordinate transformation. future S coordinate is along this line, and the future N coordinate is orthogonal to this line. 
* **Regular point grid** - point layer. The points that will be used as grid cell centre points.

![image](https://github.com/zaarcvon/curvicoord/assets/34241342/c9a14c95-1578-46f4-9cb5-383cf0fd23df)
_Example of the four necessary layers_<br>
All the layers have to be in the same projected coordinate system.<br>
The last three objects could be generated from the CurviCoord plugin with limited functionality.

## Processing workflow
1. Specify the measurement points <br>
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/38959a39-f0cc-424d-8172-5baf3ae04cd7)

2. Specify bounding polygon. You could generate it using the right panel. It uses the QGIS _Concave hull (alpha shapes)_ processing algorithm with only one parameter - alpha (threshold).  <br>
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/bf58b20d-8f2c-403d-a9f2-5d30ab7e2c14)


The bigger the alpha, the more "corner-cutted" result is obtained. The tiny alpha could lead to dissecting the polygon into a series of small polygons.
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/064886b9-bebd-4b75-a1f1-b47481147a51)
_Example of polygons with different parameter alpha_ <br>

3. Specify centerline. You can draw the centerline by yourself, create it with other QGIS tools, or use fast generation from the plugin's main window. Here GRASS _v.voronoi.Skeleton_ processing algorithm is used. The functionality is limited, and only one parameter - smoothness is available.  <br>
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/7f7fb218-f2cc-41b1-9050-be5898028e1c)


_Important note!_ This line must cross the bounding polygon defined in the previous step from two sides. The algorithm is based on the approach when all the space around the centerline is divided on the right and left sides (with positive and negative N coordinates, respectively).

![image](https://github.com/zaarcvon/curvicoord/assets/34241342/ccb37c67-a930-40c8-94cc-3d91c5ebf15e)
_Example of good centerline that crosses polygon and bad one that stops on the border_ <br>

4. Specify regular points grid. You can create it yourself or use fast generation from the plugin's main window. The quick way to get the extent from the bounding polygon and define point spacing is to have it equal to the interpolated raster.
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/fc686696-4dee-4dc4-ac39-cbdf0dd70020)


5. Transformation. Before this step, it is necessary to specify output files. 
_Important note!- These files shouldn't be currently uploaded in the QGIS project as it can corrupt all the transformations.
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/e73f3391-f194-48dc-a100-54ff3d3b66c1)

There are two options for saving transformed data, depending on how you use it later.  The first option - is "Coordinates - XY, attributes - SN" This option is good if you perform interpolation in the CurviCoord plugin or use the Python console and Python packages.
Another option is "Coordinates - SN, attributes - XY". In this case, original SN coordinates will be replaced with transformed SN coordinates, and XY coordinates will remain in attribute columns. In this case, when opening the file in QGIS or other GIS software, all the points appear in the "flattened" mode in the centre of the coordinate grid (0,0). 
This option is helpful if you perform interpolation using classical QGIS methods. 

# Interpolation














