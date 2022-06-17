To run DarkMatters you need to have all your dictionaries sorted out. This can be done by calling the method `dark_matters.calculations.runChecks`. If you use the `dark_matters.calculations.runCalculation` method, all checks are done for you.

# runCalculation

This method is fully specified as `runCalculation(calcData,haloData,partData,magData,gasData,diffData,cosmoData,overWriteElectrons=True,clear="all")`

It requires all the dictionaries as parameters and has two optional arguments. The output is the full set of dictionaries, with a populated dictionary in `calcData['results']`.

## overWriteElectrons
If this is True then any existing data in `calcData['results']['electronData']` is over-written. If False, then only missing values will be filled in.

## clear
This can be either 'all', 'observables', or 'final'. For 'all', all entries in `calcData['results']` are cleared out before calculations are done. For 'observables', everything in `calcData['results']` is cleared except `calcData['results']['electronData']`. Finally, with 'final', only `calcData['results']['finalData']` is cleared.

The point of this is to allow you to recalculate observables without needing to recalculate electron distributions. 