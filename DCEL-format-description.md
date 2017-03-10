The DCEL stands for Doubly-connected edge list. It is a very efficient data structure that allows to store the surface division of a plane into figures (triangles in case of triangulations). This data structure is very efficient as it allows to access data in almost constant time and allows to build figures such triangulations very efficiently.

The DCEL data stores information about all the points, edges and faces of the triangulation in vectors so the access to any of them is almost constant. Once recovered the data (a point, edge or face) some operations that could take a lot of time can be accessed also in almost constant time. i.e. neighbors points of a given point can be obtained by just checking the edges departing from that point.

The information stored for every element of the DCEL is described below:
* For every point, the data stored are the point coordinates (X and Y) and the id of one of the edges departing from that point (any of the edges). 
* For every edge the data stored is the origin point ID, twin edge ID, previous edge ID, next edge ID and the faces ID where this edge falls into.
* Every face stores the ID of one of the edges in that face.

The key of this format is the information stored in the edges. The image depicted below illustrates the information:

![](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/dcel.png)

For every edge, the DCEL stores information about neighbors edges (previous, next and twin) and this allows to recover information about neighbors faces and points. This information is very useful when building some figures (i.e. Voronoi diagram) and the almost constant access time to these data is the key of this data structure. The way this information is used to build most of the figures is described in the [implementation details section](https://github.com/juannavascalvente/Delaunay/wiki/Implementation-details).

An example of a DCEL is displayed below:
 
Yoy can find more information about DCEL data structure and its usages in [wikipedia](https://en.wikipedia.org/wiki/Doubly_connected_edge_list).