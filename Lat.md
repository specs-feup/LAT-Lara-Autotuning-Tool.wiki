
### **Lat**
The main class for the tool, this will represent a region to autotune and all the associated configurations and hold all the variables and methods to invoke.

##### Properties

 - `name` - the name of the region to be tuned (useful for debug and results section);
 - `scope` - a **joinpoint** defining where the variables to be tuned are and where their values will be tuned;
 - `measure` - a **joinpoint** that specifies the region for the timing to happen, if none is specified then the scope will be used;
 - `variables` - a list of **LatVar** that specifies the actual variables in the code and the values they will assume;
 - `searchType` - Specify how to search for the best match with the given variables. The possibilities are _dependent_ and _independent_ or _custom_. _Dependent_ search will execute every combination of the variables whereas _independent_ search will execute each variable's variation while keeping every other variable to their default. See [Global constants](#global-constants) for more info. _Custom_ search will happen if you specify a value for the **searchGroups** variable;
 - `searchGroups` - A list of variable lists that will specify which variables to tune dependently. From 3 variables: `a`,`b` and `c`: `[a,b]` and `[a,c]` means that variables `a` and `b` will be tuned _dependently_ while keeping the value of `c`, and afterwars `a` and `c` will be tuned _dependently_ while keeping the value of `b`. In this example, `[a]`,`[b]`,`[c]` would be the same as _independent_ search and `[a,b,c]` would the same as _dependent_ search;
 - `numTests` - How many tests to perform for each variant;
 - `removeDuplicates` - If true, every variant generated will be tested to assert if it is unique, for large amounts of variants this becomes an expensive process as its time complexity is O^n, if you belive the number of duplicate variants is small and that the cost of creating and executing those variants is smaller than that of removing those duplicates then you should set it to false, its default value is true;
 - `clearCode` - Define whether the generated code variants will be deleted or not;
 - `verbose` - Turn verbose output on and off;
 - `abort` - Define if the tool will stop upon error from one of the variants;
 - `timeout` - Define the maximum amount of time the execution of the tool can take before stopping, in seconds. 0 means there is no timeout;
 - `outputFolder` - The directory where the output code and results appear. The generated code will appear in that folder under the folder `/output` and the results under the folder `/results`. Inside the `/output` folder there will be a folder for each variant source code named accordingly to its index in execution: the first variant will be in the folder `/output/1` and so forth.
 - `conservativeReplacement` - Boolean. If `false` than Lat will replace all read uses of a variable in the `scope`, if `true` Lat will replace all read uses of a variable until the first write is found, so that all the following reads use this write value. 
 - `cmaker` - A [CMaker](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/CMaker) variable that holds the configurations to run [CMake](https://cmake.org/), by creating a `Makefile`, and then building the code, creating an executable for each code variant generation. This variable has to be set manually, although there is a default configuration, but it may not work on your machine. This is because there are many tools to process a `Makefile` and you may have for instance `nmake` installed rather than `make` on your computer. See [SetUp](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/Setup) and [CMaker](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/CMaker) to better understand this variable. To load the default value for `cmaker`, call `lat.loadCmaker()` and then you can directly edit only the properties of `cmaker` you need.

###### Variables, searchGroups and searchType behaviour
If the `searchType` is set to either _dependent_ or _independent_, the `searchGroups` will be created accordingly with the supplied variables; the content of `searchGroups` will be cleared immediately, but the groups generation is done when `tune()` is called, since more variables can be added in the meantime. 

If any `searchGroup` is supplied, the value of `searchType` will be set to _custom_ and when `tune()` is called those groups are the ones used for the variants generation. 

Essentially, either you choose _dependent_ or _independent_ search or you specify _custom_ `searchGroups`. You can do any action as many times as desired before calling `tune()` as only the last will be considered.

##### Defaults

|      property     |   default   |        accepted        |
|:-----------------:|:-----------:|:----------------------:|
|       `name`      |   required  |         string         |
|      `scope`      |   required  |        joinpoint       |
|     `measure`     |    scope    |        joinpoint       |
|    `variables`    |      []     |         LatVar         |
|   `searchGroups`  |      []     |     lists of Latvar    |
|    `searchType`   | independent |  LatConst.SEARCH_TYPE  |
|     `numTests`    |      1      |      unsigned int      |
| `removeDuplicate` |     true    |         boolean        |
|    `clearCode`    |     true    |         boolean        |
|     `verbose`     |     true    |         boolean        |
|      `abort`      |    false    |         boolean        |
|     `timeout`     |      0      |      unsigned int      |
|    `outputFolder`   |  curent dir | absolute/relative path |
|`conservativeReplacement`| false |         boolean        |

##### Methods

As for the **Lat** constructors you can specify as many parameters as you want, although you will only be able to invoke the other methods after `name` and `scope` are define, here are some common constructor forms:

 - `Lat()` - Empty constructor, this creates an empty **Lat** that cannot be used until the required parameters are set: `name` and `scope`;
 - `Lat(name, scope)` - Constructor, with the required parameters only;
 - `Lat(name, scope, variables, measure, searchType, numTests, removeDuplicates, clearCode, verbose, abort, timeout, outputFolder)` - Constructor, apart from the first two parameters (`name` and `scope`) all the other variables are optional, but must be supplied in this order;
 - `tune()` - Start the tuning of the code. Generates the variants. Compiles the variants. Executes the variants. Parses the results. Creates a report under `outputPath/<name>/results/report_<name>_<tuneCount>.html`
 - `toConfig(filename)` - Save the current properties of the **Lat** instance to a `.json` file for future reuse, including the variables inside it;
 - `fromConfig(filename)` - Load a `.json` file into a Lat instance - this does not load variables and searchGroups, only the main configurations;
 - `countVariants()` - Returns an int with the number of variants the current configuration will execute, this is the value of running all possible combinations and duplicate instances may be accounted for;
 - `getResults` - returns a copy of the processed results, to process them call `parseResults`, here is an example of the output of the results variable, in case you want to perform some sort of operation on it (the array `tuneOperation->overall->times` is always sorted from the best to the worst result):

 ```json
{
    "blocks_0": {
        "overall": {
            "best_variant": "1",
            "best_time": 400,
            "times": [{ "variant": "1", "time": 400 }, { "variant": "1", "time": 400 }, { "variant": "1", "time": 500 }, { "variant": "1", "time": 500 }, { "variant": "1", "time": 900 }, { "variant": "0", "time": 42800 }, { "variant": "0", "time": 42800 }, { "variant": "0", "time": 42800 }, { "variant": "0", "time": 43200 }, { "variant": "0", "time": 43700 }]
        },
        "per_variant": {
            "0": { "avg": 43060, "times": [43700, 42800, 42800, 42800, 43200] },
            "1": { "avg": 540, "times": [400, 900, 500, 400, 500] }
        }
    },
    "blocks_1": {
        "overall": {
            "best_variant": "1",
            "best_time": 400,
            "times": [{ "variant": "1", "time": 400 }, { "variant": "1", "time": 500 }, { "variant": "0", "time": 42400 }, { "variant": "0", "time": 42800 }]
        },
        "per_variant": {
            "0": { "avg": 42600, "times": [42800, 42400] },
            "1": { "avg": 450, "times": [500, 400] }
        }
    }
}
 ```
 
 #### Setters
 Return a reference to the object so you can have chained calls:

 - `setName(name)`
 - `setScope(scope)`
 - `setMeasure(measure)`
 - `setVariables(variables)`
 - `addVariable(LatVar)`
 - `setSearchGroups(searchGroups)`
 - `addSearchGroup(searchGroup)` - a search group is a list of one or more LatVar variables that 
 - `setSearchType(searchType)` - only `LatConst.SEARCH_TYPE.INDEPENDENT` and `LatConst.SEARCH_TYPE.DEPENDENT` accepted. If you change this after you have set any `searchGroups`, the searchGroup specifications will be reset accordingly (see [properties](#properties)). If you have set any searchGroups, the value of searchType will be `LatConst.SEARCH_TYPE.CUSTOM`;
 - `setNumTests(numTests)`
 - `setRemoveDuplicates(removeDuplicates)`
 - `setClearCode(clearCode)`
 - `setVerbose(verbose)`
 - `setAbort(abort)`
 - `setTimeout(timeout)`
 - `setOutputFolder(outputFolder)`
 - `setConservativeReplacement(conservativeReplacement)`
 - `setCmaker(cmaker)` - see [CMaker](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/wiki/CMaker) to understand what `cmaker` is.
