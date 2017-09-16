# Examples
Between each example only the lines with comments represent new information from the previous examples.

Filenames for LARA have the `.lara` extension. 

## Lat "Hello World"
`example01.lara`
```javascript
import lat.Lat; //make Lat accessible in this Lara file

var lat = new Lat("myFirstLat"); //this is just the name that the tuning operation will have
var x = new LatVarList("x", [10, 20, 30]); //a simple LatVarList variable, 'x' should be the name of a variable in your source code
lat.addVariable(x); //add 'x' to the current tuning operation

//LARA select and apply is used to capture a loop joinpoint from your source code
select loop end
apply 
    lat.setScope($loop); //set the lat scope as the loop 
    break; //use just the first loop found, in case there is more than one
end

lat.tune(); //generate the variants by changing x to 10, 20 and 30, and generating a report with the results
```


## Lat with custom CMaker makeCommand
`example01.lara`
```javascript
import lat.Lat;

...

lat.loadCMaker(); //loads the default cmaker variable into lat.cmaker
lat.cmaker.setMakeCommand("nmake"); //assume you don't have make installed, but you have nmake
lat.tune(); 
```

## Lat with two variables - searchType dependent option 1
`example01.lara`
```javascript
import lat.Lat;

...

var x = new LatVarList("x", [10, 20, 30]); //values: default, 10, 20, 30
var y = new LatVarRange("y", 1, 5);        //values: default, 1, 2, 3, 4
lat.setVariables([x, y]); //add both variables for the tuning operation

lat.setSearchType(LatConst.SEARCH_TYPE.DEPENDENT);//by default lat.searchType is independent
lat.tune(); 
```

## Lat with two variables - searchType dependent option 2
`example01.lara`
```javascript
import lat.Lat;

...

var x = new LatVarList("x", [10, 20, 30]); //values: default, 10, 20, 30
var y = new LatVarRange("y", 1, 5);        //values: default, 1, 2, 3, 4
lat.setSearchGroups([x, y]); //add both variables for the tuning operation, in a dependent searchGroup

lat.tune(); 
```

## Lat with two variables - searchType independent option 1
`example01.lara`
```javascript
import lat.Lat;

...

var x = new LatVarList("x", [10, 20, 30]); //values: default, 10, 20, 30
var y = new LatVarRange("y", 1, 5);        //values: default, 1, 2, 3, 4
lat.setSearchGroups([x], [y]); //add both variables for the tuning operation, in an independent searchGroup
//notice they are part of different searchGroups now

lat.tune(); 
```