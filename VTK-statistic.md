# Goal of the VTK statistics
The VTK statistics aims to collect the traffic intensity of all components and ports at any time event, then to output them in a file with the exodus format that permits the file to be read with Paraview.

# Architecture
The VTK statistic is developed as a part of the statistics module of sst-core.
It is composed of two mains classes :
* vtk_stats : Collect the traffic intensity during the simulation.
* StatisticOutputEXODUS : Output the traffic intensity collected in an exodus file.

## StatVTK
The vtk_stats inherits from the MultiStatistic templated class.
TODO

## statouputexodus
The StatisticOutputEXODUS inherits from the StatisticOutput templated class.
TODO