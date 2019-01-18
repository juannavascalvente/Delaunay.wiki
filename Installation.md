## **Software description**

The application has been developed in C++ and using Ubuntu as the development target machine. The code has been implemented trying to avoid any dependency on the OS, avoiding also any call to specific commercial library implementations (i.e. Windows threads).

The core of the source code application does not have any dependency on any library, but the visual execution uses openGL as the graphic engine. Also it uses openMP to improve the performance of the application, so it is required to have it installed (most c++ compilers include it) to fully exploit the performance of the application.

### **Available distributions**

The list of distributions where the software has been already tested are:

* Ubuntu 14.04.05
* Ubuntu 16.04
* Ubuntu 16.10
* CentOS 6.8 (64 bits)
* Fedora 25

As soon as it is tested in any other platform it will be included in the list included above.

### **Installation**

First it is necessary to download the source code to any folder in your computer. First create a folder where you want to download the source code and move to that folder. It is necessary to have git installed on your computer. If don't, just type the following commands:

```
sudo apt-get update
sudo apt-get install git 
```

To download the source code execute the command included below:

`git clone https://github.com/juannavascalvente/Delaunay.git`

Once executed this command you will find a `Delaunay` folder in the directory where you have downloaded the source code. 

Before compile the software it could be necessary to install some dependencies, depending on the software already installed in your machine. The software or tools required are listed below:

* git
* g++
* openGL

To install all required dependencies just executed the following commands (git was installed previously):

```
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install git g++ freeglut3-dev
```

Install google test:

```
sudo apt-get install libgtest-dev
sudo apt-get install cmake # install cmake
cd /usr/src/gtest
sudo cmake CMakeLists.txt
sudo make
sudo cp *.a /usr/lib
```

This command install the dependencies in an Ubuntu distro (to check other distributions visit the [other distributions](https://github.com/juannavascalvente/Delaunay/wiki/Other-distributions) link and check the [list of distributions](#Available-distributions) listed above).

### **Compilation**

To compile the application, move to the `Delaunay` folder and just type `make` in that directory and the compilation process will start. 

Once compiled, you will find a `geometric` executable in your folder. To check the compilation has been successfully please type the command `./geometric` and an usage message will be printed.

The installation process has finished at this point. Please, read the user documentation before use the software to fully understand how to use the application. There is a full [documentation section](https://github.com/juannavascalvente/Delaunay/wiki/User-Manual) that includes an user manual.