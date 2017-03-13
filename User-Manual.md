This section describes the basic configuration parameters that the user needs to know to be able to executed the application and modify the parameters to customize the application.

The application executes in three different modes:

* **Visual:** it displays a canvas where the set of points and any figures are displayed. The application is configured using a txt file that can be modified by the user and read by the application on-the-fly. A menu displays all the options that can be executed by the user. The options displayed depend on the current figure. A full description of this mode is described in the [Visual mode](https://github.com/juannavascalvente/Delaunay/wiki/Visual-mode).

* **Test:** allows to execute tests to check that the modifications made to the source code does not impact on the software. Tests can be added as required and it is recommended to add new tests if new features are added. A full description of the tests architecture, how to execute them and how to add new tests can be found in the [Test mode section](https://github.com/juannavascalvente/Delaunay/wiki/Test-mode).

* **Statistics:** some metrics can be obtained from the source code. To execute the application in this mode the source code must be compiled using the STAT flag. A full list of the metrics that can be obtained are listed in the [Statistics mode](https://github.com/juannavascalvente/Delaunay/wiki/Statistics-mode).

* **Performance:** different algorithms can be executed to obtain the figures. To be able to compare the resources required by any algorithm (memory, CPU-time) some tests have been added that allow the user to obtain such metrics. A full description of the performance metrics can be found in the [Performance mode](https://github.com/juannavascalvente/Delaunay/wiki/Performance-mode).

Every section listed above includes how to execute the application in that modes and the main parameters that can be modified by the user.