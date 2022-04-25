
# diffData
This contains the information about the diffusion environment

## ISRF
This flag decides whether the CMB or an inter-stellar radiation field (from M31) is used as seed photons for inverse-Compton scattering calculations. This is boolean and defaults to False (which means CMB only).

## lossOnly
This boolean flag decides whether you want spatial diffusion enabled or not. The default is True, meaning no diffusion is considered.

## coherenceScale
This is a unitful quantity (units of distance), that specifies the minimum coherence length of the magnetic field. There is no default value. If lossOnly = False, this property must be specified.

## diffIndex
This is the index of the magnetic field power-spectrum. The default value is 5/3. 

## diffConstant
This is the diffusion constant, it has units of distance<sup>2</sup> time<sup>-1</sup>. The default value is 3e28 cm<sup>2</sup> s<sup>-1</sup>