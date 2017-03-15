The incremental Delaunay triangulation computes the triangulation starting with a initial triangle that encloses all other points of the set and inserts those points in the triangle. After adding a new point to the triangulation, new triangles are created and it must be checked if those triangles fulfill the Delaunay triangulation conditions; if they do then it continues inserting the next point; if not, it is necessary to flip some edges of the triangulation and then continue with the next point. 

For every new point to insert the algorithm must find the triangle that encloses this new point, split the triangle into 3 (or 4) new triangles and then check if any of the new edges of the new triangles must be flipped. The split triangle operation is depicted below: if a new point is inserted and it falls into any of the existing triangles then this triangle is splitted into three triangles. 

XXXXXXXXXXXXX SPLIT 3 XXXXXXXXXXXXXX 

There is a degenerate case: if the point inserted is collinear to any of the edges then two triangles are splitted into two new, given 4 new triangles as output. This split operation is illustrated as follows:

XXXXXXXXXXXXX SPLIT 4 XXXXXXXXXXXXXX

The keys of the algorithm performance is the location of the triangle that encloses the new point and the number of edges to flip after new triangles are created. 

To be able to efficiently find the triangle that encloses the point to add a new data structure has been used, **a tree**. So, in this algorithm there are two data structures to maintain: the DCEL that stores the triangles and the tree that stores the all triangles built during the process (and not only the final triangles of the triangulation). The location process will be described later on.

Before continue it is necessary to describe the information stored in the tree. Every node stores the information of one of the triangles built during the process. Root node stores the information of the first triangle, that encloses all other points in the set. When the second point is inserted, the triangle is splitted into three new triangles and three new nodes are inserted in the three, each storing one of the new triangles. The insertion of new nodes is graphically described below:

The tree is updated after every point is added. There is a degenerate case: the point inserted is collinear to an edge of the triangulation. If a new point is collinear then two triangles must be updated, each one generating two new triangles. The tree must be updated creating two new children nodes in the nodes where the original triangles were stored. This degenerate case is depicted below:

XXXXXXXXXXX UPDATE TREE 4 TRIANGLES XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXx

The algorithm starts creating an imaginary triangle that encloses all other points of the set. One of the tricks of this algorithm is that this triangle is composed of two _imaginary_ points. The only real point in this initial triangle is the highest point of the set in lexicographic order. A point (x,y) is higher than other (u,v) in lexicographic order if if either `x < u` or both `x = u` and `y < v` (see more details in [wikipedia](https://en.wikipedia.org/wiki/Lexicographic_order_topology_on_the_unit_square)). This initial triangle is also inserted as the root node of the tree data structure.

So, the **first step** of the algorithm is to create this imaginary triangle, inserting it as root in the tree and inserting it in the DCEL. Next step is to insert every remaining point of the set in the triangulation. 

Second step is a loop executed for all the remaining points of the set. This step is executed in different stages:

* Locate the triangle that encloses the point.
* Create the three (or four) new triangles.
* Update the DCEL and the tree with the new triangles.
* Check if any edge is not a Delaunay edge and flip it if not.

The last step can modify the current triangulation and it could require to check more edges. The number of edges to be flipped after a point is inserted has been measured and it has been included in the [incremental Delauna performance](https://github.com/juannavascalvente/Delaunay/wiki/Incremental-Delaunay-algorithm-performance) section.

