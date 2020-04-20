This document aims to explain how to compile SST. The installation instruction is written for MAC and can also work for Linux with some minor differences.

# Environment (MAC)
Make sure the /opt/local/bin is in your path. If it is not the case, you can add it with this command:
```
export PATH=/opt/local/bin:$PATH
```
# Python
Python 2 is currently required to success the compilation. If you have many installation of python 2 or 3, you can make the python 2.7 become the default with these commands (works directly on MAC):
```
sudo port select --set python python27
sudo port select --set pip pip27
```
# Compilation
sst-macro can be compiled with different options provided at the configuration step. The focus will be done here with the use of an external sst-core and VTK. Also, the compiler **gcc** is used to do the compilation. This choice has been done to be compatible with the code coverage.

* [sst-core](https://github.com/mperrinel/sst-core)
* [VTK 8.1.1](https://github.com/Kitware/VTK/archive/v8.1.1.tar.gz)

## Compilation of vtk
TODO

Let's assume that $VTK-INSTALL is the path where you have installed VTK

## Compilation of sst-core
Clone the [source](https://github.com/mperrinel/sst-core.git) and checkout the **devel** branch.
Let's assume that $SST-CORE-PATH is the sst-core source path and $SST-CORE-INSTALL is sst-core install path.

Open a terminal on the set-source directory and follow these compilation steps:
```
cd $SST-CORE-PATH
sh autogen.sh
mkdir build
cd build
../configure --prefix=$SST-CORE-INSTALL MPICC=/opt/local/bin/mpicc-openmpi-mp MPICXX=/opt/local/bin/mpicxx-openmpi-mp CC=/usr/bin/gcc CXX=/usr/bin/g++```
make
make check
make install
make install-check
```


## Compilation of sst-macro
The configuration here is done with an external sst-core and VTK 8.1.1.

Clone the [source](https://github.com/mperrinel/sst-macro.git) and checkout the **devel** branch.
Let's assume that $SST-MACRO-PATH is the sst-macro source path and $SST-MACRO-INSTALL is sst-macro install path.

```
cd $SST-MACRO-PATH
sh autogen.sh
mkdir build
cd build
../configure --prefix=$SST-MACRO-INSTALL --with-vtk=$VTK-INSTALL --enable-vtk=8.1  --with-sst-core=$SST-CORE-INSTAL  MPICC=/opt/local/bin/mpicc-openmpi-mp MPICXX=/opt/local/bin/mpicxx-openmpi-mp CC=/usr/bin/gcc CXX=/usr/bin/g++```
make
make check
make install
make install-check
```