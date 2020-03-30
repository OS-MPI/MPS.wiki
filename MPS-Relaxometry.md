# Overview (Page under construction)

The goal of relaxometry is to understand the dynamics of SPIONs being excited similarly to how they are when imaging. Unlike magnetometry, in relaxometry, the drive field amplitude will be on the order of 10mT, so most of the assumptions that make were made in magnetometry mode fall apart. Notably, there can be no linear approximation in this mode of operation, and hysteresis plays a prominent role. Because there is not this linear approximation in the analysis, relaxometry can provide data such as relaxation time constants which can play a role in reducing the blurring in image reconstruction. On the other hand, Relaxometry has higher hardware demands-- it requires a higher sampling rate to get satisfactory results, requires both coils operating at high power, and the excitation field (both drive and bias) need to be measured with high fidelity. 

For some good places to start reading about this technique see the following sources (in no particular order):

* Relaxation in X-Space Magnetic Particle Imaging, L. Croft et al. 2012
* Effective Viscosity of Magnetic Suspensions, M. Shliomis, 1972
* Benchtop magnetic particle relaxometer for detection, characterization and analysis of magnetic nanoparticles, N.Garrault et al. 2018
* Ferrohydrodynamic relaxometry for magnetic particle imaging, P. Goodwill et al. 2011

## Data Acquision Process

For the most part, it is identical to the magnetometry mode where there are two fields superimposed: the excitation field which yields signal from the particles, and a second field which biases the magnetization of the SPIONs. In this mode, the excitation field should be roughly that which you plan to image with, and the biasing field should fully saturate the particles. For most SPIONs which work for MPI, drive amplitudes are ~6-18mT, and the particles generally saturate by ~50mT. Additionally, while the drive field should be sinusoidal, there is considerably more flexibility in the bias field. If you do choose to use a TDA7293, or another similar audio amplifier that is AC coupled, it is probably easiest to use a sine wave at the lowest allowable frequency. The lower frequencies will induce less voltage in the Rx (ideally everything is decoupled, but practically it wont be), and make the analysis cleaner.

 




