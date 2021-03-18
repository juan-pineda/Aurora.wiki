
# Aurora

Aurora generates a realistic data cube from a hydrodynamic simulation of galaxies and a set of parameters representative of the instrument to be imitated in the mock observation. The generated datacubes can be analyzed with traditional tools used in real galaxy observations. This code emulates the emission of the gas particles in the simulation and their recording in the integral field spectrographs of large telescopes. Aurora models the emission processes taking into account the physical characteristics of the gas particles in the simulation such as: density, temperature, ionization state, particle velocity, and the characteristics of the observation and the instrument such as: redshift, the orientation of the galaxy in the sky, its distance, and the spatial and spectral resolution of the measuring instrument, etc. 

The operation of Aurora can be divided into four steps: first, the input file is generated with the observation parameters, the instrument representative set, and some computational parameters. In the second step, the code performs the preprocessing of the simulation according to the orientation of the galaxy in the sky. In the third step, Aurora models the emission of the gas particles taking into account the ionization and recombination processes according to the emission line to be emulated. In the fourth step, the code generates the realistic datacube with the projection of the particle spectrum in the field of view of the instrument, and takes into account the spectral and spatial resolution of the instrument. 

The operation of Aurora can be divided into four steps: first, the input file is generated with the observation parameters, the instrument representative set, and some computational parameters. In the second step, the code performs the preprocessing of the simulation according to the orientation of the galaxy in the sky. In the third step, Aurora models the emission of the gas particles taking into account the ionization and recombination processes according to the emission line to be emulated. In the fourth step, the code generates the realistic data cube with the projection of the particle spectrum in the field of view of the instrument, and takes into account the spectral and spatial resolution of the instrument. 

## Table of contents
* Physical support
* Getting started
* Modules:
   * configuration
   * snapshot_tools
   * emitters
   * spectrum_tools
   * convolutions
   * main
   * datacube
   * Secondary modules
   * rahmati
* Examples:
   * Input file
   * Aurora on GADGET Simulations
   * Aurora on Ramses Simulations
   * Post-processing of datacubes
* Advanced users

