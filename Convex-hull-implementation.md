The convex hull of a given set of points is the convex polygon that encloses all points of the set. 

![Convex hull](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/convexHull.png)

The convex hull can be very efficiently computed once the triangulation has been computed. In the application there are two type of triangulations and so there are two methods to compute it: using the triangulation computed from star triangulation and using the triangulation obtained from the incremental algorithm. Each method is described below.

More information about the convex hull can be found in [wikipedia](https://en.wikipedia.org/wiki/Convex_hull).

### From star triangulation

The convex hull of the star triangulation is computed at the same time the triangulation is computed (see [star triangulation algorithm](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-algorithm)). As described in the algorithm details section, the convex hull must be known at any time a new point is added: once added the point it is necessary to check if the convex hull must be computed again and so it is necessary to keep the convex hull stored in a data structure. 

When the algorithm starts, the three vertex of the initial triangle are the convex hull of the set and they are stored in a stack data structure. If a new point is added and it does not change the convex hull, then it is also stored in the stack. This scenario is depicted below:

![Add new point convex hull](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/ConvexHull_Star_1.jpeg)

But some points can change the convex hull after they are inserted. If so, the algorithm pops elements from the stack until the new convex hull is computed, and the new point is then inserted in the convex hull. This situation is shown in this figure:

![Pop point from convex hull](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/ConvexHull_Star_2.png)

So, using this algorithm the convex hull is already computed, so there are no extra computations to execute. The star triangulation algorithm takes `O(nlogn)` to be computed and so this is the time required to get the convex hull using the star triangulation

### From incremental Delaunay algorithm

The incremental Delaunay algorithm does compute the convex hull at the same time it creates the triangulation, but it can be easily obtained once computed the triangulation. 

The incremental algorithm starts computing the triangulation creating a triangle that encloses all other points of the set. In this triangle, only one point is real and other two points are imaginary. So this first point belongs to the convex hull of the set. Once located this point (it is the first point of the set) the convex hull can be computed.

Recalling the incremental triangulation, there are imaginary faces that also exist in the triangulation and all of them are triangles that contain one of the edges of the convex hull. This can be visualized in the image included below:

![Imaginary faces](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_ImaginaryFaces.jpeg)

Once located the first edge of the convex hull it is only necessary to look through the imaginary faces to get the remaining edges of the convex hull. Using the first edge of the convex hull, that belongs to an imaginary face, it is only necessary to go through the face retrieving previous and twin edges in the faces to get the next edge. This is described in the image included below:

![Incremental convex hull](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_ConvexHull.jpeg)

The total number of faces to look through is the number of edges in the convex hull and the faces are checked until the original point is reached.

**Flow chart**

The algorithm first gets the first edge of the convex hull and inserts it in a queue. Then it iterates through the imaginary faces getting edges in this sequence: the previous edge of the current edge, then twin edge, and finally the previous edge. The last edge also belongs to the convex hull and is also inserted in the queue. This process is repeated until the first edge is found again.

The algorithm steps can be visualized in this simple flow chart:

![Incremental convex hull flow chart](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_ConvexHull_FlowChart.jpeg)

Some statistics about the convex hull computations and a performance analysis can be found in the [convex hull statistics](https://github.com/juannavascalvente/Delaunay/wiki/Convex-hull-statistics).