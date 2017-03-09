Visual execution mode

This section describes the visual mode of the application. In this mode the user can visualize the figures as they are built during the execution. Some of the parameters of the application can be controlled using the input configuration file (if you find useful to add new parameters please visit the [contact me](https://github.com/juannavascalvente/Delaunay/wiki/Contact) section to send us an email).

The visual mode can be executed just typing the command `./Delaunay -visual configFile`. This will open the canvas where the data is displayed and the user can start to use the application. A default configuration file is created in the root folder of the project when downloading the source code (named `config.txt`). There is configuration file template where all attributes are described.

Once executed, the canvas is displayed and bu clicking the right button of the mouse a set of menus are displayed where the user can select different options. Depending on the data generated during the execution, some menu entries will be displayed or not, i.e. if there is no triangulation, the Voronoi entry will not be displayed.

The initial menu displays the following menu entries:

* **Data set**: generates the data reading from files or generating the data.
* **Read parameters**: reads the parameters of the configuration file. If the user modifies any parameter of the configuration file it is necessary to click this option to update the application values.
* **Quit**: exits the application.

The "_Data set_" menu contains also other menu entries, that are described as follows:

* **Generate randomly**: generates a set of points distributed randomly in the canvas.
* **Generate clusters**: generates the set of points grouped in clusters.
* **Read points from flat file**: read points from a flat file. The format of the input file is the number of points to read and then as many points as indicated in the first value of the file, where every point has a X and Y coordinate.
* Read points from DCEL file:
* Read DCEL:
* Read Voronoi:
* Read Gabriel:

