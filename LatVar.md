
### **LatVar** 
The parent class for representing a named variable. This works like a Java Interface or a C++ Virtual Class. It must not be used directly by the user, it is here to show what properties and methods it's [children classes](#children-classes) have by default.

##### Properties
 - `name` - the variable name in the scope specified, it must be unique.
 - `type` - [optional] the type of the variable in the code, this will be used when changing the ast so that there is no ambiguity when generating the variants. For instance, a char variable is not printed the same way a string is. Allowed values: `LatConst.OUTPUT_TYPE.`(`AUTO`, `STRING`, `CHAR`), see [Global constants](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/Global-Constants). Default is `LatConst.OUTPUT_TYPE.AUTO`.

##### Methods
 - `getNext()` - private method used for obtaining the next value for the variable, it returns an object containing some useful information, which includes the next value for the variable, for example `{ type: LatConst.OUTPUT_TYPE.AUTO, value: 0, default: false }`, the first time it is called, it returns a variable with the `default` property set to false, in all it's children as well, so that the variants can contemplate the default values as well;
 - `hasNext()` - private method used for checking if there are still elements to use;
 - `countElements()` - private method used to get the number of elements each LatVar produces;
 - `restart()` - private method that restarts the variable to its first element;
 - `setType(type)` - setter for type, it validates the supplied value, must be one of `OUTPUT_TYPE`, see [Global constants](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/Global-Constants).

#### Children Classes
It is not to be invoked on its own, choose one of the following **accessible** sub-classes, that inherit its properties and methods:

* [LatVarList](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarList)
* [LatVarRange](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarRange)
* [LatVarOmp](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVarOmp)