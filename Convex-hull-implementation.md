The convex hull of a given set of points is the convex polygon that surrounds all points in the set. 

XXXXXXXXXX CONVEX HULL IMAGE XXXXXXXXXXXXXXXXXXx

The convex hull of a given set of points can be computed very efficiently once the triangulation has been computed. In the application there are two type of triangulations and so there are two methods to compute it: using the triangulation computed from star triangulation and using the triangulation obtained from the incremental algorithm. Each method is described below.

More information about the convex hull can be found in [wikipedia](https://en.wikipedia.org/wiki/Convex_hull).

**From star triangulation**

The convex hull of the star triangulation is computed at the same time the triangulation is computed (see [star triangulation algorithm](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-algorithm)). As described in the algorithm details section, the convex hull must be known at any time a new point is added: once added the point it is necessary to check if the convex hull must be computed again and so it is necessary to keep the convex hull stored in a data structure. 

When the algorithm starts, the three vertex of the initial triangle are the convex hull of the set and they are stored in a stack data structure. If a new point is added and it does not change the convex hull, then it is also stored in the stack. This scenario is depicted below:

XXXXXXXXXXXXXXXXXXXXXXXXXXX

But some points can change the convex hull after they are inserted. If so, the algorithm pops elements from the stack until the new convex hull is computed, and the new point is then inserted in the convex hull. This situation is shown in this figure:

XXXXXXXXXXXXXXXXXXXXXXXXXXXX

So, using this algorithm the convex hull is already computed, so there are no extra computations to execute.

**From incremental Delaunay algorithm**

Some statistics about the convex hull computations can be found in the [convex hull statistics](https://github.com/juannavascalvente/Delaunay/wiki/Convex-hull-statistics).