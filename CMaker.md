## CMaker
CMaker is a LARA tool that can be used to generate `cmake` files and create executables automatically.

Lat accepts an instance of `cmaker`. To configure it for your machine you need to know which tool (like `make` or `nmake`) you have on your computer that can generate executables from `Makefile`s. 

### CMaker properties:
 - `name` - you can give any name, since it will be changed later by Lat
 - `minimumVersion` - you can leave this to its default unless you know what you are doing
 - `makeCommand` - 
 - `cxxFlags` - compiler flags, add them by doing `cmaker.addCxxFlags("-flag1", "flag2", ...)`
 - `libs` - libs for the Makefile to reference
 - `generator` - the cmake generator, this will depend on your machine

### Example of CMaker
This is the default value that Lat will use for cmake when `lat.loadCmaker()` is called. If you do not call it and you don't call `lat.setCmaker(cmaker)`, Lat will automatically load the default value when you call `lat.tune()`.

```javascript
var cmaker = new CMaker("tempName")
   .setMinimumVersion("3.0.2")
   .setMakeCommand("make")
   .addCxxFlags("-O3", "-std=c++11")
   .addLibs("stdc++")
   .setGenerator("MinGW Makefiles");
```

If you want to simply change the makeCommand, for instance, you can do:

```javascript
lat.loadCmaker();
lat.cmaker.setMakeCommand("nmake");
```