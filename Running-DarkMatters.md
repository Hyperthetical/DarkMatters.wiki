To run DarkMatters you need to have all your dictionaries sorted out. This can be done by calling the method `dark_matters.calculations.run_checks`. If you use the `dark_matters.calculations.run_calculation` method, all checks are done for you.

# Set your path

    import sys
    sys.path.append(dark_matters_path)

Where `dark_matters_path` is the file-path to the git repository folder (the parent folder of dark_matters)

# Import your methods
There are 3 main things you would import: 

    from dark_matters.input import read_input_file
    from dark_matters.calculations import run_calculation
    from dark_matters.output import make_output

# Import your dictionaries
Now you can use `read_input_file` to import your dictionaries. Let's say you have a file with all your dictionaries: `calculation_info_file`. We would do the following

    data_sets = read_input_file(calculation_info_file)

data_sets now holds all of the input dictionaries.

# Running your calculations

We use the fully specified method 

    out_data = run_calculation(**data_sets,over_write_electrons=True,clear="all")`

It requires all the dictionaries as parameters and has two optional arguments. Now out_data will be a dictionary containing a full set of all DarkMatters dictionaries, with a populated dictionary in `out_data['calc_data']['results']`.

## over_write_electrons
If this is True then any existing data in `data_sets['calc_data']['results']['electron_data']` is over-written. If False, then only missing values will be filled in.

## clear
This can be either 'all', 'observables', or 'final'. For 'all', all entries in `data_sets['calc_data']['results']` are cleared out before calculations are done. For 'observables', everything in `data_sets['calc_data']['results']` is cleared except `data_sets['calc_data']['results']['electron_data']`. Finally, with 'final', only `data_sets['calc_data']['results']['final_data']` is cleared.

The point of this is to allow you to recalculate observables without needing to recalculate electron distributions. 