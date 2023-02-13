Here we will discuss how to build your input files. We will use yaml for our examples here. Note that there is an example include in the repo, `example_coma_cluster.ipynb` which uses the input file `coma.yaml`.

# Minimal requirements
Here we will explore the minimum requirements for input dictionaries

## haloData

### Flux or surface brightness
For these cases you need to specify enough information to characterise the halo density profile. The minimum is just providing haloMvir (the virial mass) and everything else will be inferred from numerical fitting functions. Otherwise you can specify two pieces of information, one from each of the categories below
| Category 1 | Category 2|
| ----------- | ----------- | 
| haloScale, haloCvir | haloMvir, haloRvir, haloNorm, haloNormRelative |

Additionally, you must specify a luminosity distance (haloDistance) and/or a redshift (haloZ) for the halo.

### Flux from Jfactor/Dfactor
The only information you need to specify is haloJFactor or haloDFactor as appropriate

## gasData and magData
These specify our gas and magnetic environments. They need to be specified when we use 'radio', 'sgamma', 'gamma', or 'all' calcMode options. You can follow these links to see more about them: [gasData](https://github.com/Hyperthetical/DarkMatters/wiki/Gas-parameters) and [magData](https://github.com/Hyperthetical/DarkMatters/wiki/Magnetic-field-parameters).

## diffData
This dictionary is needed if you want to have diffusive processes considered. We will use the default values here, more in [diffData](https://github.com/Hyperthetical/DarkMatters/wiki/Diffusion-parameters).

## calcData
This dictionary tells DarkMatters what you want it to compute using the other dictionaries. A minimal specification is to provide 'calcMode' (what we calculating), 'freqMode' (what frequency band), 'mWIMP' (a set of WIMP masses to use), and information about what frequencies (in MHz) you want the calculations done at. This last can be done in two ways: the first is manually specify via a list called 'fSampleValues', otherwise provide 'fSampleLimits', 'fSampleNum', and 'fSampleSpacing'. 

Finally, if 'calcMode' is set to 'flux', you must provide either 'calcRmaxIntegrate' or 'calcAngmaxIntegrate' to specify the radius you want to integrate the flux out to.

More info can be found here: [calcData](https://github.com/Hyperthetical/DarkMatters/wiki/Calculation-data).

## partData
The particle physics information. This requires only two pieces of information: 'partModel' and 'emModel'. See [partData](https://github.com/Hyperthetical/DarkMatters/wiki/Particle-physics).


# Specifying our dictionaries

An input file can contain as many or as few of the dictionaries as you want. If we want to build a halo we can write the following into `example.yaml` 

    haloData:
      haloName: "example"
      haloNorm: 5.e+7
      haloScale: 0.001
      haloDistance: 5.0  

An issue has arisen, what are the units of the specified quantities? Well we can use the following format to specify these

    haloData:
      haloName: "example"
      haloNorm: 
        value: 5.e+7
        unit: "Msun/kpc^3"
      haloScale: 
        value: 0.001
        unit: "Mpc"
      haloDistance: 
        value: 5.0
        unit: "kpc" 

Note that the unit string must be in an astropy format. 

# Calculations

The simplest calculation we can do with this is primary gamma-rays. We need particle physics first and foremost, here we will use a WIMP decaying into tau-leptons   

    partData:
      partModel: "tautau"
      emModel: "decay"

Now, let's say we want to determine the integrated gamma-ray flux within 10 kpc of the halo centre for a 100 GeV WIMP. I will specify a log-spaced frequency range that should encapsulate all the emissions. 
 
    calcData:
      calcMode: "flux"
      freqMode: "pgamma"
      mWIMP:
        value:
          - 100
        unit: "GeV"
      fSampleLimits:
        value:
          - 1.e+14
          - 1.e+21
        unit: "MHz"
      fSampleNum: 70
      fSampleSpacing: "log"
      calcRmaxIntegrate:
        value: 10.0
        unit: "kpc"

This file could now be fed into the dark_matters.input.readInputFile method, which will output all the needed dictionaries.

# Another example

Let's get more complicated. How about a radio calculation? This time we can use a real target: the Segue I dwarf galaxy. We will source our halo and magnetic field values from [1507.03589](https://arxiv.org/abs/1507.03589) (also summarised in Table 2 of [1705.09384](https://arxiv.org/abs/1705.09384)). We will now start to populate an input file `segue_1.yaml`  

    haloData:
      haloName: "segue1"
      haloProfile: "einasto"
      haloIndex: 0.3333
      haloNorm: 
        value: 1.738e+8
        unit: "Msun/kpc^3"
      haloScale: 
        value: 0.15
        unit: "kpc"
      haloDistance: 
        value: 23.0
        unit: "kpc" 

    magData:
      magProfile: "flat"
      magNorm: 
        value: 2.e-6
        unit: "gauss"

    gasData:
      gasProfile: "exp"
      gasNorm: 
        value: 1.e-4
        unit: "1/cm^3"
      gasScale: 
        value: 38.0
        unit: "pc" 
     
    diffData:
      diffIndex: 0.7
      diffRmax:
        value: 1.6
        unit: "kpc"
      diffConstant:
        value: 3.0e+26
        unit: "cm^2/s"

For the gas data we use [1007.4198](https://arxiv.org/abs/1007.4198). We will use a WIMP annihilating into b-quarks model  

    partData:
      partModel: "bb"
      emModel: "annihilation"

Finally, we need calculation parameters. Say I want an integrated flux within 4 degrees (to match [1507.03589](https://arxiv.org/abs/1507.03589)) at radio frequencies using WIMP masses 10, 100 , and 1000 GeV. I will use 40 frequency samples, log-spaced between 50 MHz and 20 GHz. I will use the python calculation mode. The simplest form we can specify looks like this
 
    calcData:
      calcMode: "flux"
      freqMode: "radio"
      mWIMP:
        value:
          - 10
          - 100
          - 1000
        unit: "GeV"
      fSampleLimits:
        value:
          - 5.e+1
          - 2.e+4
        unit: "MHz"
      fSampleNum: 40
      fSampleSpacing: "log"
      calcAngmaxIntegrate:
        value: 4
        unit: "degree"
      adiDeltaTMin:
        value: 0.1
        unit: "yr"

Note that for this dwarf-galaxy halo I need to specify `calcData['adiDeltaTMin'] = 0.1` (unit is years) to avoid convergence issues with default parameters (see [here](https://github.com/Hyperthetical/DarkMatters/wiki/ADI-parameters-and-convergence) for details).

You can use your results to find some constraints on the cross section. To do this note that [1507.03589](https://arxiv.org/abs/1507.03589) find the flux within 4 degrees must be less than 0.57 Jy at 1.4 GHz. To get a simple 95% upper-limit we can do that following

  upper-limit = 2*0.57/(DM flux at 1.4 GHz)

See the Coma example and the Wiki pages on [running](https://github.com/Hyperthetical/DarkMatters/wiki/Running-DarkMatters) and [using the output](https://github.com/Hyperthetical/DarkMatters/wiki/Using-DarkMatters-output) of DarkMatters for how to get the flux.