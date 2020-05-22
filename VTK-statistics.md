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
It is important to remind that MultiStatistic is simply a Statistic which takes a tuple as templated parameters:
```
template <class... Args>
using MultiStatistic = Statistic<std::tuple<Args...>>;
```
As a result, `MultiStatistic<uint64_t, int, double>` is the same as a `Statistic<std::tuple<uint64_t, int, double>>`

StatVTK needs three parameters for the collection : 
* The time of the event collected (uint64_t)
* The port number of the component (int)
* The value of the intensity collected (double)

The collection is done through the method : 
```
void addData_impl(uint64_t time, int port, double intensity);
```
A traffic_event is created using the time, port and intensity parameters. Its structure is very simple since it contains only a concatenation of these parameters. Once the traffic_event is created, it is inserted into a traffic_event_map.


## StatisticOutputEXODUS
The StatisticOutputEXODUS inherits from the StatisticOutput templated class : 
```
class StatisticOutputEXODUS : public StatisticOutput

public:
...
void output(StatisticBase* statistic, bool endOfSimFlag) override;
void endOfSimulation() override;
...

private:
std::multimap<uint64_t, traffic_event> m_traffic_progress_map;
```

The _output_ method aims to concatenate all of the statistic _traffic_event_map_  into the _m_traffic_progress_map_ of the class : 

For the StatVTK case, it is not possible to fill it partially like it is done for other rows/columns output formats. That's why, the file is filled once at the end of the simulation.

If the architecture contains 12 switches and a switch contains 14 ports, that means the _output_ method with the parameter `endOfSimFlag` set to _True_ will be called 12 * 14 = 168 times. Each of these times, the m_traffic_progress_map is increased using the current statistic _traffic_event_map_.

Finally, the _endOfSimulation_ method aims to generate the exodus file using the  _traffic_event_map_ and the topology of the component.

TODO: How the exodus file is filled (using VTK)

# How to enable the statistic in a python parameters file
The way that the VTK statistic can be enable is the same as for others [statistics](http://sst-simulator.org/SSTPages/SSTDeveloperSSTStatisticsAPI/)

For instance, the end of the python parameters file should contains : 
```
sst.enableStatisticForComponentType("macro.snappr_switch",'traffic_intensity',{"type":"sst.StatVTK"})
sst.setStatisticOutput("sst.statisticoutputexodus")
```

In this example, the _sst.StatVTK_ will be activated for the _macro.snappr_switch_ component and uses the _traffic_intensity_ registered by the some compatible components to do the collection. The _sst.statisticoutputexodus_ activates the _exodus_ output.

More details about how _traffic_intensity_ is registered are available [here](https://github.com/mperrinel/sst-macro/wiki/How-to-make-a-component-compatible-with-StatVTK).


