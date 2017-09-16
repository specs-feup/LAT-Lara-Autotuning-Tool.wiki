
## Global Constants

There are a few values that Lat requires that are grouped in the **LatConst** class, namely:

1. SEARCH_TYPE - An enum used to specify the search, values: 
   - `LatConst.SEARCH_TYPE.INDEPENDENT`
   - `LatConst.SEARCH_TYPE.DEPENDENT`
   - `LatConst.SEARCH_TYPE.CUSTOM`
2. OUTPUT_TYPE - An enum used to specify how to print the variable when generatin variants:
   - `LatConst.OUTPUT_TYPE.AUTO` - will detect int, string, omp, ...
   - `LatConst.OUTPUT_TYPE.CHAR` - force the output to be 'a' instead of "a"
   - `LatConst.OUTPUT_TYPE.STRING` - force the output to be "1" instead of 1