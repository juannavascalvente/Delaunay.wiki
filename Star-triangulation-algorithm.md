This algorithm is one of the several algorithms that can be used as the basis for the Delaunay triangulation. This algorithm has been selected as it builds a triangulation whose triangles do not fulfill the Delaunay condition because this algorithm tends to created very long edges. An example of this triangulation is given in the image depicted below:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

This algorithm starts searching the bottom most point of the set (lowest y coordinate). Once found that point, the algorithm orders the points in ascending angular order using the bottom most point as reference. To compute the angular value, it computes the angle formed by the horizontal line of the bottom most point and each point. Once computed there is an array with points in ascending order and the algorithm buils the initial triangle formed by the bottom most point and the first two points of the array (see figure included below):

The performance analysis of this algorithm can be found in this [section](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-performance-analysis).