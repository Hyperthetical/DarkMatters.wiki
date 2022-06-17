
# magData
This dictionary stores the magnetic field information for your target halo.

## magProfile
This is a label specifying the density profile model for the gas. If unspecified this will default to 'flat'. 

| magProfile     | Description | Required properties | Formula |
| ----------- | ----------- | ----------- | ----------- |
| 'flat' | Flat profile | magNorm | B(r) = B<sub>0</sub> |
| 'powerlaw' | Power-law profile | magNorm, magIndex, magScale | B<sub>e</sub>(r) = B<sub>0</sub> (r/r<sub>b</sub>)<sup>q<sub>b</sub></sup> |
| 'beta' | A beta profile | magNorm, magIndex, magScale |  B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub>/2</sup> |
| 'doublebeta' | A double-beta profile | magNorm, magIndex, magScale, magNorm2, magIndex2, magScale2 | B(r) = B<sub>0</sub> (1+ (r/r<sub>b</sub>)<sup>2</sup>)<sup>3&beta;<sub>b</sub>/2</sup> + B<sub>0,2</sub> (1+ (r/r<sub>b,2</sub>)<sup>2</sup>)<sup>3&beta;<sub>b,2</sub>/2</sup> |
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

## magFieldAverage
This allows you to manually set the magnetic field average strength (used only for Green's function calculations).
