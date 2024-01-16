# gas_data
This dictionary stores the ambient gas density properties for your target halo. 

## gas_profile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| gas_profile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ------- |
| 'flat' | Flat profile | gas_norm | n<sub>e</sub>(r) = n<sub>0</sub> |
| 'powerlaw' | Power-law profile | gas_norm, gas_index, gas_scale | n<sub>e</sub>(r) = n<sub>0</sub> (r/r<sub>e</sub>)<sup>q<sub>e</sub></sup> |
| 'beta' | A beta profile | gas_norm, gas_index, gas_scale | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub>/2</sup> |
| 'doublebeta' | A double-beta profile | gas_norm, gas_index, gas_scale, gas_norm2, gas_index2, gas_scale2 | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub>/2</sup> + n<sub>0,2</sub> (1+ (r/r<sub>e,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>e,2</sub>/2</sup> |
| 'exp' | Exponential profile | gas_norm, gas_scale | n<sub>e</sub>(r) = n<sub>0</sub> e<sup>-r/r<sub>e</sub></sup> | 

| Property | Symbol|
| ----------- | ----------- |
| gas_norm | n<sub>0</sub> |
| gas_norm2 | n<sub>0,2</sub> (double-beta)|
| gas_scale | r<sub>e</sub> |
| gas_scale2 | r<sub>e,2</sub> (double-beta) |
| gas_index | q<sub>e</sub> (power-law) |
| gas_index | &beta;<sub>e</sub> (beta) |
| gas_index2 | &beta;<sub>e,2</sub> (double-beta) |

## gas_norm and gas_norm2
These are the normalisation constants for your gas density profile. They have units of distance<sup>-3</sup>. gas_norm2 is only used for the 'doublebeta' profile.

## gas_scale and gas_scale2
These are characteristic scales for the gas density profile. They have units of distance. gas_scale2 is only used for the 'doublebeta' profile.

## gas_index and gas_index2
These are the exponents on the gas density profile. gas_index2 is only used for the 'doublebeta' profile.

## gas_average_density
This allows you to manually set the average gas density (used only for Green's function calculations).