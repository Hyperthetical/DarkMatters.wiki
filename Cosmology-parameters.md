# cosmo_data
This dictionary stores the cosmology parameters

## omega_m
The matter fraction of the critical density at z = 0. Defaults to 0.3089

## omega_l
The &Lambda; fraction of the critical density at z = 0. Defaults to 0.6911.

## h
The reduced Hubble constant h = H0/(100 km s^-1 Mpc^-1). Defaults to 0.6774.

## cvir_mode
This string decides how the virial concentration is calculated (if unspecified in input files). Defaults to 'p12'.

| cvir_mode | Description |
| ----------- | ----------- |
| p12 | cvir from 1104.5130 (converted from c200 following 1005.0411) |
| munoz_2011 | cvir from 1007.0438 |
| cpu_2006 | cvir from astro-ph/0507575 |
| bullock_2001 | cvir from astro-ph/9908159 |