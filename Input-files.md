Here we will discuss how to build your input files. We will use yaml for our examples here. 

# Specifying our dictionaries

An input file can contain as many or as few of the dictionaries as you want. If we want to build a halo we can write the following into `example.yaml` do the following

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

Note that the unit must be in an astropy format. 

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
      calcRmax:
        value: 10.0
        unit: "kpc"

This file could now be fed into the dark_matters.input.readInputFile method, which will output all the needed dictionaries.

# Another example

Let's get more complicated. How about a radio calculation? To do this we must expand our input file to include magnetic fields, gas densities, and diffusion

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

    magData:
      magProfile: "exp"
      magNorm: 
        value: 1.e-6
        unit: "gauss"
      magScale: 
        value: 35.0
        unit: "pc"

    gasData:
      gasProfile: "exp"
      gasNorm: 
        value: 1.e-4
        unit: "1/cm^3"
      gasScale: 
        value: 35.0
        unit: "pc" 

    diffData:
      lossOnly: True

We will keep using our WIMP decaying into tau-leptons model  

    partData:
      partModel: "tautau"
      emModel: "decay"

Finally, we need calculation parameters. Say I want an integrated flux within 10 kpc at radio frequencies using WIMP masses 10, 100 , and 1000 GeV. I will use 40 frequency samples, log-spaced between 50 MHz and 20 GHz. I will use the python calculation mode (it's okay if diffData['lossOnly'] = True) The simplest form we can specify looks like this
 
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
      calcRmax:
        value: 10.0
        unit: "kpc"
      electronMode: "python"