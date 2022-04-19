DarkMatters uses a system of dictionaries to keep track of all the various physical properties needed to compute multi-frequency dark matter emissions. Below we will review each dictionary and what properties can be set. Each of the discussed properties is a key of its respective dictionary.

[calcData](https://github.com/Hyperthetical/DarkMatters/wiki/Calculation-data)



***

# gasData
This dictionary stores the ambient gas density properties for your target halo. 

## gasProfile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| gasProfile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ------- |
| 'flat' | Flat profile | gasNorm | n<sub>e</sub>(r) = n<sub>0</sub> |
| 'powerlaw' | Power-law profile | gasNorm, gasIndex, gasScale | n<sub>e</sub>(r) = n<sub>0</sub> (r/r<sub>e</sub>)<sup>q<sub>e</sub></sup> |
| 'beta' | A beta profile | gasNorm, gasIndex, gasScale | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub></sup> |
| 'doublebeta' | A double-beta profile | gasNorm, gasIndex, gasScale, gasNorm2, gasIndex2, gasScale2 | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub></sup> + n<sub>0,2</sub> (1+ (r/r<sub>e,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>e,2</sub></sup> |
| 'exp' | Exponential profile | gasNorm, gasScale | n<sub>e</sub>(r) = n<sub>0</sub> e<sup>-r/r<sub>e</sub></sup> | 

| Property | Symbol|
| ----------- | ----------- |
| gasNorm | n<sub>0</sub> |
| gasNorm2 | n<sub>0,2</sub> (double-beta)|
| gasScale | r<sub>e</sub> |
| gasScale2 | r<sub>e,2</sub> (double-beta) |
| gasIndex | q<sub>e</sub> (power-law) |
| gasIndex | &beta;<sub>e</sub> (beta) |
| gasIndex2 | &beta;<sub>e,2</sub> (double-beta) |

## gasNorm and gasNorm2
These are the normalisation constants for your gas density profile. They have units of distance<sup>-3</sup>. gasNorm2 is only used for the 'doublebeta' profile.

## gasScale and gasScale2
These are characteristic scales for the gas density profile. They have units of distance. gasScale2 is only used for the 'doublebeta' profile.

## gasIndex and gasIndex2
These are the exponents on the gas density profile. gasIndex2 is only used for the 'doublebeta' profile.

***

# magData
This dictionary stores the magnetic field information for your target halo.

## magProfile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| magProfile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'flat' | Flat profile | magNorm | B(r) = B<sub>0</sub> |
| 'powerlaw' | Power-law profile | magNorm, magIndex, magScale | B<sub>e</sub>(r) = B<sub>0</sub> (r/r<sub>b</sub>)<sup>q<sub>b</sub></sup> |
| 'beta' | A beta profile | magNorm, magIndex, magScale |  B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub></sup> |
| 'doublebeta' | A double-beta profile | magNorm, magIndex, magScale, magNorm2, magIndex2, magScale2 | B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub></sup> + B<sub>0,2</sub> (1+ (r/r<sub>b,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>b,2</sub></sup> |
| 'exp' | Exponential profile | magNorm, magScale | B(r) = B<sub>0</sub> e<sup>-r/r<sub>b</sub></sup> | 
| 'm31' | Similar to M31's field | magNorm, magScale | B(r) = (B<sub>0</sub>/(1 &mu;G) * r<sub>b</sub> + 63 kpc)/(r<sub>s</sub> + r) &mu;G | 

| Property | Symbol|
| ----------- | ----------- |
| magNorm | B<sub>0</sub> |
| magNorm2 | B<sub>0,2</sub> (double-beta)|
| magScale | r<sub>b</sub> |
| magScale2 | r<sub>b,2</sub> (double-beta) |
| magIndex | q<sub>b</sub> (power-law) |
| magIndex | &beta;<sub>b</sub> (beta) |
| magIndex2 | &beta;<sub>b,2</sub> (double-beta) |

## magNorm and magNorm2
These are the normalisation constants for your magnetic field profile. They have units of gauss or tesla. magNorm2 is only used for the 'doublebeta' profile.

## magScale and magScale2
These are characteristic scales for the magnetic field profile. They have units of distance. magScale2 is only used for the 'doublebeta' profile.

## magIndex and magIndex2
These are the exponents on the magnetic field profile. magIndex2 is only used for the 'doublebeta' profile.


***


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

***

# partData 

This dictionary contains particle physics information, i.e. what happens when your WIMP annihilates or decays?

## partModel
This is a label for the WIMP annihilation/decay products model. It is used to access stored files in the particle_physics directory. The following models use [PPPC4DMID](http://www.marcocirelli.net/PPPC4DMID.html):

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

More details are discussed in [Particle yield spectra](https://github.com/Hyperthetical/DarkMatters/wiki/Particle-yield-spectra)

## emModel
This signals to the code whether you want annihilation or decay. If unset, the code assumes annihilation. The two possible values are 'annihilation' and 'decay'.

## spectrumDirectory
This can be used to point to a folder other than dark_matters/particle_physics for annihilation/decay yield spectra. If unspecified the default is 'dark_matters/particle_physics' directory.

***


