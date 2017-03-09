This section describes the visual mode of the application. In this mode the user can visualize the figures as they are built during the execution. Some of the parameters of the application can be controlled using the input configuration file (if you find useful to add new parameters please visit the [contact me](https://github.com/juannavascalvente/Delaunay/wiki/Contact) section to send us an email).

The visual mode can be executed just typing the command `./Delaunay -visual configFile`. This will open the canvas where the data is displayed and the user can start to use the application. A default configuration file is created in the root folder of the project when downloading the source code (named `config.txt`). There is [configuration file template](https://github.com/juannavascalvente/Delaunay/wiki/Configuration-file-template) where all attributes are described.

Once executed, the canvas is displayed and bu clicking the right button of the mouse a set of menus are displayed where the user can select different options. Depending on the data generated during the execution, some menu entries will be displayed or not, i.e. if there is no triangulation, the Voronoi entry will not be displayed.

The initial menu displays the following menu entries:

* **Data set**: generates the data reading from files or generating the data.
* **Read parameters**: reads the parameters of the configuration file. If the user modifies any parameter of the configuration file it is necessary to click this option to update the application values.
* **Quit**: exits the application.

### Data set:

* **Generate randomly**: generates a set of points distributed randomly in the canvas.
* **Generate clusters**: generates the set of points grouped in clusters.
* **Read points from flat file**: read points from a flat file. The format of the input file is the number of points to read and then as many points as indicated in the first value of the file, where every point has a X and Y coordinate.
* Read points from DCEL file:PENDING
* Read DCEL:PENDING
* Read Voronoi:PENDING
* Read Gabriel:PENDING

As explained above, the list of options that a menu will display depends on the options selected before. All menu options are described below, indicating what data they depend on:

### Triangulation menu:
* **Star triangulation**: It builds a star triangulation (INCLUDE LINK). PRE: set of points.
* **Delaunay triangulation:** It builds the Delaunay triangulation using the incremental algorithm (INCLUDE LINK). PRE: set of points

### Figures menu:

* **Convex hull:** draws the set of points and its convex hull. PRE: triangulation computed.
* **Circumcentres**: draws the triangles circumcentres.  PRE: triangulation computed.
* **Edges circles**: for each edge it draws a circle whose centre is the edge middel point. PRE: triangulation computed.
* **Voronoi**: draws the Voronoi diagram. PRE: Delaunay computed.
* **Closest to a given:** locates the closest point of the set to an input point. PRE: Delaunay computed.
* **Two closest points:** locates the two closest points of the set. PRE: Delaunay computed.
* **Locate face:** locates the triangle of the Delaunay triangulation where a given point falls into. PRE: Delaunay triangulation.
* **Triangulation path:** draws the line between two input points and highlights the faces of the Delaunay triangulation visited by the line. PRE: Delaunay triangulation.
* **Filter edges**: filter the edges whose length is lower than a given threshold. PRE: triangulation computed.
* **Gabriel**: draws the Gabriel graph of the set of points. PRE: Voronoi diagram-
* **Voronoi path**: draws the line between two input points and highlights the faces of the Voronoi diagram visited by the line. PRE: Voronoi diagram.

### Export menu:

PENDING

### Information menu: 

Displays information about the elements drawn in the canvas. The options in this menu are:

* **DCEL info:** points, edges and faces identifiers of a triangulation. PRE: Delaunay triangulation.
* **Voronoi info:** points, edges and faces identifiers the Voronoi diagram. PRE: Voronoi diagram.

### Clear menu: 

Clears all data from screen and resets the status (there is not set of points).

### Zoom menu: 

Not implemented yet. It zooms the square selected with the mouse.