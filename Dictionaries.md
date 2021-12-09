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

# diffData
This contains the information about the diffusion environment

## ISRF
This flag decides whether the CMB or an inter-stellar radiation field (from M31) is used as seed photons for inverse-Compton scattering calculations. This is boolean and defaults to False.

## lossOnly
This boolean flag decides whether you want spatial diffusion enabled or not. The default is True, meaning no diffusion is considered.

## coherenceScale
This is a unitful quantity (units of distance), that specifies the minimum coherence length of the magnetic field. There is no default value. If lossOnly = False, this property must be specified.

## diffIndex
This is the index of the magnetic field power-spectrum. The default value is 5/3. 

## diffConstant
This is the diffusion constant, it has units of distance<sup>2</sup> time<sup>-1</sup>. The default value is 3e28 cm<sup>2</sup> s<sup>-1</sup>

# gasData
This dictionary stores the ambient gas density properties for your target halo. 

## gasProfile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| gasProfile     | Description | Required properties |
| ----------- | ----------- |
| 'flat' | Flat profile | gasNorm |
| 'powerlaw' | Power-law profile | gasNorm, gasIndex, gasScale |
| 'beta' | A beta profile | gasNorm, gasIndex, gasScale |
| 'doublebeta' | A double-beta profile | gasNorm, gasIndex, gasScale, gasNorm2, gasIndex2, gasScale2 |
| 'exp' | Exponential profile | gasNorm, gasScale |


## gasNorm and gasNorm2
These are the normalisation constants for your gas density profile. They have units of distance<sup>-3</sup>. gasNorm2 is only used for the 'doublebeta' profile.

## gasScale and gasScale2
These are characteristic scales for the gas density profile. They have units of distance. gasScale2 is only used for the 'doublebeta' profile.

## gasIndex and gasIndex2
These are the exponents on the gas density profile. gasIndex2 is only used for the 'doublebeta' profile.



