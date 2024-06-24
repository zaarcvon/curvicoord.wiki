Here, we described common troubles that happened during plugin usage.
* **Input points situated on the edges of the bounding polygon haven't been assigned with SN coordinates**<br>
To avoid this behaviour, you can use **Vector geometry - Buffer ** tool from QGIS toolbox and extend the bounding polygon on the distance of 0.5 meters<br>
* **All the points have only negative or only positive N coordinate**<br>
It happens when the bounding polygon is not properly dissected on two sides. Please check that the centerline crosses the bounding polygon on two sides.

* **In some parts of the grid interpolation algorithm failed** 
![image](https://github.com/zaarcvon/curvicoord/assets/34241342/f0207714-a140-47ce-b25a-2e5f961a1c19)
_Example of failed interpolation in certain parts of the regular points grid_ <br>
The reason is an empty value (NaN) in the input points. Delete these points in the initial input file and repeat the transformation.

* **After transformation all the grid and input points are not falling into bounding polygon and deleted**<br>
Probably, input files (polygon, points, centerline, etc.) were in different projections. They must be in the same projected coordinate system

* **Centerline is not generated or generate empty layer**<br>
In the plugin, we use a GRASS processing instrument called Voronoi polygons. This instrument sometimes has limited access to a temporary folder and cannot generate temporary files. It is worth trying to use the Voronoi polygon tool from the Processing toolbox directly and specify the output file instead of a temporary file.
