
# halo_data
This dictionary stores information on the dark matter density profile. Note that virial properties use the full definition of the contrast parameter.

## halo_name
The label that will be applied to output files


## halo_profile

| halo_profile     | Description | Special properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'nfw' | Navarro-Frenk-White | | &rho;(r) = &rho;<sub>s</sub>(r/r<sub>s</sub>)<sup>-1</sup>(1+r/r<sub>s</sub>)<sup>-2</sup> |
| 'burkert' | Burkert's profile | | &rho;(r) = &rho;<sub>s</sub>(1+r/r<sub>s</sub>)<sup>-1</sup>(1+(r/r<sub>s</sub>)<sup>2</sup>)<sup>-1</sup> |
| 'isothermal' | Pseudo-isothermal sphere | | &rho;(r) = &rho;<sub>s</sub>(1+(r/r<sub>s</sub>)<sup>2</sup>)<sup>-1</sup> |
| 'gnfw' | Generalised NFW | halo_index | &rho;(r) = &rho;<sub>s</sub>(r/r<sub>s</sub>)<sup>-&gamma;</sup>(1+r/r<sub>s</sub>)<sup>&gamma;-3</sup> |
| 'einasto' | Einasto's profile | halo_index | &rho;(r) = &rho;<sub>s</sub> e<sup>(-2/&alpha;((r/r<sub>s</sub>)<sup>&alpha;</sup>-1)) |
| 'cgnfw' | A cored gNFW profile | halo_index, halo_core_scale | &rho;(r) = &rho;<sub>s</sub>((r+r<sub>c</sub>)/r<sub>s</sub>)<sup>-&gamma;</sup>(1+r/r<sub>s</sub>)<sup>&gamma;-3</sup> |



### Required parameters
All halo profiles require some information. halo_norm/halo_norm_relative and halo_scale are sufficient to define the whole profile. Otherwise you can supply only halo_mvir or halo_rvir, and halo_scale. 

| Property | Symbol|
| ----------- | ----------- |
| halo_norm | &rho;<sub>s</sub> |
| halo_scale | r<sub>s</sub> |
| halo_index | &alpha; (Einasto) |
| halo_index | &gamma; (gNFW) |
| halo_core_scale | r<sub>c</sub> |

## halo_norm and halo_norm_relative
Density profile normalisation. halo_norm has units of mass distance<sup>-3</sup>, whereas halo_norm_relative is just halo_norm divided by the critical density. 

## halo_scale
The characteristic length scale for the profile. This has units of distance.

## halo_index
This parameter acts like gnfw index or the Einasto alpha parameter (depends on halo_profile choice).

## halo_core_scale
This is currently only used to specify the size of the core in the cgnfw profile. This has units of distance.

## halo_rvir
This is the virial radius of the halo, it has units of distance.

## green_averaging_scale
This is the scale on which magnetic field strength and gas density are averaged when using Green's function calculations. Units of distance. Defaults to halo_scale.

## halo_mvir
The virial mass of the halo, units of mass.

## halo_cvir
Virial concentration. This is defined 
c<sub>vir</sub> = r<sub>vir</sub>/r<sub>-2</sub>
where r<sub>-2</sub> is where the logarithmic slope of the density profile is equal to -2. For Burkert halos r<sub>-2</sub> = 1.52 r<sub>s</sub> and for generalised NFW cases r<sub>-2</sub> = (2-&gamma;) r<sub>s</sub>. Note that these relationships are assumed in the code, so be careful if you source data from a paper that defines 
c<sub>vir</sub> = r<sub>vir</sub>/r<sub>s</sub> and the profile doesn't have r<sub>s</sub> = r<sub>-2</sub>.

Note that this does not apply to the pseudo-isothermal profile. Here r<sub>s</sub> is the core radius and not r<sub>-2</sub>, this is similar to the cored NFW case. 

## halo_weights
This decides how average magnetic field and gas density are determined. It can take options 'flat' or 'rho'. 'flat' means averages are unweighted. 'rho', on the other hand, uses the halo density profile to weight the average. 

## halo_z
The redshift, if unspecified is set to 0

## halo_distance
The luminosity distance to the halo, units of distance. If unspecified will be computed from halo_z. You **must** specify either halo_z or halo_distance.

## halo_j_factor
The so-called 'J-factor', units of energy<sup>2</sup> distance<sup>-5</sup>.

## halo_d_factor
The so-called 'D-factor', units of energy distance<sup>-2</sup>.