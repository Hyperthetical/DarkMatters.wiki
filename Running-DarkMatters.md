To run DarkMatters you need to have all your dictionaries sorted out. This can be done by calling the method `dark_matters.calculations.runChecks`. If you use the `dark_matters.calculations.runCalculation` method, all checks are done for you.

# Set your path

    import sys
    sys.path.append(dark_matters_path)

Where `dark_matters_path` is the file-path to the git repository folder (the parent folder of dark_matters)

# Import your methods
There are 3 main things you would import: 

    from dark_matters.input import readInputFile
    from dark_matters.calculations import runCalculation
    from dark_matters.output import makeOutput

# Import your dictionaries
Now you can use `readInputFile` to import your dictionaries. Let's say you have a file with all your dictionaries: `calculation_info_file`. We would do the following

    dataSets = readInputFile(calculation_info_file)

dataSets now holds all of the input dictionaries.

# Running your calculations

We use the fully specified method 

    outData = runCalculation(**dataSets,overWriteElectrons=True,clear="all")`

It requires all the dictionaries as parameters and has two optional arguments. Now outData will be a dictionary containing a full set of all DarkMatters dictionaries, with a populated dictionary in `calcData['results']`.

## overWriteElectrons
If this is True then any existing data in `calcData['results']['electronData']` is over-written. If False, then only missing values will be filled in.

## clear
This can be either 'all', 'observables', or 'final'. For 'all', all entries in `calcData['results']` are cleared out before calculations are done. For 'observables', everything in `calcData['results']` is cleared except `calcData['results']['electronData']`. Finally, with 'final', only `calcData['results']['finalData']` is cleared.

The point of this is to allow you to recalculate observables without needing to recalculate electron distributions. 