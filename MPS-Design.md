# Mechanical Design 

The mechanical design of the MPS system is rather self-explanatory and flexible. Within the design, there are some notes which may not be immediately obvious, though, so this page will focus on the finer points. First, the symmetry of the coils in the bore plays a role in ensuring the fields generated due to the inevitable eddy currents are symmetric. While this may seem obvious, the implications are subtle and quickly diverge into the electrical design, but alas they are discussed here. The spatial distribution of the eddy currents is frequency-dependent, thus if you perfectly locate your gradiometer Rx coil to cancel out the fundamental frequency feedthrough, in an asymmetric system you will *not* be positioned to ideally cancel out higher harmonics due to their different spatial maps. Below is a figure of a simple coil in an asymmetric copper tube at 1MHz showing an obvious asymmetry in the field with the |B| being ~5% different at each end of the solenoid (the simulation files are included in the project repository). 

Another (more mechanical) point is the sample holder's rigidity. The shape of the actual sample holder should, of course, be modified to accommodate whatever you are planning to scan, but keep in mind that if you include a long cantilevered beam, it will have the tendency to slowly oscillate (proportional to the length^(-2)) which will impart a sinusoidal variation in your signal if the beam has not settled. 

Lastly, we have a stepper motor built in to put the same in to a reliable location or get 1D sensitivity maps of our system, but it is important to utilize the "sleep" or "enable" functionality included in the motor driver so there is no current going through the driver (which is quite noisy) when you are sampling. This is a general note that should be included in the many stepper motors across the imager too.

# Electrical Design

## Coil Design

## Filter Design
