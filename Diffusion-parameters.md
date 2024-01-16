# Diffusion function
D(E,r) = D<sub>0</sub> (E/1 GeV)<sup>&delta;</sup> (B(r)/B(0))<sup>-&delta;</sup> 

| Property | Symbol|
| ----------- | ----------- |
| diff_constant | D<sub>0</sub> |
| diff_index | &delta; |

Note that the magnetic field spatial dependency is neglected when using Green's function methods.

# Loss function
b(E,r) = b<sub>IC</sub> (E/1 GeV)<sup>2</sup> + b<sub>sync</sub> (E/1 GeV)<sup>2</sup> (B(r)/1 &mu;G)<sup>2</sup> + b<sub>Coulomb</sub> (n<sub>e</sub>(r)/1 cm<sup>-3</sup>) (1+ln[(E/1 GeV) (1 cm<sup>-3</sup>/n<sub>e</sub>(r))]/75) + b<sub>brem</sub> n<sub>e</sub>(r) E

| Coefficient | Value (GeV s<sup>-1</sup>)|
| ----------- | ----------- |
| b<sub>IC</sub> | (0.76 (u<sub>Ph</sub>/1 eV cm<sup>-3</sup>) + 0.25 (1+z)<sup>4</sup>) x 10<sup>-16</sup>  |
| b<sub>sync</sub> | 0.0254 x 10<sup>-16</sup> |
| b<sub>Coulomb</sub> | 6.13 x 10<sup>-16</sup> |
| b<sub>brem</sub> | 4.7 x 10<sup>-16</sup> |

| Property | Symbol|
| ----------- | ----------- |
| photon_density | u<sub>Ph</sub> |

Note that B(r)and n<sub>e</sub>(r) are replaced by their spatial averages when using Green's function methods.

# diff_data
This contains the information about the diffusion environment

## diff_rmax
The maximum radius sampled during any calculation. This is used as a boundary condition for the electron solvers (electron density set to zero here). The default is twice the virial radius.

## photon_density
This is the energy density of ambient photon fields for inverse-Compton scattering. Default is 0, this means only the CMB is considered. This parameter only affects the loss function.

## photon_temp
The temperature of ambient photon fields (assumes thermal distribution). The default is 2.7255 K (CMB). This parameter only affects inverse-Compton scattering calculations.

## loss_only
This boolean flag decides whether you want spatial diffusion enabled or not. The default is False, meaning diffusion is considered.

## diff_index
This is the index of the magnetic field power-spectrum. The default value is 1/3 (Kolmogorov turbulence). Other common values include 1 (Bohm diffusion).

## diff_constant
This is the diffusion constant, it has units of distance<sup>2</sup> time<sup>-1</sup>. The default value is 3 x 10<sup>28</sup> cm<sup>2</sup> s<sup>-1</sup>