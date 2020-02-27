#  **Overview**


<img src="Figures_For_Wiki/MPS_System_Photo_1.jpg">


## Motivation & Goal
The goal of this project is to create a design for a simple, cheap, and conveniently packaged MPS system that can be constructed and implemented in any MPI or SPION lab. There are *many* MPS systems talked about in publications, and many others available for purchase, yet compiling information from literature into a functioning design can be difficult (especially if the lab's focus isn't hardware), and purchasing one can be cost-prohibitive. 

## System Layout

The MPS system has three major divisions - a [transmit (Tx) system](MPS-Tx), a [receive (Rx) system](MPS-Rx), and the [DC-bias system](MPS-DC-Bias). Unlike the MPI imager we describe, this MPS device has no major moving mechanical parts or FFL magnets. With the transmit system there is a filter that has been designed to be flexible with respect to it's tuning to allow for easy switching between drive frequency ranges similar to (1). On the Rx side, we have the gradiometer coil, a home-built pre-amplifier designed around the [INA217](http://www.ti.com/lit/ds/symlink/ina217.pdf). We don't employ an Rx filter to maximize flexibility regarding drive frequency.

## System Operation
As of now, there are three primary operation modes, a [spectroscopy mode](MPS-Spectroscopy) giving the system its name, a [magnetometry mode](MPS-Magnetometry), and a [relaxometry mode](MPS-Relaxometry). In the spectroscopy mode, the user drives particles within the Rx coil into saturation with a high amplitude AC signal and looks at the resulting frequency spectra [see S. Biederer et al.,2009](https://iopscience.iop.org/article/10.1088/0022-3727/42/20/205007/meta)(2). With magnetometry, the goal is to superimpose a high amplitude near-DC signal with a lower amplitude AC field at the drive frequency; in this mode, the signal is recorded at the drive frequency with the signal amplitude being proportional to the magnetic susceptibility of the particles at that particular magnetic dc-bias. Finally, the relaxometry mode has been heavily employed in X-space reconstruction and essentially mimics the net fields on a discrete particle within an MPI's FOV by applying a high-frequency drive field at "normal imaging" amplitudes (5-20mT) and superimposing a near DC, high amplitude (>=50mT) bias field to mimic the gradient field's saturation effect. In "relaxometry mode" the non-linearities are used to elucidate the relaxation time constant of the particles. Relaxometry is described in detail by N. Garraud and colleagues [in this paper](https://iopscience.iop.org/article/10.1088/1361-6560/aad97d/meta). For further discussion on these modes see the [modes of operation page](MPS-Modes-of-operation).

----
*"The best material model for a cat is another, or preferably the same cat" - Rosenblueth & Wiener, Philosophy of Science, 1945*

### Citations
     (1) A. Behrends et al., Introducing a frequency-tunable magnetic particle spectrometer, 2015
     (2) S. Biederer et al., Magnetization response spectroscopy of superparamagnetic nanoparticles for magnetic particle imaging, 2009
     (3) N. Garraud et al., Benchtop magnetic particle relaxometer for detection, characterization and analysis of magnetic nanoparticles