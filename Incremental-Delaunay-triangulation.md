The incremental Delaunay triangulation computes the triangulation starting with a initial triangle that encloses all other points of the set and inserts those points in the triangle. After adding a new point to the triangulation, new triangles are created and it checks if those triangles fulfill the Delaunay triangulation conditions; if so then it continues inserting the next point; if not, then it fixes the triangulation and continues with the next point. 

For every new point to insert, the algorithm must find the triangle that encloses this new point, split the triangle into 3 (or 4) new triangles and then check if any of the internal edges of the new triangles must be flipped. This split triangle operation is depicted below: if a new point is inserted and it falls into any of the existing triangles then this triangle is splitted into three triangles. 

XXXXXXXXXXXXXXXXXXXXXXXXXXX

There is a degenerate case: if the point inserted is collinear to any of the edges then two triangles are splitted into two new, given 4 new triangles as output. This split operation is illustrated as follows:

XXXXXXXXXXXXXXXXXXXXXXXXXXX

The key of the algorithm performance is the location of the triangle that encloses the new point. To be able to find it efficiently a new data structure has been used, **a tree**. So, in this algorithm there are two data structures to maintain: the DCEL that stores the triangles and the tree that stores the all triangles built during the process (and not only the final triangles of the triangulation). The location process will be described later on.

First it is necessary to describe the information stored in the tree. Every node stores the information of one of the triangles built during the process.

The algorithm starts creating an imaginary triangle that encloses all other points of the set. One of the tricks of this algorithm is that this triangle is composed of two _imaginary_ points. The only real point in this initial triangle is the highest point of the set in lexicographic order. A point (x,y) is higher than other (u,v) in lexicographic order if if either `x < u` or both `x = u` and `y < v` (see more details in [wikipedia](https://en.wikipedia.org/wiki/Lexicographic_order_topology_on_the_unit_square)). This initial triangle is also inserted as the root node of the tree data structure.

So, the first step of the algorithm is to create this imaginary triangle, inserting it as root in the tree and inserting it in the DCEL. Next step is to insert every remaining point of the set in the triangulation. 



 then the DCEL must be updated creating 3 or 4 new triangles and the tree is updated creating children in the leaf node. If the number of triangles to create is three, then the leaf node will have also three children; if the new point is collinear then 4 new triangles must be created and two nodes must be updated. This modification process is illustrated below:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXxx

So, after every insertion of a point in the triangulation the DCEL is updated with the new triangles and the tree is updated also.