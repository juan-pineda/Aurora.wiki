
# Aurora

Aurora generates a realistic data cube from a hydrodynamic simulation of galaxies and a set of parameters representative of the instrument to be imitated in the mock observation. The generated datacubes can be analyzed with traditional tools used in real galaxy observations. This code emulates the emission of the gas particles in the simulation and their recording in the integral field spectrographs of large telescopes. Aurora models the emission processes taking into account the physical characteristics of the gas particles in the simulation such as: density, temperature, ionization state, particle velocity, and the characteristics of the observation and the instrument such as: redshift, the orientation of the galaxy in the sky, its distance, and the spatial and spectral resolution of the measuring instrument, etc. 

The operation of Aurora can be divided into four steps: first, the input file is generated with the observation parameters, the instrument representative set, and some computational parameters. In the second step, the code performs the preprocessing of the simulation according to the orientation of the galaxy in the sky. In the third step, Aurora models the emission of the gas particles taking into account the ionization and recombination processes according to the emission line to be emulated. In the fourth step, the code generates the realistic datacube with the projection of the particle spectrum in the field of view of the instrument and takes into account the spectral and spatial resolution of the instrument. 

This Wiki stores detailed documentation of the code, some examples for generating and post-processing realistic data cubes, and how to add or modify functions to aurora according to the user's needs. 



<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary><h2>Table of Contents</h2></summary>
  <ul>
    <li>
      <a href="https://github.com/juan-pineda/Aurora/wiki/second-page">Installation</a>
    </li>
    <li>
      <a href="https://github.com/juan-pineda/Aurora/wiki/second-page">Physical support</a> 
    </li>
    <li><a href="#usage">Modules</a>
      <ul>
        <li><a href="#prerequisites">Configuration</a></l>
        <li><a href="#installation">Snapshot_tools</a></li>
        <li><a href="#installation">Emitters</a></li>
        <li><a href="#installation">Spectrum_tools</a></li>
        <li><a href="#installation">Convolutions</a></li>
        <li><a href="#installation">Main</a></li>
        <li><a href="#installation">Datacube</a></li>
        <li><a href="#installation">Secondary modules</a></li>
        <li><a href="#installation">Rahmati</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Examples</a>
      <ul>
         <li><a href="#prerequisites">Input file</a></li>
         <li><a href="#prerequisites">Aurora on GADGET Simulations</a></li>
         <li><a href="#prerequisites">Aurora on Ramses Simulations</a></li>
         <li><a href="#prerequisites">Post-processing of datacubes</a></li>
      </ul>
    </li>
    <li><a href="#contributing">Advanced users</a></li>
  </ul>
</details>
