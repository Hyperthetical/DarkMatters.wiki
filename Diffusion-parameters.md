# Diffusion function
D(E,r) = D<sub>0</sub> (E/1 GeV)<sup>2-&delta;</sup> (B(r)/B(0))<sup>&delta;-2</sup> 

| Property | Symbol|
| ----------- | ----------- |
| diffConstant | D<sub>0</sub> |
| diffIndex | &delta; |

Note that the magnetic field spatial dependency is neglected when using Green's function methods.

# Loss function
b(E,r) = b<sub>IC</sub> (E/1 GeV)<sup>2</sup> + b<sub>sync</sub> (E/1 GeV)<sup>2</sup> (B(r)/1 &mu;G)<sup>2</sup> + b<sub>Coulomb</sub> (n<sub>e</sub>(r)/1 cm<sup>-3</sup>) (1+ln[(E/1 GeV) (1 cm<sup>-3</sup>/n<sub>e</sub>(r))]/75) + b<sub>brem</sub> n<sub>e</sub>(r) E

| Coefficient | Value (GeV s<sup>-1</sup>)|
| ----------- | ----------- |
| b<sub>IC</sub> | (0.76 (uPh/1 eV cm<sup>-3</sup>) + 0.25 (1+z)<sup>4</sup>) x 10<sup>-16</sup>  |
| b<sub>sync</sub> | 0.0254 x 10<sup>-16</sup> |
| b<sub>Coulomb</sub> | 6.13 x 10<sup>-16</sup> |
| b<sub>brem</sub> | 4.7 x 10<sup>-16</sup> |

| Property | Symbol|
| ----------- | ----------- |
| photonDensity | uPh |

Note that B(r)and n<sub>e</sub>(r) are replaced by their spatial averages when using Green's function methods.

# diffData
This contains the information about the diffusion environment

## diffRmax
The maximum radius sampled during any calculation. This is used as a boundary condition for the electron solvers (electron density set to zero here). The default is twice the virial radius.

## photonDensity
This is the energy density of ambient photon fields for inverse-Compton scattering. Default is 0, this means only the CMB is considered.

## photonTemp
The temperature of ambient photon fields (assumes thermal distribution). The default is 2.7255 K (CMB).

## lossOnly
This boolean flag decides whether you want spatial diffusion enabled or not. The default is True, meaning no diffusion is considered.

## diffIndex
This is the index of the magnetic field power-spectrum. The default value is 5/3. 

## diffConstant
This is the diffusion constant, it has units of distance<sup>2</sup> time<sup>-1</sup>. The default value is 3 x 10<sup>28</sup> cm<sup>2</sup> s<sup>-1</sup>