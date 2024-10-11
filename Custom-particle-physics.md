Here we will discuss how files that detail the particle yield per WIMP annihilation are structured. We follow the same convention as used by [PPPC4DMID](http://www.marcocirelli.net/PPPC4DMID.html), that is, files for your own custom models should be specified as follows

| Column 1 | Column 2 | Column 3|
| -------- | -------- | -------- |
| mass (GeV) | log10(E/mass) | dN/dlog10(E/mass) |

For custom models the file name is structured as follows: `partModel_AtProduction_x.dat`, where x can be 'positrons', 'gammas', 'neutrinos_e', 'neutrinos_mu, or 'neutrinos_tau' (these being the final state particles of interest). 

For instance, if I have a file called `dark_custard_AtProduction_positrons.dat` this corresponds to `partModel = dark_custard` and the file contains the positron yields from annihilation/decay. 

Note that the code assumes the input files are for annihilation and uses half the specified WIMP mass to get the yields for decay from the same tables. This can be disabled by setting the `decay_input` parameter in the `part_data` dictionary to `True`.


