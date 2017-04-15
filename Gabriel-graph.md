The Gabriel graph is a subgraph of the Delaunay triangulation where some edges are removed from the triangulation. In this graph, for every edge a disc is drawn whose diameter is that edge; if this disc surrounds any other point of the set then the edge is removed. This condition is illustrated in this figure:

![Gabriel edge condition](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Gabriel_Conditions.jpeg)

The image included below shows a Delaunay triangulation (red edges) and a Gabriel graph (green edges) overlapping the triangulation:

![Gabriel graph](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Gabriel_Graph.png)

### Algorithm description

As described above, the Gabriel graph is a sub-graph of the Delaunay triangulation, where some of the edges of the triangulation are removed. The algorithm must check all the edges of the triangulation, build the circle whose diameter is that edge and check if there is any point that falls into the circle. This requires to computations: first to build the circle for every edge and then check if any point of the set falls into the circle.

The number of computations per edge can be reduced once the Delaunay triangulation and its Voronoi diagram have been computed. Instead of computing the circle whose diameter is the edge the algorithm, the algorithm checks another condition: for a given edge of the triangulation it gets its extreme points and creates a segment; then it gets the centres of the  triangles that share this edge and creates another segment. Then it checks if both segments intersect. If so, then this edge belongs to the Gabriel graph. 

The idea behind this check is described as follows. The extreme points of the segment XXXXX PENDING XXXXXX

A further analysis of the algorithm can be found in the [Gabriel graph analysis](https://github.com/juannavascalvente/Delaunay/wiki/Gabriel-graph-analysis) section.

