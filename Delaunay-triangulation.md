A Delaunay triangulation is a special subdivision of the plane into triangles that fulfill the condition that for every triangle, the circle formed by its three vertex does not enclose any other point of the set. This triangulation minimizes the angle of the triangles of the triangulation. A Delaunay triangulation figure is included below:

![Delaunay triangulation](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Delaunay.png)

The key operation of building a Delaunay triangulation is to check if an edge is valid or not, that is, once the triangulation has been built it is necessary to check for every triangle of the triangulation that there is no point that lies inside the circumcircle formed by every triangle. The figure included below illustrates situations with valid and invalid edges:

![Valid and invalid Delaunay edges](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Delaunay_Edges.png)

The test in circle operation can be computed efficiently using a determinant. Given the three points of the triangle (A B C) and the point to test D, the point lies inside the circle formed by A,B and C if this determinant is positive:

| A<sub>x</sub>      A<sub>y</sub>      (A<sub>x</sub><sup>2</sup> + A<sub>y</sub><sup>2</sup>)      1 | <br />
| B<sub>x</sub>      B<sub>y</sub>      (B<sub>x</sub><sup>2</sup> + B<sub>y</sub><sup>2</sup>)      1 | <br />
| C<sub>x</sub>      C<sub>y</sub>      (C<sub>x</sub><sup>2</sup> + C<sub>y</sub><sup>2</sup>)      1 | <br />
| D<sub>x</sub>      D<sub>y</sub>      (D<sub>x</sub><sup>2</sup> + D<sub>y</sub><sup>2</sup>)      1 | <br />

If a point lies inside the circle formed by the three vertex of any triangle it is necessary to _flip_ the edge. Every edge (except edges in the convex hull) is shared by two triangles and when it is flipped it is necessary to modify both triangles, updating the edge origin and destination vertex. This flip process is depicted below:

![Flip operation](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Delaunay_Flip.png)

The problem arises when having to check if any point of the set lies inside of a given triangle. This would take `O(nm)` to be computed (_n_ triangles and _m_ points). Even worse, if an edge is flipped then new triangles are created and they must be checked also. How to avoid this problem is detailed when describing the triangulation algorithms.

There are several applications of the Delaunay triangulation in real world:

* Terrain surface reconstruction.
* Closest point to a given point.
* Two closest points of a set.
* Path (list of areas) between two points.
* [Convex hull](https://github.com/juannavascalvente/Delaunay/wiki/Convex-hull-implementation).

Another important feature of a Delaunay triangulation is its relationship with the Voronoi diagram, that is a dual figure of this triangulation. Once computed the Delaunay triangulation it is very easy to obtain the Voronoi diagram.

There is an entry in the wikipedia where you can find more information about the [Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation).

**Delaunay triangulation algorithms**

There are several ways to compute the Delaunay triangulation of a set of points. The first approach would be to create any triangulation and start checking all edges of the triangulation and test if it is a valid Delaunay edge. An edge is a valid Delaunay edge if the two triangles that share the edge do not enclose any other point of the set. 

In this software, the initial triangulation computed is a star triangulation. Once computed it starts checking all the edges of the triangulation and _"flipping"_ edges that are not a valid Delaunay edge. More details about the implementation can be found in the [star triangulation](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-algorithm) section.

A different algorithm to build the Delaunay triangulation it the [incremental Delaunay](https://github.com/juannavascalvente/Delaunay/wiki/Incremental-Delaunay-triangulation) triangulation. This algorithm computes the triangulation from a initial triangle, inserts points to the triangulation and after any insertion it checks it is a Delaunay triangulation. If it is not a Delaunay triangulation then it fixes the edges that do not fulfills the condition. If it is a Delaunay triangulation it adds the next point. For further details about the implementation check its section.

An optimization of this algorithm is the [divide and conquer](https://github.com/juannavascalvente/Delaunay/wiki/Divide-and-conquer-Delaunay-triangulation) version of the algorithm, that splits the set of points in several subsets and builds a triangulation for every set. Once computed all the triangulations the final step would be to join all the triangulations ### **(Currently not implemented)**

Every algorithm section includes a link to a section where statistics and the performance of the algorithsm (execution time, memory requirements and other relevant data) can be found.