The convex hull of a set of points is a figure that encloses all other points of the set inside it. This idea is  illustrated in the figure included below:

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

More information about the convex hull can be found in [wikipedia](https://en.wikipedia.org/wiki/Convex_hull).

Implementation details

The first approach to compute the convex hull of a set of points would be to get three random points and build the triangle. Once computed, for every other point of the set it is necessary to check if the point is internal to the triangle 