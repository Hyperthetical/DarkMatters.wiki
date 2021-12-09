DarkMatters uses a system of dictionaries to keep track of all the various physical properties needed to compute multi-frequency dark matter emissions. Below we will review each dictionary and what properties can be set.

# partData 

This dictionary contains particle physics information, i.e. what happens when your WIMP annihilates or decays?

partModel: this is label for annihilation/decay products model. It is used to access stored files in the particle_physics directory. The following models use PPPCB4DM bb,tautau,tt,mumu,ee,hh,zz,ww,qq,gamma. 

| partModel     | Description |
| ----------- | ----------- |
| 'qq'     | All quarks  |
| 'bb'      | Bottom quarks       |
| 'tt'    | Top quarks   |
| 'ee'     | Electrons  |
| 'mumu'     | Muons  |
| 'tautau'   | \\( \tau \\) leptons        |
| 'gamma'     | Photons  |
| 'hh'     | Higgs bosons  |
| 'ww'     | W bosons  |
| 'zz'     | Z bosons  |


For other models the file name is structured as follows: partModel_AtProduction_x.dat, where x can be 'positrons', 'gammas', 'neutrinos_e', 'neutrinos_mu, or 'neutrinos_tau'.
