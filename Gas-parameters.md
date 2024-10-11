# gas_data
This dictionary stores the ambient gas density properties for your target halo. 

## profile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| profile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ------- |
| 'flat' | Flat profile | gas_norm | n<sub>e</sub>(r) = n<sub>0</sub> |
| 'powerlaw' | Power-law profile | gas_norm, index, scale | n<sub>e</sub>(r) = n<sub>0</sub> (r/r<sub>e</sub>)<sup>&beta;<sub>e</sub></sup> |
| 'beta' | A beta profile | gas_norm, index, scale | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub>/2</sup> |
| 'doublebeta' | A double-beta profile | gas_norm, index, scale, gas_norm2, index2, scale2 | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub>/2</sup> + n<sub>0,2</sub> (1+ (r/r<sub>e,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>e,2</sub>/2</sup> |
| 'exp' | Exponential profile | gas_norm, scale | n<sub>e</sub>(r) = n<sub>0</sub> e<sup>-r/r<sub>e</sub></sup> | 

| Property | Symbol|
| ----------- | ----------- |
| gas_norm | n<sub>0</sub> |
| gas_norm2 | n<sub>0,2</sub> (double-beta)|
| scale | r<sub>e</sub> |
| scale2 | r<sub>e,2</sub> (double-beta) |
| index | &beta;<sub>e</sub> (beta) |
| index2 | &beta;<sub>e,2</sub> (double-beta) |

For information on using your own custom profiles see [Custom spatial profiles](https://github.com/Hyperthetical/DarkMatters/wiki/Custom-spatial-profiles).

## gas_norm and gas_norm2
These are the normalisation constants for your gas density profile. They have units of distance<sup>-3</sup>. gas_norm2 is only used for the 'doublebeta' profile.

## scale and scale2
These are characteristic scales for the gas density profile. They have units of distance. gas_scale2 is only used for the 'doublebeta' profile.

## index and index2
These are the exponents on the gas density profile, index2 is only used for the 'doublebeta' profile.

## gas_average_density
This allows you to manually set the average gas density (used only for Green's function calculations).