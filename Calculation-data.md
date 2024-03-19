Here we will list all the possible parameters of the calc_data dictionary.

# General parameters
First we will specify the general parameters and then use sub-sections for parameters that apply only to certain calculation methods.

## calc_mode
This specifies your final output calculated quantity, options are

| calc_mode     | Description | Needed values |
| ----------- | ----------- | ----------- | 
| flux | Integrated flux | rmax_integrate **or** angmax_integrate |
| sb | Surface brightness | |
| jflux | Flux from a J/D-factor | j_factor/d_factor |

## freq_mode
The kind of output you want in terms of spectral bands

| freqMode     | Description |
| ----------- | ----------- |  
| radio | Synchrotron only | 
| sgamma | Secondary gamma-ray emission (from electrons) | 
| pgamma | Primary gamma-rays only | 
| gamma | Both sgamma and pgamma |
| all | Uses radio, sgamma, and pgamma |
| neutrinos_x | Neutrinos, x can be 'mu', 'e', or 'tau' |

## m_wimp
This is the set of masses you want your calculations done for. This can be specified as an array/list. The units are energy.

## f_sample_num
The number of frequencies you want your results calculated at

## f_sample_limits
The maximum and minimum frequencies for your calculation. Specified as a two-element list/array. These can be specified in frequency or energy units.

## f_sample_spacing
Whether frequencies are chosen with logarithmic or linear sampling. Options are 'lin' and 'log'. The default is 'log'.

## f_sample_values
Manually specify the frequencies to be used for the calculations in the form of an array/list. These can be specified in frequency or energy units.

## e_sample_num
The number of energies you want for the yield spectra from WIMP annihilation/decay. The default is 80 for ADI methods and 50 for Green's.

## log10_r_sample_min_factor
This sets the minimum sampled radius for all calculations. The value is scale (from halo_data) multiplied by 10<sup>log10_r_sample_min_factor</sup>. The default is -2.

## e_sample_min
The minimum sampled energy for WIMP annihilation products. The default is 10<sup>-3</sup> GeV.

## rmax_integrate
The maximum radius for flux integration when using calc_mode = 'flux', or 'jflux if the J/D-factor is unspecified. Units of distance. To use the virial radius simply enter either -1 or "Rvir" as the value of this property.

## angmax_integrate
The maximum radius for flux integration (in the form of an angular radius) when using calc_mode = 'flux', or 'jflux if the J/D-factor is unspecified. Units of angle (default unit is arcminutes). You can only specify **either** angmax_integrate **or** rmax_integrate.

## r_sample_num
The number of radial samples used in the calculations. The default is 50 for Green's functions and 80 for ADI. Be careful about reducing this.

## electron_mode
How electron equilibrium distributions are found. The default is 'adi-python' which uses an accelerated ADI solver. Either 'green-c' or 'green-python' can be used for a Green's function approach. 

## out_cgs
A flag to determine whether the final results use Jy or erg cm<sup>-2</sup> s<sup>-1</sup> instead (if set to True). The default is False.

# ADI parameters
These parameters are used only when electron_mode is 'adi-python'

## adi_max_steps
The maximum number of iterations per time-step for the ADI method. The default is 100.

## adi_delta_t_min
The minimum time-step used in the ADI method. The default is 10 years.

## adi_delta_ti
The initial time-step for the ADI method. The default is 10<sup>9</sup> years.

# Green's function parameters
These parameters are used only when electron_mode is 'green-c' or 'green-python'

## r_green_sample_num
The number of radial samples used in the Green's function calculations. The default is 61. Be careful about reducing this.

## e_green_sample_num
The number of energy samples used in the Green's function calculations. The default is 401. Be careful about reducing this.

## electron_exec_file
The path to the c executable when using electron_mode = 'green-c'. 

## num_threads
Integer number of threads used for parallel computing of Green's function. Default is 4.

## num_images
Integer number of image charges used in Green's functions. Default is 30. 


