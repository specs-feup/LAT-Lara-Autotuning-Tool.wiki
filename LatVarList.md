
### LatVarList
Inherits from [LatVar](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVar) - see it's API definition for more info.

Used to define a variable that varies withtin a the values of a list.

##### Properties
 - `elements` - a list of values that this variable can assume. The default is an empty list;
 - `elementIndex` - The position of the next element to return, if `elementIndex > elements.size`. The default is 0.   

##### Methods
 - `LatVarList(name, elements, type)` - Constructor, elements is optional and can be changed through the property. 
    