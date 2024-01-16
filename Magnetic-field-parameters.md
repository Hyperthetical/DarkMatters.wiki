
# mag_data
This dictionary stores the magnetic field information for your target halo.

## mag_profile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| mag_profile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'flat' | Flat profile | mag_norm | B(r) = B<sub>0</sub> |
| 'powerlaw' | Power-law profile | mag_norm, mag_index, mag_scale | B<sub>e</sub>(r) = B<sub>0</sub> (r/r<sub>b</sub>)<sup>q<sub>b</sub></sup> |
| 'beta' | A beta profile | mag_norm, mag_index, mag_scale |  B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub>/2</sup> |
| 'doublebeta' | A double-beta profile | mag_norm, mag_index, mag_scale, mag_norm2, mag_index2, mag_scale2 | B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub>/2</sup> + B<sub>0,2</sub> (1+ (r/r<sub>b,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>b,2</sub>/2</sup> |
| 'exp' | Exponential profile | mag_norm, mag_scale | B(r) = B<sub>0</sub> e<sup>-r/r<sub>b</sub></sup> | 
| 'm31' | Similar to M31's field | mag_norm, mag_scale | B(r) = (B<sub>0</sub>/(1 &mu;G) * r<sub>b</sub> + 63 kpc)/(r<sub>s</sub> + r) &mu;G | 

| Property | Symbol|
| ----------- | ----------- |
| mag_norm | B<sub>0</sub> |
| mag_norm2 | B<sub>0,2</sub> (double-beta)|
| mag_scale | r<sub>b</sub> |
| mag_scale2 | r<sub>b,2</sub> (double-beta) |
| mag_index | q<sub>b</sub> (power-law) |
| mag_index | &beta;<sub>b</sub> (beta) |
| mag_index2 | &beta;<sub>b,2</sub> (double-beta) |

## mag_norm and mag_norm2
These are the normalisation constants for your magnetic field profile. They have units of gauss or tesla. mag_norm2 is only used for the 'doublebeta' profile.

## mag_scale and mag_scale2
These are characteristic scales for the magnetic field profile. They have units of distance. mag_scale2 is only used for the 'doublebeta' profile.

## mag_index and mag_index2
These are the exponents on the magnetic field profile. mag_index2 is only used for the 'doublebeta' profile.

## mag_field_average
This allows you to manually set the magnetic field average strength (used only for Green's function calculations).
