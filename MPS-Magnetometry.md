The ability to accurately characterize particles in a tracer-based modality such as MPI is crucial, especially when experimenting with varying particle environments, but also to validate the quality of particles. To respond to this need we have developed our MPS system with a magnetometry mode. This mode is fairly similar to, and partially inspired by the "Superparamagnetic Quantifier" developed by Van De Loosdrech and colleagues (1) through our system has some notable hardware differences. [Their paper](https://aip.scitation.org/doi/10.1063/1.5039150) has a thorough discussion of the working principle which we are describing here as "magnetometry". 

# Functional Principle

Our system operates by measuring the magnetic susceptibility of the particles within the Rx gradiometer. To do this we superimpose two magnetic fields. One high amplitude and low frequency, the other low amplitude and high frequency. Below are a series of figures illustrating this. 
In order the figures show:
1. Excitation waveform (External field)
2. A zoomed in section of the waveform showing the high frequency, low amplitude component
3. The acquired signal across time
4. The acquired signal when plotted versus the external field
5. An integration of signal vs field plot with the boundary condition that at zero eternal field, there is zero magnetization
<img src="Figures_For_Wiki/Simulations/MPS/ExcitationWave.png">

<img src="Figures_For_Wiki/Simulations/MPS/ExcitationWave_Zoom.png">

<img src="Figures_For_Wiki/Simulations/MPS/Signal.png">

<img src="Figures_For_Wiki/Simulations/MPS/SignalVsField.png">

<img src="Figures_For_Wiki/Simulations/MPS/Particle_MH_Sim.png">

The MATLAB script which simulates this mode of operation is also posted as part of the project. Within this script, you can add noise, modify particle parameters, and drive feedthrough to see how they would effect the signal. 




### Citations
     (1) M. Van De Loosdrecht, et al. A novel characterization technique for superparamagnetic iron oxide nanoparticles: The superparamagnetic quantifier, compared with magnetic particle spectroscopy, 2019

