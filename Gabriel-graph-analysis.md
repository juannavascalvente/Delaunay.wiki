### Complexity analysis

The Gabriel graph is a sub-graph of the Delaunay triangulation, where some of the edges of the triangulation are removed. The algorithm must check all the edges of the triangulation, build the circle whose diameter is that edge and check if there is any point that falls into the circle. This requires to computations: first to build the circle for every edge and then check if any point of the set falls into the circle. First requires `O(n)`, being n the number of edges, and for every edge it is necessary to check any point of the set, that would require `O(m)`, being m the number of points that would mean that `O(mn)` is required, that is, it can be considered O(n<sup>2).

The number of computations per edge can be reduced once the Delaunay triangulation and its Voronoi diagram have been computed (Delaunay triangulation requires `O(nlogn)` and Voronoi diagram` O(n)`). As described in the algorithm details it checks for every edge if the XXXXXXXXXXXXXXXXXX PENDING XXXXXXXXXXXXXXXXXX

### Memory usage analysis

PENDING

### Execution time analysis

PENDING