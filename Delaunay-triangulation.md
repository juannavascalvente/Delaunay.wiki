A Delaunay triangulation is a special subdivision of the plane into triangles that fulfill the condition that for every triangle, the circle formed by its three vertex does not encloses any other point of the set. This feature minimizes the angle of the triangles of the triangulation. 

The figure included below illustrates those situations.

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

The key operation to build this triangulation is to find out if a point lies inside the circumcircle formed by the three vertex of the triangle. This operation can be computed efficiently computing a determinant. Given the three points of the triangle A, B and C, and the point to test D, the point lies inside the circle formed by A,B and C if this determinant is positive:

| A<sub>x</sub>      A<sub>y</sub>      (A<sub>x</sub><sup>2</sup> + A<sub>y</sub><sup>2</sup>)      1 | <br />
| B<sub>x</sub>      B<sub>y</sub>      (B<sub>x</sub><sup>2</sup> + B<sub>y</sub><sup>2</sup>)      1 | <br />
| C<sub>x</sub>      C<sub>y</sub>      (C<sub>x</sub><sup>2</sup> + C<sub>y</sub><sup>2</sup>)      1 | <br />
| D<sub>x</sub>      D<sub>y</sub>      (D<sub>x</sub><sup>2</sup> + D<sub>y</sub><sup>2</sup>)      1 | <br />

There are several applications of the Delaunay triangulation in real world:

* Terrain surface reconstruction.
* Closest point to a given point.
* Two closest point of a set.
* Path (list of areas) between two points.
* [Convex hull](https://github.com/juannavascalvente/Delaunay/wiki/Convex-hull-implementation).

Another important feature of a Delaunay triangulation is its relationship with the Voronoi diagram, that is a dual figure of this triangulation. Once computed the Delaunay triangulation it is very easy to obtain the Voronoi diagram.

There is an entry in the [wikipedia](https://en.wikipedia.org/wiki/Delaunay_triangulation) where you can find more information about the Delaunay triangulation.

**Implementation details**

There are several ways to compute the Delaunay triangulation of a set of points. The first approach would be to create any triangulation and start checking all edges of the triangulation and test if it is a valid Delaunay edge. An edge is a valid Delaunay edge if the two triangles that share the edge are valid Delaunay triangles. A triangle is a valid Delaunay triangle if the circle formed by its three vertex does not enclose any other point of the set. 

In this software, the initial triangulation computed is a [star triangulation](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-algorithm). Once computed it starts checking all the edges of the triangulation and _"flipping"_ edges when required. An edge is flipped when it is not a valid Delaunay edge. The performance of this algorithm can be found in this [section](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-performance-analysis) and the amount of [average number of edges flipped](https://github.com/juannavascalvente/Delaunay/wiki/Number-of-flipping-operations-to-build-a-Delaunay-triangulation) required has been also described in this section. More details about the implementation can be found in the Start triangulation section.

A different algorithm to build the Delaunay triangulation it the [incremental Delaunay](https://github.com/juannavascalvente/Delaunay/wiki/Incremental-Delaunay-triangulation) triangulation. This algorithm computes the triangulation from a initial triangle, inserts points to the triangulation and after any insertion it checks it is a Delaunay triangulation. If it is not a Delaunay triangulation then it fixes the edges that do not fulfills the condition. If it is a Delaunay triangulation it adds the next point. For further details about the implementation check its section.