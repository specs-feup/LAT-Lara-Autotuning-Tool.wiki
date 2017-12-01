# Smart Search

This example shows how lat can be used for custom search algorithms. For instance simulated annealing. 

The example itself is only good for understanding how to use Lat in a flexible way, through the following functions:
```javascript
lat.prepareForTuning();//generate the variants for further exploration
lat.generateVariantSourceCode(index); //generate and compile the source code for the variant at index
var result = lat.executeVariant(index);//execute the variant at index and return the specified metric (todo when multiple metrics integration is achieved)
lat.removeVariant(index);//remove an undesirable variant form the list of variants to process
lat.filterVariants(function(variant){//allows variants that do not respect the rule to be excluded
  return variant[0].value < (metrics.count * 10) || variant[0].default == false;
});
```

## [Example Source Code](https://github.com/specs-feup/LAT-Lara-Autotuning-Tool/tree/master/examples/SmartSearch/clava/smart_search.lara)
