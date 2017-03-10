The DCEL stands for Doubly-connected edge list. It is a very efficient data structure that allows to store the surface division of a plane into triangles. This data is composed of vertex, edges and faces. This data structure is very efficient as it allows to access data in almost constant time and allows to build figures such triangulations very efficiently.

The information stored for every element of the DCEL is described below:
* For every point, the data stored are the point coordinates (X and Y) and the id of one of the edges departing from that point (any of the edges). 
* For every edge the data stored is the origin point ID, twin edge ID, previous edge ID, next edge ID and the faces ID where this edge falls into.
* Every face stores the ID of one of the edges in that face.

An example of a DCEL is displayed below:
 