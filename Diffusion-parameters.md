# Diffusion function
D(E,r) = D<sub>0</sub> (E/1 GeV)<sup>2-&delta;</sup> (B(r)/1 &mu;G)<sup>&delta;-2</sup> (l<sub>c</sub>/1 kpc)<sup>&delta; -1</sup>

| Property | Symbol|
| ----------- | ----------- |
| diffConstant | D<sub>0</sub> |
| diffIndex | &delta; |
| coherenceScale | l<sub>c</sub> |

# Loss function
b(E,r) = b<sub>IC</sub> (E/1 GeV)<sup>2</sup> + b<sub>sync</sub> (E/1 GeV)<sup>2</sup> (B(r)/1 &mu;G)<sup>2</sup> + b<sub>Coulomb</sub> (n<sub>e</sub>(r)/1 cm<sup>-3</sup>) (1+ln[(E/1 GeV) (1 cm<sup>-3</sup>/n<sub>e</sub>(r))]/75) + b<sub>brem</sub> n<sub>e</sub>(r) E

| Coefficient | Value (GeV s<sup>-1</sup>)|
| ----------- | ----------- |
| b<sub>IC</sub> (ISRF = False) | 0.25 x 10<sup>-16</sup> (1+z)<sup>4</sup> |
| b<sub>IC</sub> (ISRF = True) | (6.08 + 0.25 (1+z)<sup>4</sup>) x 10<sup>-16</sup>  |
| b<sub>sync</sub> | 0.0254 x 10<sup>-16</sup> |
| b<sub>Coulomb</sub> | 6.13 x 10<sup>-16</sup> |
| b<sub>brem</sub> | 4.7 x 10<sup>-16</sup> |

# diffData
This contains the information about the diffusion environment

## diffRmax
The maximum radius sampled during any calculation. This is used as a boundary condition for the electron solvers (electron density set to zero here). The default is twice the virial radius.

## ISRF
This flag decides whether the CMB or an inter-stellar radiation field (from M31) is used as seed photons for inverse-Compton scattering calculations. This is boolean and defaults to False (which means CMB only).

## lossOnly
This boolean flag decides whether you want spatial diffusion enabled or not. The default is True, meaning no diffusion is considered.

## coherenceScale
This is a unitful quantity (units of distance), that specifies the minimum coherence length of the magnetic field. There is no default value. If lossOnly = False, this property must be specified.

## diffIndex
This is the index of the magnetic field power-spectrum. The default value is 5/3. 

## diffConstant
This is the diffusion constant, it has units of distance<sup>2</sup> time<sup>-1</sup>. The default value is 3 x 10<sup>28</sup> cm<sup>2</sup> s<sup>-1</sup>