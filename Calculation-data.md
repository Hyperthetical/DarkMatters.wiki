Here we will list all the possible parameters of the calcData dictionary.

# General parameters
First we will specify the general parameters and then use sub-sections for parameters that apply only to certain calculation methods.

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

## log10RSampleMinFactor
This sets the minimum sampled radius for all calculations. The value is haloScale multiplied by 10<sup>log10RSampleMinFactor</sup>. The default is -3.

## eSampleMin
The minimum sampled energy for WIMP annihilation products. The default is 10<sup>-3</sup> GeV.

## calcRmax
The maximum radius sampled during any calculation. This is used as a boundary condition for the Crank-Nicolson solver (electron density set to zero here). For the Green's function approach, this is the maximum radius integrated to when building the Green's functions.

## calcRmaxIntegrate
The maximum radius for flux integration when using calcMode = 'flux'. Units of distance. To use the virial radius simply enter either -1 or "Rvir" as the value of this property.

## calcAngmaxIntegrate
The maximum radius for flux integration (in the form of an angular radius) when using calcMode = 'flux'. Units of angle (default unit is arcminutes). You can only specify **either** calcAngmaxIntegrate **or** calcRmaxIntegrate.

## rSampleNum
The number of radial samples used in the calculations. The default is 61. Be careful about reducing this.

## electronMode
How electron equilibrium distributions are found. The default is 'crank-python' which uses a Crank-Nicolson solver. Either 'green-c' or 'green-python' can be used for a Green's function approach. Note that, for Green's functions methods, the python mode is very slow currently, use c. 

# Crank-Nicolson parameters
These parameters are used only when electronMode is 'crank-python'

## crankMaxSteps
The maximum number of iterations per time-step for the Crank-Nicolson methods. The default is 100.

## crankDeltaTMin
The minimum time-step used in the Crank-Nicolson method. The default is 10 years.

## crankDeltaTi
The initial time-step for the Crank-Nicolson method. The default is 10<sup>9</sup> years.

# Green's function parameters
These parameters are used only when electronMode is 'green-c' or 'green-python'

## rGreenSampleNum
The number of radial samples used in the Green's function calculations. The default is 121. Be careful about reducing this.

## electronExecFile
The path to the c executable when using electronMode = 'green-c'. 

## numThreads
Integer number of threads used for parallel computing used when electronMode = 'green-c'. Default is 4.


