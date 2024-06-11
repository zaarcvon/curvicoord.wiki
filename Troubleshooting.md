Here, we described common troubles that happened during plugin usage.
* **Grid points situated on the edges of the bounding polygon haven't been assigned with SN coordinates**<br>
To avoid this behaviour, you can use **Vector geometry - Buffer ** tool from QGIS toolbox and extend the bounding polygon on the distance of 0.5 meters<br>
* **All the points have only negative or only positive N coordinate**<br>
It happens when the bounding polygon is not properly dissected on two sides. Please check that the centerline crosses the bounding polygon on two sides. 




