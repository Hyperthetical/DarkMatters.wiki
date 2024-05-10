Here we will discuss some parameter choices for optimisation of speed/accuracy in various types of halo

# ADI convergence
If the ADI algorithm does not meet internal convergence standards then a map of the relative change in the solution at the last time-step is produced. You can scan this to see if it is reasonable. Some regions are more relevant than others, non-convergence at the maximum energy is usually negligible (as most WIMP models have 0 electrons produced at this energy). Otherwise you can be happy if the majority of the significant parameter space (small radii and energies above 1 GeV) have a maximum relative change < 1%. 

In further sections we will detail some parameters that help in non-convergence situations.

# Galaxy clusters

Galaxy clusters are dominated by loss processes, thus we can relax some of the ADI parameters and gain speed without losing accuracy. 

## calc_data['adi_max_steps']
This parameter can be greatly reduced from the default value (100). It should still work with 20 in a galaxy cluster. 

## diff_data['loss_only']
This could be set to True to gain a little bit of speed (about a 25% improvement). Note the speed gain here is much lower than in the Green's approach. Importantly, the surface brightness distribution is significantly affected by this flag at small radii. So whether you use it should depend on what you are calculating (my advice would be not to use this for optimisation).

## calc_data['r_sample_num'] and calc_data['e_sample_num']
These can be reduced from the default (80) to 50. This provides around a 14% speed-up.

# Dwarf galaxies

Dwarf environments have diffusion as the dominant process. This means we have to lose some speed to keep our diffusion accuracy high. 

## calc_data['adi_max_steps']
This should be at least 100 (the run time depends linearly on this parameter).

## calc_data['adi_delta_t_min']
This may need to be lower than the default (10 yr), 0.1 yr should be sufficient. An order of magnitude change here is roughly a 5% difference is speed. See calc_data['log10_r_sample_min_factor'] for more detail (as these two have correlated effects on convergence).

## calc_data['adi_delta_ti]
This maybe need to be larger than the default (2e9 yr). If ADI convergence is an issue you can increase this by several orders of magnitude. This mostly concerns the diffusion of lower-energy electrons, so only adjust this parameter if there are significant issues in low-energy electron convergence. Consult the non-convergence plot to check what is happening in this regard.

## calc_data['log10_r_sample_min_factor']
For a dwarf galaxy -3 or less tends to be too small. You only need something that is a bit smaller than the scale radius usually, -2 or -1 should work well in principle. The smaller this value is, the smaller calc_data['adi_delta_t_min'] needs to be to achieve convergence. Rough heuristic is: -1 corresponds to calc_data['adi_delta_t_min'] = 10 yr, -2 to 0.1 yr, and -3 to 0.01 yr.

# Steep magnetic field profiles 
**This is most likely your issue if you are using an exponential field profile.** 
If your magnetic field falls off very quickly, compared to the DM density, then a rather interesting issue occurs. Non-convergence warnings will indicate that after some radius our solution is total garbage (varying wildly between iterations regardless of how we choose ADI parameters). This occurs because the diffusion function D(E,r) scales inversely with magnetic field strength. So if B(r) falls off much faster than the DM density, there are regions in the halo where D(E,r) becomes effectively infinite. In such a case the solution cannot converge. To fix this, simply adjust the parameter below.

## diff_data['diff_rmax']
This parameter is the boundary condition for your diffusion solution. The default is twice the virial radius. So if you have a very rapidly decaying magnetic field you can easily encounter regions with infinite D(E,r) within default scale. In dwarf galaxies you can use the tidal radius or 5*halo_data['rs'] instead. In larger structures, you should probably choose this cut-off by eye from the convergence diagnostic. Note that this is still physically consistent, as electrons produced in the regions with divergent D(E,r) cannot be confined inside the halo anyway. 