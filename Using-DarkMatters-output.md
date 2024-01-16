# Output data structure
All output is stored in calcData['results']. Several things can be found here:

|Property | Description |
| ----------- | ---------- | 
| calc_data['results']['final_data'] | Final results of your calculation |
| calc_data['results']['electron_data'] | Electron distribution |
| calc_data['results']['primary_em_data'] | Emissivity for 'pgamma' |
| calc_data['results']['secondary_em_data'] | Emissivity for 'sgamma' |
| calc_data['results']['radio_em_data'] | Emissivity for 'radio' |
| calc_data['results']['units'] | Unit dictionary for results|

## final_data

The form of this varies for different calc_mode's. It takes the form of a list of arrays (1 for each WIMP mass used). For 'flux' or 'jflux' the arrays are 1-dimensional objects whose axis corresponds to frequency values specified (units of Jy). For 'sb' they are a 2-dimensional arrays with axes of frequency and angular radius (units of Jy/arcminute<sup>2</sup>). 

## electron_data

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freq_mode was one of: radio, sgamma, gamma, all. It takes the form of 2-dimensional array, one axis being electron energy and the other radius. Units of GeV cm<sup>-3</sup> (to remove the energy unit divide by the electron mass in GeV).   

## primary_em_data

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freq_mode was one of: pgamma, gamma, all. It takes the form of 2-dimensional array, one axis being frequency and the other radius. Units of GeV cm<sup>-3</sup>.  

## secondary_em_data

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freq_mode was one of: sgamma, gamma, all. It takes the form of 2-dimensional array, one axis being frequency and the other radius. Units of GeV cm<sup>-3</sup>.  

## radio_em_data

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freq_mode was one of: radio, all. It takes the form of 2-dimensional array, one axis being frequency and the other radius. Units of GeV cm<sup>-3</sup>.

# Storing and loading results
You can store calculations in files and re-load them for later use.

## Storing results
You can store results via the method `output.make_output(calc_data,halo_data,part_data,mag_data,gas_data,diff_data,cosmo_data,out_mode="yaml",tag=None,em_only=False)`
Such output will be assigned a name based on the calculation parameters.

### out_mode
The output file format. Options are yaml and json. The default is yaml.

### tag
This is a tag you can specify, it will add this string into the automatically generated file name

### em_only
If False, all data is written to the output file. If True, the calc_data['results']['final_data'] will be left out.

## Loading results
To load output simply use the `data = input.read_dm_output(f_name)` method, where f_name is the file path you wish to load. `data` will be a dictionary containing all of the DarkMatters dictionaries written to the output file.