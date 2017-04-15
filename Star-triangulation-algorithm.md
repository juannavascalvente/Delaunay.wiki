This algorithm is one of the possible algorithms that can be used as the basis for the Delaunay triangulation. This algorithm has been selected as it builds a triangulation where most of the triangles do not fulfill the Delaunay condition because this algorithm tends to created very long edges. An example of this triangulation is given in the image depicted below:

![Star triangulation](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/StarTriangulation.png)

### Algorithm steps

This algorithm starts searching the bottom most point of the set (lowest y coordinate). Once found that point, the algorithm orders the points in ascending angular order using the bottom most point as reference. The idea is to compute the angle formed by the two lines: horizontal line that has the y coordinate of the bottom most point and the line from bottom most point to a point in the set. This idea is depicted below:

![Ascending angular order](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Star_AscendingOrder.png)

Once computed the angles the points are ordered and we obtain an array with points in ascending angular order. Then the initial triangle formed by the bottom most point and the first two points of the array (see figure included below) is built. Also, those three points are stored in a data structure, a _stack_, because they are needed along the triangulation building process:

![Initial triangle](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Star_InitialTriangle.png)

For every remaining point a new triangle is built whose vertex are the bottom most point, last inserted point and new point. After this point is inserted we can have two scenarios: (a) the insertion of the new point does not modify the current convex hull or (b) the convex hull must be updated.

First scenario does not require more computations and it only inserts the new point in the stack. 

![Insert point in convex hull](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Star_FirstStep.png)

Second requires to build more triangles and it also updates the convex hull of the triangulation. The new point belongs to the convex hull in the new triangulation but it modifies the set in such a way that some of the points that belonged to the convex hull are now interior to it. Those points must be removed from the convex hull, the stack, and new triangles that must be created. This process is depicted below:

![Insert point removing point from convex hull](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Star_SecondStep.png)

### Flow chart

The diagram included below shows the mains steps executed in this algorithm:

![Flow chart](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Star_FlowChart.jpeg)

As explained before, this triangulation is one of the worst triangulations to use as the basis to build a Delaunay triangulation because most of the edges are very long and it is necessary to flip most of them, but the simplicity of the process to build this triangulation has been the criteria to select it. Also, this triangulation algorithm computes at the same time the convex hull of the triangulation without any extra algorithm.

The performance analysis of this algorithm can be found in this [section](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-performance-analysis).

### Complexity analysis

The algorithm first orders the set of points in ascending angular order, which takes `O(nlogn)`, being n the number of points of the set. Then it creates the initial triangle, that can be assumed as constant `O(1)`. The second step is to create a new triangle for every remaining point of the set. This new point can modify the convex hull depending on the position of the new point relative to the current convex hull set. The average number of points that are modified in the convex hull has been measured and the results are shown in the star triangulation analysis section. As seen, this number can be negligible regarding the number of points of the set and considered as constant. So, for every remaining point, n-3 points, it is necessary to build a triangle and a "constant" modification of the convex hull, that is, `O(n-3)` operations are required, ~ `O(n)`.

To resume, the algorithm takes `O(nlogn)` to order, `O(1)` to create the initial triangle, and `O(n)` to create the remaining triangles, that is, the algorithm takes `O(nlogn) + O(1) + O(n) ~ **O(nlogn)**`.