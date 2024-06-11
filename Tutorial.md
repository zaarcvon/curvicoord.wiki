# Tutorial
Here is a short tutorial on how to perform conversion from Cartesian CRS to Curvilinear CRS with this plugin.
## Input data
To perform the conversion, you need 4 initial layers - 
* **Measurements** - the actual data that you'd like to interpolate in Curvilinear CRS for the next steps. It has to be point layer.
* **Bounding polygon** - this polygon is used to determine the spatial extent of the curved body. It has to be a polygon layer.
* **Centerline** - The most important part of the algorithm.  This line is used as a reference line for the coordinate transformation. future S coordinate is along this line, and the future N coordinate is orthogonal to this line. It has to be a polyline layer.
* **Regular point grid** - The points that will be used as grid cell centre points. It has to be point layer.

The last three objects could be generated right in the CurviCoord plugin with limited functionality.

## Processing workflow
1. Specify the measurement points

2. Specify bounding polygon. You could generate it using the right panel. It is using QGIS _Concave hull (alpha shapes)_ processing algorithm with only one parameter - alpha (threshold). The bigger the alpha, the more "corner-cutted" result is obtained. The extremely small alpha could lead to the dissecting of the polygon into a series of small polygons. 

3. 









