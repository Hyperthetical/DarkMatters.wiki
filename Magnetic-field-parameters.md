
# mag_data
This dictionary stores the magnetic field information for your target halo.

## profile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| profile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'flat' | Flat profile | mag_norm | B(r) = B<sub>0</sub> |
| 'powerlaw' | Power-law profile | mag_norm, index, scale | B<sub>e</sub>(r) = B<sub>0</sub> (r/r<sub>b</sub>)<sup>&beta;<sub>b</sub></sup> |
| 'beta' | A beta profile | mag_norm, index, scale |  B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub>/2</sup> |
| 'doublebeta' | A double-beta profile | mag_norm, index, scale, mag_norm2, index2, scale2 | B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub>/2</sup> + B<sub>0,2</sub> (1+ (r/r<sub>b,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>b,2</sub>/2</sup> |
| 'exp' | Exponential profile | mag_norm, scale | B(r) = B<sub>0</sub> e<sup>-r/r<sub>b</sub></sup> | 
| 'm31' | Similar to M31's field | mag_norm, scale | B(r) = (B<sub>0</sub>/(1 &mu;G) * r<sub>b</sub> + 63 kpc)/(r<sub>s</sub> + r) &mu;G | 

| Property | Symbol|
| ----------- | ----------- |
| mag_norm | B<sub>0</sub> |
| mag_norm2 | B<sub>0,2</sub> (double-beta)|
| scale | r<sub>b</sub> |
| scale2 | r<sub>b,2</sub> (double-beta) |
| index | &beta;<sub>b</sub> (beta) |
| index2 | &beta;<sub>b,2</sub> (double-beta) |

For information on using your own custom profiles see [Custom spatial profiles](https://github.com/Hyperthetical/DarkMatters/wiki/Custom-spatial-profiles).

## mag_norm and mag_norm2
These are the normalisation constants for your magnetic field profile. They have units of gauss or tesla. mag_norm2 is only used for the 'doublebeta' profile.

## scale and scale2
These are characteristic scales for the magnetic field profile. They have units of distance. scale2 is only used for the 'doublebeta' profile.

## index and index2
These are the exponents on the magnetic field profile, index2 is only used for the 'doublebeta' profile.

## mag_field_average
This allows you to manually set the magnetic field average strength (used only for Green's function calculations).
