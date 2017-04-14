The Voronoi diagram of a set of points is a special figure formed by a set of regions for every point of the set  and each point is known as the seed of its region. In this figure, each region determines the section of the plane where all points inside this area are closer to the region seed point that to any point of the set.

This figure shows the Voronoi diagram of a set of points (overlapping its Delaunay triangulation):

![Voronoi diagram](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Voronoi.png)

There are several applications of the Voronoi diagram in real world:

* Computation of the closest point of a set of points to a given point.
* Path (list of areas) between two points.

More details about the Voronoi diagram can be found in this [link](https://en.wikipedia.org/wiki/Voronoi_diagram) in the wikipedia.

## Voronoi algorithm

As defined above, the Voronoi diagram is formed by a set of areas that determines the portion of the plane where all points are closer to the seed region point than to any other point of the plane. So, a Voronoi diagram has an area for every point of the set.

Every Voronoi face is a closed polygon whose centre is a point of the Delaunay triangulation set. The points of such polygons are the circumcentres of every triangle of the Delaunay triangulation, that before the Voronoi algorithm starts are unknown, and so they must be computed along the process.

The Voronoi area can be computed using two different triangulation as the initial figure: using a Delaunay triangulation built from the star triangulation, or using a Delaunay triangulation built using the Incremental algorithm. Any of those algorithms builds the same Voronoi diagram. Both algorithms are not equal because the incremental algorithm creates imaginary faces, but the basic idea for the algorithm is the same and it is detailed in next paragraphs using the incremental Delaunay triangulation.

The incremental algorithm has built imaginary faces along the building process. As detailed above, the circumcentres of every face must be computed and this is the first step in this algorithm: every non imaginary face is processed recovering the three points of every triangle and building the circle that passes through the three points. All points are stored in an array in such a way that every computed point corresponds to a triangle, that is, a face of the DCEL.

Once computed the centres, the second step of the algorithm lies in building the polygons that encloses any single point of the triangulation. This step is executed as follows: first a point of the set is selected. Then polygon that encloses this point is formed by the circumcentres of the triangles that share this point as a vertex. So, it is only necessary to recover every triangle where this point is a vertex and connect those edges. The set of faces to recover are depicted in the image included below:

![Faces to parse](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Voronoi_FacesToParse.jpeg)

The key is how to obtain the triangles that share this vertex in an efficient way. Again the DCEL helps us using twin and previous edges. First, an edge departing from this vertex is recovered (accessing the point data that contains an edge departing from that point). The face where this edge falls into is recovered also from the DCEL and this is the first point of the polygon. To determine the next face it is only necessary to recover the twin edge of the previous edge of the current edge. This process is repeated until the initial edge is processed again. This figure illustrates how the edges are recovered:

![Parsing process](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Voronoi_FacesParsing.jpeg)

As described above, first it is necessary to compute all triangles circumcentres, that takes O(n) being n the number of faces of the triangulation. Then, for every point of the set it is necessary to process all faces that share this edge. The average number of faces that share a vertex in a Delaunay triangulation has been measured and can be found in the [Voronoi analysis](https://github.com/juannavascalvente/Delaunay/wiki/Voronoi-analysis) section, but to estimate the complexity we can consider it as constant. This process is executed for every single point of the triangulation, that is, O(m) where m is the number of points of the triangulation. So, to resume, the complexity of this algorithm is O(n+m).

The flowchart of this algorithm is included below:

![Voronoi diagram flow chart](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Voronoi_FlowChart.jpeg)