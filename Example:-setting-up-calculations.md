Here we will discuss how to build your input files. We will use yaml for our examples here. Note that there is an example include in the repo, `example_coma_cluster.ipynb` which uses the input file `coma.yaml`.

# Minimal requirements
Here we will explore the minimum requirements for input dictionaries

## halo_data

### Flux or surface brightness
For these cases you need to specify enough information to characterise the halo density profile. The minimum is just providing halo_mvir (the virial mass) and everything else will be inferred from numerical fitting functions. Otherwise you can specify two pieces of information, one from each of the categories below
| Category 1 | Category 2|
| ----------- | ----------- | 
| scale | mvir, rvir, rho_norm, rho_norm_relative, cvir |

Additionally, you must specify a luminosity distance (distance) and/or a redshift (z) for the halo.

### Flux from Jfactor/Dfactor
The only information you need to specify is j_factor or d_factor as appropriate. You can also provide the usual halo data and have the J/D-factor calculated for you.

## gas_data and mag_data
These specify our gas and magnetic environments. They need to be specified when we use 'radio', 'sgamma', 'gamma', or 'all' calc_mode options. You can follow these links to see more about them: [gas_data](https://github.com/Hyperthetical/DarkMatters/wiki/Gas-parameters) and [mag_data](https://github.com/Hyperthetical/DarkMatters/wiki/Magnetic-field-parameters).

## diff_data
This dictionary is needed if you want to have diffusive processes considered. We will use the default values here, more in [diff_data](https://github.com/Hyperthetical/DarkMatters/wiki/Diffusion-parameters).

## calc_data
This dictionary tells DarkMatters what you want it to compute using the other dictionaries. A minimal specification is to provide 'calc_mode' (what we calculating), 'freq_mode' (what frequency band), 'm_wimp' (a set of WIMP masses to use), and information about what frequencies (in MHz) you want the calculations done at. This last can be done in two ways: the first is manually specify via a list called 'f_sample_values', otherwise provide 'f_sample_limits', 'f_sample_num', and 'f_sample_spacing'. 

Finally, if 'calc_mode' is set to 'flux', you must provide either 'calc_rmax_integrate' or 'calc_angmax_integrate' to specify the radius you want to integrate the flux out to.

More info can be found here: [calc_data](https://github.com/Hyperthetical/DarkMatters/wiki/Calculation-data).

## part_data
The particle physics information. This requires only two pieces of information: 'part_model' and 'em_model'. See [part_data](https://github.com/Hyperthetical/DarkMatters/wiki/Particle-physics).


# Specifying our dictionaries

An input file can contain as many or as few of the dictionaries as you want. If we want to build a halo we can write the following into `example.yaml` 

    halo_data:
      name: "example"
      rho_norm: 5.e+7
      scale: 0.001
      distance: 5.0  

An issue has arisen, what are the units of the specified quantities? Well we can use the following format to specify these

    halo_data:
      name: "example"
      rho_norm: 
        value: 5.e+7
        unit: "Msun/kpc^3"
      scale: 
        value: 0.001
        unit: "Mpc"
      distance: 
        value: 5.0
        unit: "kpc" 

Note that the unit string must be in an astropy format. 

# Calculations

The simplest calculation we can do with this is primary gamma-rays. We need particle physics first and foremost, here we will use a WIMP decaying into tau-leptons   

    part_data:
      part_model: "tautau"
      em_model: "decay"

Now, let's say we want to determine the integrated gamma-ray flux within 10 kpc of the halo centre for a 100 GeV WIMP. I will specify a log-spaced frequency range that should encapsulate all the emissions. 
 
    calc_data:
      calc_mode: "flux"
      freq_mode: "pgamma"
      m_wimp:
        value:
          - 100
        unit: "GeV"
      f_sample_limits:
        value:
          - 1.e-5
          - 1.e+2
        unit: "GeV"
      f_sample_num: 70
      f_sample_spacing: "log"
      rmax_integrate:
        value: 10.0
        unit: "kpc"

This file could now be fed into the dark_matters.input.read_input_file method, which will output all the needed dictionaries. Note that I can specify my frequencies in energy units and have them converted internally.

# Another example

Let's get more complicated. How about a radio calculation? This time we can use a real target: the Segue I dwarf galaxy. We will source our halo and magnetic field values from [1507.03589](https://arxiv.org/abs/1507.03589) (also summarised in Table 2 of [1705.09384](https://arxiv.org/abs/1705.09384)). We will now start to populate an input file `segue_1.yaml`  

    halo_data:
      name: "segue1"
      profile: "einasto"
      index: 0.3333
      rho_norm: 
        value: 1.738e+8
        unit: "Msun/kpc^3"
      scale: 
        value: 0.15
        unit: "kpc"
      distance: 
        value: 23.0
        unit: "kpc" 

    mag_data:
      profile: "flat"
      mag_norm: 
        value: 2.e-6
        unit: "gauss"

    gas_data:
      profile: "exp"
      gas_norm: 
        value: 1.e-4
        unit: "1/cm^3"
      scale: 
        value: 38.0
        unit: "pc" 
     
    diff_data:
      diff_index: 0.7
      diff_rmax:
        value: 1.6
        unit: "kpc"
      diff_constant:
        value: 3.0e+26
        unit: "cm^2/s"

For the gas data we use [1007.4198](https://arxiv.org/abs/1007.4198). We will use a WIMP annihilating into b-quarks model  

    part_data:
      part_model: "bb"
      em_model: "annihilation"

Finally, we need calculation parameters. Say I want an integrated flux within 4 degrees (to match [1507.03589](https://arxiv.org/abs/1507.03589)) at radio frequencies using WIMP masses 10, 100 , and 1000 GeV. I will use 40 frequency samples, log-spaced between 50 MHz and 20 GHz. I will use the python calculation mode. The simplest form we can specify looks like this
 
    calc_data:
      calc_mode: "flux"
      freq_mode: "radio"
      m_wimp:
        value:
          - 10
          - 100
          - 1000
        unit: "GeV"
      f_sample_limits:
        value:
          - 5.e+1
          - 2.e+4
        unit: "MHz"
      f_sample_num: 40
      f_sample_spacing: "log"
      angmax_integrate:
        value: 4
        unit: "degree"
      adi_delta_t_min:
        value: 0.1
        unit: "yr"

Note that for this dwarf-galaxy halo I need to specify `calc_data['adi_delta_t_min'] = 0.1` (unit is years) to avoid convergence issues with default parameters (see [here](https://github.com/Hyperthetical/DarkMatters/wiki/ADI-parameters-and-convergence) for details).

You can use your results to find some constraints on the cross section. To do this note that [1507.03589](https://arxiv.org/abs/1507.03589) find the flux within 4 degrees must be less than 0.57 Jy at 1.4 GHz. To get a very naive 95% upper-limit we can do the following

  upper-limit = 2*0.57/(DM flux at 1.4 GHz)

You would then multiply `upper-limit` by the cross-section value used (10<sup>-26</sup> cm<sup>3</sup> s<sup>-1</sup> by default). The resulting value is the largest cross-section allowed by the data at 95% confidence level.

See the Coma example and the Wiki pages on [running](https://github.com/Hyperthetical/DarkMatters/wiki/Running-DarkMatters) and [using the output](https://github.com/Hyperthetical/DarkMatters/wiki/Using-DarkMatters-output) of DarkMatters for how to get the flux.