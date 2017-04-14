The Voronoi diagram of a set of points is a special figure formed by a set of regions for every point of the set  and each point is known as the seed of its region. In this figure, each region determines the section of the plane where all points inside this area are closer to the region seed point that to any point of the set.

This figure shows the Voronoi diagram of a set of points (overlapping its Delaunay triangulation):

![Voronoi diagram](https://github.com/juannavascalvente/Delaunay/blob/master/doc/images/Voronoi.png)

There are several applications of the Voronoi diagram in real world:

* Computation of the closest point of a set of points to a given point.
* Path (list of areas) between two points.

More details about the Voronoi diagram can be found in this [link](https://en.wikipedia.org/wiki/Voronoi_diagram) in the wikipedia.

## Voronoi algorithms

As defined above, the Voronoi diagram is formed by a set of areas that determines the portion of the plane where all points are closer to the seed region point than to any other point of the plane. So, a Voronoi diagram has an area for every point of the set.

Every Voronoi face is a closed polygon whose centre is a point of the Delaunay triangulation set. The points of such polygons are the circumcentres of every triangle of the Delaunay triangulation, that before the Voronoi algorithm starts are unknown, and so they must be computed along the process.

The Voronoi area can be computed using two different triangulation as the initial figure: using a Delaunay triangulation built from the star triangulation, or using a Delaunay triangulation built using the Incremental algorithm. Any of those algorithms builds the same Voronoi diagram, but the algorithms are different (mainly because of the imaginary faces of the incremental algorithm). Both algorithsm are detailed below.

### From star triangulation

### From incremental algorithm 

The incremental algorithm has built imaginary faces along the building process. As detailed above, the circumcentres of every face must be computed and this is the first step in this algorithm: every non imaginary face is processed recovering the three points of every triangle and building the circle that passes through the three points.

Once computed the centres, the second step of the algorithm lies in building the polygons that encloses any single point of the triangulation.

