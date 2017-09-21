# What next?

 - Lat could be improved by expanding the LatVarOmp to handle more than OpenMP schedules and `num_threads`;
 - Lat could test for both energy and time values, not just time;
 - Lat Report could be expanded to give even more insight into the tunning operation. 
 - All the ISAT examples could be implemented so as to compare both approaches
 - More examples and more detailed Wiki
 - Complete test suite
 - Implement LatVar.type into changeVariantAst, ready but not implemented
 - Automatic conversion from ISAT pragmas to Lat 
 - Make Lat properties `timeout` and `abort` work, if possible
 - Refactor Lat so that the default search method is the extensive one and the use can define a new one, for instance implementing Simulated Annealing. Allowing for custom stop conditions. 
 - Refactor so that the user can specify a custom aspect used to measure, instead of just the time. For example, energy, code length, ...