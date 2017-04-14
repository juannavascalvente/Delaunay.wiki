The Gabriel graph is a subgraph of the Delaunay triangulation where some edges are removed from the triangulation. In this graph, for every edge a disc is drawn whose diameter is that edge; if this disc surrounds any other point of the set then the edge is removed. This condition is illustrated in this figure:

![Gabriel edge condition](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Gabriel_Conditions.jpeg)

The image included below shows a Delaunay triangulation (red edges) and a Gabriel graph (green edges) overlapping the triangulation:

![Gabriel graph](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Gabriel_Graph.png)

### Algorithm description