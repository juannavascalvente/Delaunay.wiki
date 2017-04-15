### Complexity analysis

The algorithm first searches for the highest lexicographical point of the set, that takes O(n), being n the number of points of the set. Then, for every point in the set it searches in the tree to locate the triangle that encloses 

### Execution time analysis

The performance of the incremental Delaunay algorithm has been analyzed taking execution times of the algorithm and also analyzing the executions using the valgrind tool. The execution times of this algorithm can be analyzed in the graphic attached below:

XXXXXXXXXXXXXXXXXXXXx INCREMENTAL DELAUNAY ALGORITHM EXECUTION TIMES XXXXXXXXXXXXXX

In order to analyze what are the bottlenecks of the algorithm the image included below shows the profiling of an execution using XXXX number of points:

XXXXXXXXXXXXXXXXXXXXx INCREMENTAL DELAUNAY ALGORITHM VALGRIND XXXXXXXXXXXXXX

### Memory usage analysis

The algorithm uses two main data structures: the DCEL that stores the vertex, edges and faces, and the tree that stores all the triangles generated during the execution. The memory required to store the DCEL is the same that was presented when the [star triangulation algorithm](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-performance-analysis) was analyzed. The amount of memory required by the tree depends on the number of triangles generated along the execution and also the amount of flipped edges and collinear points: 

* If a point is inserted then 3 new nodes are created.
* If an edge is flipped then 2 new nodes are created.
* If a collinear point is inserted then 4 new nodes are created (2 nodes for each triangle that shares the collinear edge).

HOW MANY NODES WITH 2 CHILDREN HAPPEN TO BE USING THIS ALGORITHM?

The main problems with having nodes with 2 children comes from the fact that they do appear because an edge has flipped and two new triangles must be created, but they do not add any information to the triangulation. Even worst, if a node is splitted into two triangles, when searching a point into the tree, if this node is analyzed and the points falls into it, then two new triangles must be checked.XXXXXXXXXX CLARIFY THIS

The information stored in each node is:

* Number of children.
* Three children ids.
* XXXXXXXXXXXXXXXXXXX