This page will detail how to include your own spatial profiles for gas density, magnetic field, and the halo density. This consists of 3 steps: create the functional form, adding required parameters, and adding parameter units.

# Adding a profile function
In the `dark_matters/astro_cosmo/astrophysics.py` file there are three methods that matter for this purpose: `halo_density_builder` , `magnetic_field_builder`, and `gas_density_builder`. For example, here is the content of `magnetic_field_builder`

    if mag_dict['profile'] in ["pl","powerlaw"]:
        return lambda x: mag_dict['mag_norm']*(x/mag_dict['scale'])**mag_dict['index']
    elif mag_dict['profile'] == "beta":
        return lambda x: mag_dict['mag_norm']*(1 +(x/mag_dict['scale'])**2)**(3*mag_dict['index']/2)
    elif mag_dict['profile'] == "doublebeta":
        return lambda x: mag_dict['mag_norm']*(1 +(x/mag_dict['scale'])**2)**(3*mag_dict['index']/2) + mag_dict['mag_norm2']*(1 +(x/mag_dict['scale2'])**2)**(3*mag_dict['index2']/2)
    elif mag_dict['profile'] == "exp":
        return lambda x: mag_dict['mag_norm']*np.exp(-x/mag_dict['scale'])
    elif mag_dict['profile'] == "m31":
        return lambda x: (mag_dict['mag_norm']*mag_dict['scale'] + 64e-3)/(mag_dict['scale'] + x)
    elif mag_dict['profile'] == "flat":
        return lambda x: mag_dict['mag_norm']*np.ones_like(x)
    else:
        return None

Thus, we need only add a new case if we wish to add a new profile. Reuse the existing parameter names where possible (i.e. they have the same dimensions). For example I can add in 
    
    elif mag_dict['profile'] == "my_profile":
        return lambda x: mag_dict['mag_norm']*x/mag_dict['scale']*mag_dict['new_parameter']**mag_dict['index']

to add a new profile called `my_profile` that has a new parameter creatively called `new_parameter`. Note that the variable `x` is radius in Mpc.

# Adding required parameters
In the file `dark_matters\config\mag_field_profiles.yaml` we see the following:

    beta:
    - mag_norm
    - scale
    - index
    doublebeta:
    - mag_norm
    - scale
    - index
    - mag_norm2
    - scale2
    - index2
    exp:
    - scale
    - mag_norm
    flat:
    - mag_norm
    m31:
    - scale
    - mag_norm
    pl:
    - scale
    - index
    - mag_norm



To this we add our new profile name and list its required parameters, i.e.

    my_profile:
    - scale
    - mag_norm
    - new_parameter
    - index

# Adding parameter units 
**If you didn't add added any new parameters then you don't need to do this step.**
**You can also skip this if you don't want DarkMatters to do any unit conversions for you.**

In the file `dark_matters\config\quantities.yaml` we find all the dimensionful parameters categorised by their unit type. 

    angle:
    - angmax_integrate
    density:
    - rho_norm
    distance:
    - distance
    - scale
    - rvir
    - scale2
    - rmax_integrate
    - diff_rmax
    - coherence_scale
    - core_scale
    - green_averaging_scale
    - truncation_scale
    time:
    - adi_delta_ti
    - adi_delta_t_min
    energy:
    - m_wimp
    - e_sample_min
    frequency:
    - f_sample_limits
    - f_sample_values
    j_factor:
    - j_factor
    d_factor:
    - d_factor
    magnetic:
    - mag_norm
    - mag_norm2
    - mag_field_average
    mass:
    - mvir
    num_density:
    - gas_norm
    - gas_norm2
    - gas_average_density
    energy_density:
    - photon_density
    diff_constant:
    - diff_constant
    cross_section:
    - cross_section
    decay_rate:
    - decay_rate
    temperature:
    - photon_temp

We can thus add any newly introduced parameters under the appropriate category. If `new_parameter` was an energy density we could do this via editing 

    energy_density:
    - photon_density
    - new_parameter

**Be careful: this will result in the input values being converted into DarkMatters own internal units, just skip adding parameters to `quantities.yaml` to avoid any unit conversions** 

If you need to add new quantity types you can make additions to the internal unit system by following the instructions here [Internal unit system](https://github.com/Hyperthetical/DarkMatters/wiki/Internal-unit-system)