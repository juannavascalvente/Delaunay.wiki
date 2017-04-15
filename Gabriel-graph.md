The Gabriel graph is a subgraph of the Delaunay triangulation where some edges are removed from the triangulation. In this graph, for every edge a disc is drawn whose diameter is that edge; if this disc surrounds any other point of the set then the edge is removed. This condition is illustrated in this figure:

![Gabriel edge condition](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Gabriel_Conditions.jpeg)

The image included below shows a Delaunay triangulation (red edges) and a Gabriel graph (green edges) overlapping the triangulation:

![Gabriel graph](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Gabriel_Graph.png)

### Algorithm description

As described above, the Gabriel graph is a sub-graph of the Delaunay triangulation, where some of the edges of the triangulation are removed. The algorithm must check all the edges of the triangulation, build the circle whose diameter is that edge and check if there is any point that falls into the circle. This requires to computations: first to build the circle for every edge and then check if any point of the set falls into the circle. First requires `O(n)`, being n the number of edges, and for every edge it is necessary to check any point of the set, that would require `O(m)`, being m the number of points that would mean that `O(mn)` is required, that is, it can be considered `O(n<sup>2)`.

The number of computations per edge can be reduced once the Delaunay triangulation and its Voronoi diagram have been computed (Delaunay triangulation requires `O(nlogn)` and Voronoi diagram` O(n)`). The idea is described as follows.

Instead of computing the circle whose diameter is the edge the algorithm checks another condition: for a given edge it gets its extreme points; then it gets the centres of the  triangles that share this edge. The the algorithm checks if both segments intersect. If so, then this edge belongs to the Gabriel graph. 

