
# part_data 

This dictionary contains particle physics information, i.e. what happens when your WIMP annihilates or decays?

## part_model
This is a label for the WIMP annihilation/decay products model. It is used to access stored files in the particle_physics directory. The following models use [PPPC4DMID](http://www.marcocirelli.net/PPPC4DMID.html) (please cite if you use these):

| part_model     | Description |
| ----------- | ----------- |
| 'qq'     | All quarks  |
| 'bb'      | Bottom quarks       |
| 'tt'    | Top quarks   |
| 'ee'     | Electrons  |
| 'mumu'     | Muons  |
| 'tautau'   | Tau leptons        |
| 'gamma'     | Photons  |
| 'hh'     | Higgs bosons  |
| 'ww'     | W bosons  |
| 'zz'     | Z bosons  |

More details are discussed in [Particle yield spectra](https://github.com/Hyperthetical/DarkMatters/wiki/Particle-yield-spectra)

## em_model
This signals to the code whether you want annihilation or decay. If unset, the code assumes annihilation. The two possible values are 'annihilation' and 'decay'.

## cross_section
The annihilation cross-section (cm<sup>3</sup> s<sup>-1</sup>). The default assumed value is 10<sup>-26</sup> cm<sup>3</sup> s<sup>-1</sup>.

## decay_rate
The WIMP decay rate (s<sup>-1</sup>). You can currently only have **either** cross_section **or** decay_rate set.

## spectrum_directory
This can be used to point to a folder other than dark_matters/particle_physics for annihilation/decay yield spectra. If unspecified the default is 'dark_matters/particle_physics' directory.

## decay_input
This over-rides the assumption that input spectra are for annihilation (stops the use of mx/2 for decay spectra). The default value is False.