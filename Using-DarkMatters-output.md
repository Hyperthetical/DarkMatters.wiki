# Output data structure
All output is stored in calcData['results']. Several things can be found here:

|Property | Description |
| ----------- | ---------- | 
| calcData['results']['finalData'] | Final results of your calculation |
| calcData['results']['electronData'] | Electron distribution |
| calcData['results']['primaryEmData'] | Emissivity for 'pgamma' |
| calcData['results']['secondaryEmData'] | Emissivity for 'sgamma' |
| calcData['results']['radioEmData'] | Emissivity for 'radio' |
| calcData['results']['units'] | Unit dictionary for results|

## finalData

The form of this varies for different calcMode's. It takes the form of a list of arrays (1 for each WIMP mass used). For 'flux' or 'jflux' the arrays are 1-dimensional objects whose axis corresponds to frequency values specified (units of Jy). For 'sb' they are a 2-dimensional arrays with axes of frequency and angular radius (units of Jy/arcminute<sup>2</sup>). 

## electronData

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freqMode was one of: radio, sgamma, gamma, all. It takes the form of 2-dimensional array, one axis being electron energy and the other radius. Units of GeV cm<sup>-3</sup> (to remove the energy unit divide by the electron mass in GeV).   

## primaryEmData

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freqMode was one of: pgamma, gamma, all. It takes the form of 2-dimensional array, one axis being frequency and the other radius. Units of GeV cm<sup>-3</sup>.  

## secondaryEmData

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freqMode was one of: sgamma, gamma, all. It takes the form of 2-dimensional array, one axis being frequency and the other radius. Units of GeV cm<sup>-3</sup>.  

## radioEmData

Again this is a list of array objects (1 per WIMP mass used).
This is **None** unless your freqMode was one of: radio, all. It takes the form of 2-dimensional array, one axis being frequency and the other radius. Units of GeV cm<sup>-3</sup>.

# Storing and loading results
You can store calculations in files and re-load them for later use.

## Storing results
You can store results via the method `output.makeOutput(calcData,haloData,partData,magData,gasData,diffData,cosmoData,outMode="yaml",tag=None,emOnly=False)`
Such output will be assigned a name based on the calculation parameters.

### outMode
The output file format. Options are yaml and json. The default is yaml.

### tag
This is a tag you can specify, it will add this string into the automatically generated file name

### emOnly
If False, all data is written to the output file. If True, the calcData['results']['finalData'] will be left out.

## Loading results
To load output simply use the `data = input.readDMOutput(fName)` method, where fName is the file path you wish to load. `data` will be a dictionary containing all of the DarkMatters dictionaries written to the output file.