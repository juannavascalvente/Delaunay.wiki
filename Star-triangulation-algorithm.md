This algorithm is one of the possible algorithms that can be used as the basis for the Delaunay triangulation. This algorithm has been selected as it builds a triangulation whose triangles do not fulfill the Delaunay condition because this algorithm tends to created very long edges. An example of this triangulation is given in the image depicted below:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

This algorithm starts searching the bottom most point of the set (lowest y coordinate). Once found that point, the algorithm orders the points in ascending angular order using the bottom most point as reference. The idea is to compute the angle formed by the two lines: horizontal line that has the y coordinate of the bottom most point and the line from bottom most point to a point in the set. This idea is depicted below:

XXXXXXXXXXXXXXXXXXXXXXXXXXXX

Once computed the angles for all the points, they are ordered and we obtain an array with points in ascending order. Then the initial triangle formed by the bottom most point and the first two points of the array (see figure included below) is built:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

For every remaining point, the point is added and a new triangle whose vertex are the bottom most point, last inserted point and new point is built. After this point is inserted we can have two scenarios: (a) the insertion of the new point does not modify the current convex hull or (b) the convex hull must be updated.

First scenario does not require more computations, but second requires to build more triangles until the new convex hull is computed. This figure shows the new triangles that must be created:

XXXXXXXXXXXXXXXXXXXXXXXX

The diagram included below shows the mains steps executed in this algorithm:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

As explained before, this triangulation is one of the worst triangulations to use as the basis to build a Delaunay triangulation because most of the edges are very long and it is necessary to flip most of them, but the simplicity of the process to build this triangulation has been the criteria to select it.

The performance analysis of this algorithm can be found in this [section](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-performance-analysis).