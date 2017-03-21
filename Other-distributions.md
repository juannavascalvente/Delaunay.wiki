### Other distributions

The distribution used to develop and test the application has been Ubuntu, but it has been also tested that it can be installed and executed in other distributions. The following sections list those distributions and the steps required to install it.

### CentOS

The application has been tested in CentOS 6.8 (64 bits) but it should be able to executed in any other similar releases of this distribution as there are no special dependencies in the software (other than openLG and openMP).

There are some dependencies that must be installed before compile the software. Those dependencies can be installed executing these commands in the command line:

`yum install -y git gcc-c++ mesa-libGLU-devel freeglut-devel`

Once installed those dependencies the application ca be compiled following the instructions included in the [compilation section](https://github.com/juannavascalvente/Delaunay/wiki/Installation/#compilation).

### Fedora

To install the dependencies in Fedora just execute the same commands as in CentOS.