# gasData
This dictionary stores the ambient gas density properties for your target halo. 

## gasProfile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| gasProfile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ------- |
| 'flat' | Flat profile | gasNorm | n<sub>e</sub>(r) = n<sub>0</sub> |
| 'powerlaw' | Power-law profile | gasNorm, gasIndex, gasScale | n<sub>e</sub>(r) = n<sub>0</sub> (r/r<sub>e</sub>)<sup>q<sub>e</sub></sup> |
| 'beta' | A beta profile | gasNorm, gasIndex, gasScale | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub>/2</sup> |
| 'doublebeta' | A double-beta profile | gasNorm, gasIndex, gasScale, gasNorm2, gasIndex2, gasScale2 | n<sub>e</sub>(r) = n<sub>0</sub> (1+ (r/r<sub>e</sub>)<sup>2</sup>)<sup>3&beta;<sub>e</sub>/2</sup> + n<sub>0,2</sub> (1+ (r/r<sub>e,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>e,2</sub>/2</sup> |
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

## gasAverageDensity
This allows you to manually set the average gas density (used only for Green's function calculations).