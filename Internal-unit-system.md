All unitful quantities are converted into an internal unit system. This is specified as follows inside the file `dark_matters\config\unit_system.yaml`

    angle: arcmin
    cross_section: cm^3/s
    d_factor: GeV/cm^2
    decay_rate: 1/s
    density: Msun/Mpc^3
    diff_constant: cm^2/s
    distance: Mpc
    energy: GeV
    energy_density: eV/cm^3
    frequency: MHz
    j_factor: GeV^2/cm^5
    magnetic: microGauss
    mass: solMass
    num_density: 1/cm^3
    temperature: K
    time: yr

You can also add new physical quantities to this list with an appropriate astropy unit.
