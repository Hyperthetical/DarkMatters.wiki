DarkMatters uses a system of dictionaries to keep track of all the various physical properties needed to compute multi-frequency dark matter emissions. Below we will review each dictionary and what properties can be set. Each of the discussed properties is a key of its respective dictionary.

# haloData
This stores information on the dark matter density profile. Note that virial properties use the full definition of the contrast parameter.

## haloName
The label that will be applied to output files


## haloProfile

| haloProfile     | Description | Special properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'nfw' | Navarro-Frenk-White | | &rho;(r) = &rho;<sub>s</sub>(r/r<sub>s</sub>)<sup>-1</sup>(1+r/r<sub>s</sub>)<sup>-2</sup> |
| 'burkert' | Burkert's profile | | &rho;(r) = &rho;<sub>s</sub>(1+r/r<sub>s</sub>)<sup>-1</sup>(1+(r/r<sub>s</sub>)<sup>2</sup>)<sup>-1</sup> |
| 'isothermal' | The isothermal sphere | | &rho;(r) = &rho;<sub>s</sub>(1+(r/r<sub>s</sub>)<sup>2</sup>)<sup>-1</sup> |
| 'gnfw' | Generalised NFW | haloIndex | &rho;(r) = &rho;<sub>s</sub>(r/r<sub>s</sub>)<sup>-&gamma;</sup>(1+r/r<sub>s</sub>)<sup>&gamma;-3</sup> |
| 'einasto' | Einasto's profile | haloIndex | &rho;(r) = &rho;<sub>s</sub> e<sup>(-2/&alpha;((r/r<sub>s</sub>)<sup>&alpha;</sup>-1)) |
| 'cgnfw' | A cored gNFW profile | haloIndex, haloCoreScale | &rho;(r) = &rho;<sub>s</sub>((r+r<sub>c</sub>)/r<sub>s</sub>)<sup>-&gamma;</sup>(1+r/r<sub>s</sub>)<sup>&gamma;-3</sup> |



### Required parameters
All halo profiles require some information. haloNorm/haloNormRelative and haloScale are sufficient to define the whole profile. Otherwise you can supply only haloMvir or haloRvir, and haloScale. 

| Property | Symbol|
| ----------- | ----------- |
| haloNorm | &rho;<sub>s</sub> |
| haloScale | r<sub>s</sub> |
| haloIndex | &alpha; (Einasto) |
| haloIndex | &gamma; (gNFW) |
| haloCoreScale | r<sub>c</sub> |

## haloNorm and haloNormRelative
Density profile normalisation. haloNorm has units of mass distance<sup>-3</sup>, whereas haloNormRelative is just haloNorm divided by the critical density. 

## haloScale
The characteristic length scale for the profile. This has units of distance.

## haloIndex
This parameter acts like gnfw index or the Einasto alpha parameter (depends on haloProfile choice).

## haloCoreScale
This is currently only used to specify the size of the core in the cgnfw profile. This has units of distance.

## haloRvir
This is the virial radius of the halo, it has units of distance.

## haloMvir
The virial mass of the halo, units of mass.

## haloCvir
Virial concentration. This is defined 
c<sub>vir</sub> = r<sub>vir</sub>/r<sub>-2</sub>
where r<sub>-2</sub> is where the logarithmic slope of the density profile is equal to -2. For Burkert halos r<sub>-2</sub> = 1.52 r<sub>s</sub> and for generalised NFW cases r<sub>-2</sub> = (2-&gamma;) r<sub>s</sub>. Note that these relationships are assumed in the code, so be careful if you source data from a paper that defines 
c<sub>vir</sub> = r<sub>vir</sub>/r<sub>s</sub>

## haloWeights
This decides how average magnetic field and gas density are determined. It can take options 'flat' or 'rho'. 'flat' means averages are unweighted. 'rho', on the other hand, uses the halo density profile to weight the average. 

## haloZ
The redshift, if unspecified is set to 0

## haloDistance
The luminosity distance to the halo, units of distance. If unspecified will be computed from haloZ. You **must** specify either haloZ or haloDistance.

## haloJFactor
The so-called 'J-factor', units of energy<sup>2</sup> distance<sup>-5</sup>.

## haloDFactor
The so-called 'D-factor', units of energy distance<sup>-2</sup>.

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

# calcData
The data that specifies how you want your calculations done

## calcMode
This specifies your final output calculated quantity, options are

| calcMode     | Description | Needed values |
| ----------- | ----------- | ----------- | 
| flux | Integrated flux | calcRmax |
| sb | Surface brightness | |
| jflux | Flux from a J/D-factor | haloJFactor or haloDFactor |

## freqMode
The kind of output you want in terms of spectral bands

| freqMode     | Description |
| ----------- | ----------- |  
| radio | Synchrotron only | 
| sgamma | Secondary gamma-ray emission (from electrons) | 
| pgamma | Primary gamma-rays only | 
| gamma | Both sgamma and pgamma |
| all | Uses radio, sgamma, and pgamma |
| neutrinos_x | Neutrinos, x can be 'mu', 'e', or 'tau' |

## mWIMP
This is the set of masses you want your calculations done for. This can be specified as an array/list. The units are energy.

## electronMode
How electron equilibrium distributions are found. The default is 'crank-python' which uses a Crank-Nicolsen solver. Either 'green-c' or 'green-python' can be used for a Green's function approach. Note that, for Green's functions methods, the python mode is very slow currently, use c. 

## electronExecFile
The path to the c executable when using electronMode = 'green-c'. 

## numThreads
Integer number of threads used for parallel computing used when electronMode = 'green-c'. Default is 4.

## fSampleNum
The number of frequencies you want your results calculated at

## fSampleLimits
The maximum and minimum frequencies for your calculation. Specified as a two-element list/array.

## fSampleSpacing
Whether frequencies are chosen with logarithmic or linear sampling. Options are 'lin' and 'log'. The default is 'log'.

## fSampleValues
Manually specify the frequencies to be used for the calculations in the form of an array/list. 

## eSampleNum
The number of energies you want for the yield spectra from WIMP annihilation/decay. The default is 71.

## log10ESampleMinFactor
This sets the minimum sampled energy for the yield spectra from WIMP annihilation/decay. The value is WIMP mass multiplied by 10<sup>log10ESampleMinFactor</sup>. The default is -9.

## eSampleMin
The minimum sampled energy. For Crank-Nicolson solvers I recommend 10<sup>-3</sup> GeV. If set, this takes precedence over log10ESampleMinFactor.

## calcRmax
The maximum radius for flux integration when using calcMode = 'flux'. Units of distance. To use the virial radius simply enter either -1 or "Rvir" as the value of this property.

## calcAngMax
The maximum radius for flux integration (in the form of an angular radius) when using calcMode = 'flux'. Units of angle (default unit is arcminutes). You can only specify **either** calcAngMax **or** calcRmax.

## rSampleNum
The number of radial samples used in the calculations. The default is 61. Be careful about reducing this.

## rGreenSampleNum
The number of radial samples used in the Green's function calculations. The default is 121. Be careful about reducing this.

## log10RSampleMinFactor
This sets the minimum sampled radius for all calculations. The value is haloScale multiplied by 10<sup>log10RSampleMinFactor</sup>. The default is -5.

