A Delaunay triangulation is a special subdivision of the plane into triangles that fulfill the condition that for every triangle, the circle formed by its three vertex does not encloses any other points of the set. This feature minimizes the angle of the triangles of the triangulation. 

The figure included below illustrates those situations.

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

There are several applications of the Delaunay triangulation in real world:

* Terrain surface reconstruction.
* Closest point to a given point.
* Two closest point of a set.
* Path (list of areas) between two points.
* [Convex hull](https://github.com/juannavascalvente/Delaunay/wiki/_new).

Another important feature of a Delaunay triangulation is its relationship with the Voronoi diagram, that is a dual figure of this triangulation. Once computed the Delaunay triangulation it is very easy to obtain the Voronoi diagram.

There is an entry in the [wikipedia](https://en.wikipedia.org/wiki/Delaunay_triangulation) where you can find more information about the Delaunay triangulation.

**Implementation details**

There are several ways to compute the Delaunay triangulation of a set of points. The first approach would be to create any triangulation and start checking all edges of the triangulation and test if it is a valid Delaunay edge. An edge is a valid Delaunay edge if the two triangles that share the edge are valid Delaunay triangles. A triangle is a valid Delaunay triangle if the circle formed by its three vertex does not encloses any other point of the set. 

In this software, the triangulation computed is a [star triangulation](https://github.com/juannavascalvente/Delaunay/wiki/Star-triangulation-algorithm), that has been described in this section. Once computed it starts checking all the edges of the triangulation and _"flipping"_ edges when required. An edge is flipped when it is not a valid Delaunay edge.

A different algorithm to build the Delaunay triangulation would be to use the [incremental Delaunay](https://github.com/juannavascalvente/Delaunay/wiki/Incremental-Delaunay-triangulation) triangulation, that is described in this section. This algorithm computes the triangulation from scratch and adds points to the triangulation and after any insertion it checks it is a Delaunay triangulation. If not then it fixes the edges that do not fulfills the condition. If it is a Delaunay triangulation it adds the next point.