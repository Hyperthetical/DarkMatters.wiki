
# haloData
This dictionary stores information on the dark matter density profile. Note that virial properties use the full definition of the contrast parameter.

## haloName
The label that will be applied to output files


## haloProfile

| haloProfile     | Description | Special properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'nfw' | Navarro-Frenk-White | | &rho;(r) = &rho;<sub>s</sub>(r/r<sub>s</sub>)<sup>-1</sup>(1+r/r<sub>s</sub>)<sup>-2</sup> |
| 'burkert' | Burkert's profile | | &rho;(r) = &rho;<sub>s</sub>(1+r/r<sub>s</sub>)<sup>-1</sup>(1+(r/r<sub>s</sub>)<sup>2</sup>)<sup>-1</sup> |
| 'isothermal' | Pseudo-isothermal sphere | | &rho;(r) = &rho;<sub>s</sub>(1+(r/r<sub>s</sub>)<sup>2</sup>)<sup>-1</sup> |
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

## greenAveragingScale
This is the scale on which magnetic field strength and gas density are averaged when using Green's function calculations. Units of distance. Defaults to haloScale.

## haloMvir
The virial mass of the halo, units of mass.

## haloCvir
Virial concentration. This is defined 
c<sub>vir</sub> = r<sub>vir</sub>/r<sub>-2</sub>
where r<sub>-2</sub> is where the logarithmic slope of the density profile is equal to -2. For Burkert halos r<sub>-2</sub> = 1.52 r<sub>s</sub> and for generalised NFW cases r<sub>-2</sub> = (2-&gamma;) r<sub>s</sub>. Note that these relationships are assumed in the code, so be careful if you source data from a paper that defines 
c<sub>vir</sub> = r<sub>vir</sub>/r<sub>s</sub> and the profile doesn't have r<sub>s</sub> = r<sub>-2</sub>.

Note that this does not apply to the pseudo-isothermal profile. Here r<sub>s</sub> is the core radius and not r<sub>-2</sub>, this is similar to the cored NFW case. 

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