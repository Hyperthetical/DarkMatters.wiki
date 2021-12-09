DarkMatters uses a system of dictionaries to keep track of all the various physical properties needed to compute multi-frequency dark matter emissions. Below we will review each dictionary and what properties can be set.

# partData 

This dictionary contains particle physics information, i.e. what happens when your WIMP annihilates or decays?

## partModel
this is label for annihilation/decay products model. It is used to access stored files in the particle_physics directory. The following models use PPPCB4DM:

| partModel     | Description |
| ----------- | ----------- |
| 'qq'     | All quarks  |
| 'bb'      | Bottom quarks       |
| 'tt'    | Top quarks   |
| 'ee'     | Electrons  |
| 'mumu'     | Muons  |
| 'tautau'   | Tau leptons        |
| 'gamma'     | Photons  |
| 'hh'     | Higgs bosons  |
| 'ww'     | W bosons  |
| 'zz'     | Z bosons  |


For other models the file name is structured as follows: 'partModel_AtProduction_x.dat', where x can be 'positrons', 'gammas', 'neutrinos_e', 'neutrinos_mu, or 'neutrinos_tau'. For instance, if I have a file called 'dark_custard_AtProduction_positrons.dat' this corresponds to partModel = 'dark_custard' and the file contains the positron yields from annihilation/decay. Note that the code assumes the input files are for annihilation and uses half the WIMP mass to get the yields for decay from the same tables.

## emModel
This signals to the code whether you want annihilation or decay. If unset, the code assumes annihilation. The two possible values are 'annihilation' and 'decay'.

## spectrumDirectory
This can be used to point to a folder other than dark_matters/particle_physics for annihilation/decay yield spectra. If unspecified the default is 'dark_matters/particle_physics' directory.


