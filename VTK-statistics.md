# Goal of the VTK statistics
The VTK statistics aims to collect the traffic intensity of all components and ports at any time event, then to output them in a file with the exodus format that permits the file to be read with Paraview.

# Architecture
The VTK statistic is developed as a part of the statistics module of sst-core.
It is composed of two mains classes :
* StatVTK : Collect the traffic intensity during the simulation.
* StatisticOutputEXODUS : Output the traffic intensity collected in an exodus file.

## StatVTK
The StatVTK inherits from the MultiStatistic templated class and is defined in the vtk_stats.h header file:
```
class StatVTK : public MultiStatistic<uint64_t, int, double>
```
It is important to remind that MultiStatistic is simply a Statistic which take a tuple as templated parameters:
```
template <class... Args>
using MultiStatistic = Statistic<std::tuple<Args...>>;
```
So here `MultiStatistic<uint64_t, int, double>` is the same as `Statistic<std::tuple<uint64_t, int, double>>`

StatVTK need three parameters for the collection : 
* The time of the event collected (uint64_t)
* The port number of the component (int)
* The value of the intensity collected (double)

The collection is done through the method : 
```
void addData_impl(uint64_t time, int port, double intensity);
```
A traffic_event is created using the time, port and intensity parameters. Its structure is very simple since it contains only a concatenation of these parameters. Once the traffic_event is created, it is inserted into a traffic_event_map.


## statouputexodus
The StatisticOutputEXODUS inherits from the StatisticOutput templated class.
TODO