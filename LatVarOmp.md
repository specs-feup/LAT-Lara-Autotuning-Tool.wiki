### LatVarOmp
Inherits from [LatVar](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVar) - see it's API definition for more info.

Used to control the values of [OpenMP](http://www.openmp.org/) pragmas (an API specification for parallel programming).

##### Properties
 - `scheduleTypes` - OpenMP schedule types, this is a list of values. Accepted values are: `dynamic, static, guided, auto or runtime`; 
 - `scheduleChunkSize` - a [LatVarList](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarList) or [LatVarRange](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarRange) variable that holds the values that the OpenMP schedule chunk size will hold; 
 - `numThreads` - a [LatVarList](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarList) or [LatVarRange](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarRange) variable that holds the values that the OpenMP pragma will hold for the number of threads. 

##### Methods
 - `LatVarOmp(name, scheduleTypes, scheduleChunkSize, numThreads, type)` - Constructor, type is optional.