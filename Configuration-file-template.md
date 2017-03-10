This section lists all the configuration parameters including their meaning, default values and range of valid values (when apply):

| Name | Type | Range | Default | Description |
|------|------|-------|---------|-------------|
| N_POINTS | Int | 0..MAX_INT | X | Number of points to generate |
| INPUT_FLAT_FILE | String | N/A | X | Input path and file set of points |
| INPUT_DCEL_FILE | String | N/A | X | Input path and file DCEL data |
| INPUT_GRAPH_FILE | String | N/A | X | Input path and file  Delaunay incremental algorithm  graph |
| INPUT_VORONOI_FILE | String | N/A | X | Input path and file Voronoi DCEL data |
| INPUT_GABRIEL_FILE | String | N/A | X | Input path and file Gabriel data |
| OUTPUT_FLAT_FILE | String | N/A | X | Output path and file set of points |
| OUTPUT_DCEL_FILE | String | N/A | X | Output path and file DCEL data |
| OUTPUT_GRAPH_FILE | String | N/A | X | Output path and file  Delaunay incremental algorithm  graph |
| OUTPUT_VORONOI_FILE | String | N/A | X | Output path and file Voronoi DCEL data |
| OUTPUT_GABRIEL_FILE | String | N/A | X | Output path and file Gabriel data |
| CLOSEST_POINT | Point | N/A | X | Point whose closest point must be located |
| N_ANCHORS | Integer | 0..MAX INT | X | Path and file name that contains flat set of points |
| MIN_LENGTH_EDGE | Integer | 0..MAX INT | X | Number of anchors |
| ZOOM | N/A | N/A | N/A | N/A |
| CLUSTER_SET | (Int,Int) | (0..N_POINTS,0..N_POINTS) | N/A | Number of cluster and radius |

Some of the parameters are described in detail as the description included above must be detailed: `N_ANCHORS` and `CLUSTER_SET`.

`N_ANCHORS` determines the number of initial points used to locate the closes point to a given point when it is determined using a normal triangulation (not Delaunay). The anchors are selected randomly from the set of points and the closest to the given point is used as initial point to located the closest.

`CLUSTER_SET` determines the number of set to be created and the radius of the clusters. When generating cluster set of points, the number of points specified in `N_POINTS` is distributed equally among the number of clusters and every point in each cluster will no be further than radius from the cluster center.