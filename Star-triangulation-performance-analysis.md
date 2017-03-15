This algorithm is executed in different steps, as detailed in the algorithm [flow chart](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-algorithm). This section analyzes each step taking into account the amount of operations to execute and providing an analysis of the resources required to execute it: execution time and memory usage.

The first step searches the lowest y-coordinate point of the set. This requires to look through the set of points, that is, it requires `O(n)`.

Second step orders the array in ascending angular order. The optimal algorithm to order an array spends (i.e.merge sort) `O(nlogn)`. In this analysis we assume the cost of computing the angle is constant. Once ordered it builds the initial algorithm (constant time).

Third step is repeated for every point: a point is added and at least one triangle is created. If the convex hull must not be updated then we have finished the process; if it must be updated then it is necessary to create N new triangles. This N number of triangles can never be higher than number of points of the current convex hull so we have an upper bound for this value. In the convex hull section XXXXXXXXXX LINK TO CONVEX HULL N POINTS XXXXXXXXXXXX we have an analysis of the number of points in a convex hull depending on the number of points in the set of points. This process must be executed for all points in the set and so it is necessary to executed `O(n)` insertions.

So, resuming, the 3 steps involved in this algorithm require:

`O(n) + O(nlogn) + O(n) = O(nlogn)`

where n is the number of points

The execution time of this algorithm has been measured for different set of points. The execution time of this algorithm is displayed below:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX EXECUTION TIME XXXXXXXXXXXXXXXXXXXXXXXXX

In terms of memory usage, this algorithm requires to create L points, M edges and N faces. As we are storing this data in a DCEL, we have to compute the memory using this data structure, and assuming we use a double for every coordinate (8 Bytes) and an integer for identifiers (4 Bytes):

_Point memory_ = X-coordinate + Y-coordinate + edge Id = 30 B <br>
_Edge memory_ = origin Id + twin edge id + previous edge id + next edge id + face id = 20 B <br>
_Face memory_ = edge Id = 4 B<br>

There is a formula that defines the maximum number of triangles and edges required to build a triangulation, and this value depends on the number of points in the convex hull of the set. Given:

V = V<sub>B</sub> + V<sub>I</sub>

where V<sub>B</sub> is the number of vertices in convex hull and V<sub>I</sub> the number of internal vertices, and also given:

E = E<sub>B</sub> + E<sub>I</sub>

where E<sub>B</sub> is the number of external edges and E<sub>I</sub> the number of external, then it can be shown the following formulas:

V<sub>B</sub> = E<sub>B</sub>

E = 2V<sub>B</sub> + 3V<sub>I</sub> - 3

N = V<sub>B</sub> + 2V<sub>I</sub> - 2

If these values are multiplied by the amount of memory per point, edge and face, the amount of memory required can be computed. 

As there are some extra data structures required in the software (i.e. stack to store the points in the convex hull) we have used [valgrind](http://valgrind.org/) to measure the amount of memory used to compute the star triangulation, and the results have been included in the graphic included below:

XXXXXXXXXXXXXXXX MEMORY USAGE XXXXXXXXXXXXXXXXX

