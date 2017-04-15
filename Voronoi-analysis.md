### Complexity analysis

As described in the implementation details section, the algorithm first computes all triangles circumcentres, that takes `O(n)` being n the number of faces of the triangulation. Then, for every point of the set it is necessary to process all faces that share this edge. The average number of faces that share a vertex in a Delaunay triangulation has been measured and can be found below in this section, but to estimate the complexity we can consider it as constant, `O(1)`. This process is executed for every single point of the triangulation, that is, `O(m)` where m is the number of points of the triangulation. 

To resume, the complexity of this algorithm is `O(n) + O(1) + O(m) = O(n+m)`. The number of points is known and the number of faces in a triangulation are also known XXXXXXXXXXXX based on the number of edges in the convex hull XXXXXXXXXXXX. Taking into account this information we can assume that the complexity of this algorithm is **O(n)**, that is, linear time.

### Average number of faces per point