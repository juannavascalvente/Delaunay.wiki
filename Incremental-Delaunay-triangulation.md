The incremental Delaunay triangulation computes the triangulation building an initial triangle with three points of the triangulation and then adding the remaining points. When adding a new point new triangles are created and it is necessary to check if those new triangles fulfill the Delaunay triangulation conditions; if they do, then it continues inserting the next point; if not, it is necessary to flip some edges of the triangulation and then continue with the next point. 

For every new point to insert, the algorithm finds the triangle that encloses this new point, splits the triangle into 3 (or 4) new triangles and then check if any of the new edges must be flipped. The split triangle operation is depicted below: if a new point is inserted and it falls into any of the existing triangles then this triangle is splitted into three triangles. 

![Split 3 triangles](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_Split3.png)

There is a degenerate case: if the point inserted is collinear to any of the edges then two triangles are splitted into two new, so creating 4 new triangles. This split operation is illustrated as follows:

![Split 4 triangles](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_Split4.png)

The keys of the algorithm performance is (1) the location of the triangle that encloses the new point and (2) the number of edges to flip after new triangles are created. 

To be able to efficiently solver first issue, find the triangle that encloses the point to add, a new data structure is used, **a tree**. When a new point is inserted, the triangle that encloses the point is found and the node in the tree that stores the triangle is updated holding new children nodes that stores the new triangles.

So, in this algorithm there are two data structures to maintain: the DCEL that stores the triangulation and the tree that stores the all triangles built during the process (and not only the final triangles of the triangulation). 

Before continue it is necessary to describe the information stored in the tree. Every node stores the information of one of the triangles built during the process and it also stores information about the triangles it has been splitted into. Root node stores the information of the first triangle, that encloses all other points in the set. When the second point is inserted, the triangle is splitted into three new triangles and three new nodes are inserted in the three, each storing one of the new triangles. The insertion of new nodes is graphically described below:

![Tree insertion](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_TreeInsertion.jpeg)

So the tree is updated after every point is added, creating 3 new triangles in the basic case. There is a degenerate case: the point inserted is collinear to an edge of the triangulation. If a new point is collinear then two triangles must be updated, each one generating two new triangles. The tree must be updated creating two new children nodes for each node that stored each of the triangles that shared the edge where the point is collinear. This degenerate case is depicted below:

![Tree insertion degenerate case](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_TreeInsertionDegenerate.jpeg)

### Algorithm steps

The algorithm starts creating an imaginary triangle that encloses all other points of the set. One of the tricks of this algorithm is that this triangle is composed of two _imaginary_ points. The only real point in this initial triangle is the highest point of the set in lexicographic order. A point (x,y) is higher than other (u,v) in lexicographic order if if either `x < u` or both `x = u` and `y < v` (see more details in [wikipedia](https://en.wikipedia.org/wiki/Lexicographic_order_topology_on_the_unit_square)). This initial triangle is also inserted as the root node of the tree data structure.

So, the **first step** of the algorithm is to create this _imaginary_ triangle, inserting it as root in the tree and inserting it in the DCEL. This imaginary triangle idea is depicted below:

![Incremental Delaunay initial triangle](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_InitialTriangle.jpeg)

**Second step** is a loop executed for all the remaining points of the set. This step is executed in several stages:

* Locate the triangle that encloses the point.
* Create three (or four) new triangles.
* Update the DCEL and the tree with the new triangles.
* Check if any edge is not a Delaunay edge and flip it if not.

The last step can modify the current triangulation and it could require to check more edges. The number of edges to be flipped after a point is inserted has been measured and it has been included in the [incremental Delaunay performance](https://github.com/juannavascalvente/Delaunay/wiki/Incremental-Delaunay-algorithm-performance) section.

The image included below illustrates the three first insertions in the triangulation. As can be show, before there are three real points in the triangulation there are several triangles, but only one of them is a real triangle (the update of the tree structure is also included). The only real faces is face number 5, and the remaining faces are all imaginary faces.

![First insertions](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_ImaginaryFaces_FirstInsertions.jpeg)

### Flow chart

The diagram depicted below is the flow chart of the algorithm implemented:

![Incremental Delaunay flow chart](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_FlowChart.jpeg)

### Imaginary faces

This triangulation starts creating a triangles that has two imaginary points named `P-1` and `P-2`. That means that this first triangle is also an imaginary face. Along the process, when splitting triangles, some of them will be also imaginary as they have one or two of the imaginary points as a vertex. Those faces are imaginary and that means they **do not belong** to the final triangulation, although they are required to locate new points to be inserted.

The image included below illustrates a triangulation with those imaginary points and some imaginary faces:

![Imaginary faces](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Incremental_ImaginaryFaces.jpeg)

Once computed the triangulation, if the triangulation is used to compute any figure (convex hull, Voronoi diagram or even the triangulation) those imaginary faces must be taken into account to build them but not be used as real triangles.