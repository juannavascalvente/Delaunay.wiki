This section lists all the configuration parameters including their meaning, default values and range of valid values (when apply):

| Name | Type | Range | Default | Description |
|------|------|-------|---------|-------------|
| N_POINTS | Int | 3..MAX_INT | X | Number of points to generate |
| IN_FLAT_FILE | String | N/A | X | Input path and file set of points |
| IN_DCEL_FILE | String | N/A | X | Input path and file DCEL data |
| IN_GRAPH_FILE | String | N/A | X | Input path and file  Delaunay incremental algorithm  graph |
| IN_VOR_FILE | String | N/A | X | Input path and file Voronoi DCEL data |
| IN_GABR_FILE | String | N/A | X | Input path and file Gabriel data |
| OUT_FLAT_FILE | String | N/A | X | Output path and file set of points |
| OUT_DCEL_FILE | String | N/A | X | Output path and file DCEL data |
| OUT_GRAPH_FILE | String | N/A | X | Output path and file  Delaunay incremental algorithm  graph |
| OUT_VOR_FILE | String | N/A | X | Output path and file Voronoi DCEL data |
| OUT_GAB_FILE | String | N/A | X | Output path and file Gabriel data |
| CLOSEST_POINT | Point | N/A | INVALID | Point whose closest point must be located |
| ORIGIN_POINT | Point | N/A | INVALID | Origin point in path location |
| DESTINATION_POINT | Point | N/A | INVALID | Destination point in path location |
| N_ANCHORS | Integer | 1..MAX INT | X | Path and file name that contains flat set of points |
| MIN_LENGTH_EDGE | Integer | 0..MAX INT | X | Number of anchors |
| ZOOM | N/A | N/A | N/A | N/A |
| CLUSTER_SET | (Int,Int) | (1) | N/A | Number of cluster and radius |

Some of the parameters are described in detail as the description included above must be detailed: 

* `N_ANCHORS` determines the number of initial points used to locate the closes point to a given point when it is determined using a normal triangulation (not Delaunay). The anchors are selected randomly from the set of points and the closest to the given point is used as initial point to located the closest.

* `CLUSTER_SET` determines the number of set to be created and the radius of the clusters. When generating cluster set of points, the number of points specified in `N_POINTS` is distributed equally among the number of clusters and every point in each cluster will no be further than radius from the cluster center. 

* `CLOSEST_POINT` is the point whose closest point in the set must be found. If the parameter is not set or any of its coordinates is -1 then a random point is generated each time the menu option is selected.

* `ORIGIN_POINT` and `DESTINATION_POINT` are used in path location when the user wants to find out the set of faces visited by the line departing from origin point and whose end point is the destination. If those parameters are not set or if any of their coordinates are -1 then random points are generated each time the menu option is selected.

(1)
The range of valid values of this parameter depends on `N_POINTS` because the number of clusters cannot be higher than the number of points. If `N_POINTS` is not a multiple of the number of clusters then last clusters contain 1 element less than the others.