# Examples
Filenames for LARA have the `.lara` extension

## Simple Lat instantiation
`example01.lara`
```javascript
import lat.Lat;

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