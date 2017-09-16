
### LatVarRange
Inherits from [LatVar](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/LatVar) - see it's API definition for more info.

Used to define a variable that has a starting value, a finish value, a step incremention and optionally a function to be called to get the next element from the previous. Apart from the `function` property it works like a `for` loop. 

##### Properties
 - `next` - The next value to be returned, this starts equal to `start` and goes until it becomes greater than `stop`, or smaller, if the step is negative; 
 - `start` - The initial value for the variable, **inclusive**; 
 - `stop` - The last value for the variable, **exclsuive**;
 - `step` - The increment to the current value to obtain the next. Default is 1;
 - `callback` - An optional function that generates the value of `next` and that receives the next element in the list. This is useful for mathematical expressions, returning non-numeric values, ...

##### Methods
 - `LatVarRange(name, start, stop, step, callback, type)` - Constructor, `step` and `callback` are optional.  
