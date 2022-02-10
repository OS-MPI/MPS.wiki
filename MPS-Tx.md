# MPS Transmit
(Currently changing the design, so there may be some inconsitencies, please email me if you want up-to-date information)

* **70 Turns**
* **91mm long**
* **18 AWG magnet wire**
* **18.4uH, 0.175 Ohms @25kHz (Simulated in FEMM 4.2)**

## Overview
The purpose of the transmit system, as the name implies, is to transmit the excitation waveform which in turn magnetizes the particles in such a way that generates the signal of interest. Typically, this is a sinusoidal wave ranging from 1kHz upwards of 70kHz (although 15-35kHz is a more standard range.) Exceptions include [Pulsed-excitation MPI](https://ieeexplore.ieee.org/abstract/document/8638846) (1) but for the purposes of this project, we have limited the scope to sinusoidal excitation. To accomplish this three steps must occur, waveform generation and amplification, filtering, and finally the actual transmission.

## Waveform Generation and Amplification

Waveform generation is done with an analog output (AO) channel on the NI-DAQ (DAQ=Data acquisition board/console) [more on the DAQ selection](DAQ-Selection). Ideally it would be a differential output, though depending on the DAQ which is used, it may not be an option due to limited AO channels such as with the 6211, and in that case signal generation is done in a 'single-ended' configuration. The section of code which sends this wave is as follows (MATLAB):

     function [data] = SendData(s,DriveAmp,BiasAmp,fs,PulseTime, fBias, fDrive)
     timepts = 0:1/fs:PulseTime; %defining a time vector
     DriveFunk = @(t) DriveAmp* sin(2*pi*fDrive*t); %Creating an "anonymous functions" which is sinusoidal at the drive freq
     DriveData = DriveFunk(timepts); %Creating a vector representing the transmitted wave IN VOLTS
     BiasFunk = @(t)BiasAmp*sin(2*pi*fBias*t);
     BiasData = BiasFunk(timepts);
     queueOutputData(s,[[DriveData 0 0 0 0]',[BiasData 0 0 0 0]']) %Queuing the data to be sent with trailing zeros ...
     ...(we noticed that the NI-DAQ will stay at whatever the last value in the vector is, so if ends on a "1" when ...
     ...the function ends it will fix the output at 1V and thus the amplifier will output 1V*~20dB or whatever the...
     ...gain happens to be. Which is a great way to melt a coil if it is DC-coupled. 
     data = startForeground(s); %Simultaneous data transmission and collection
     end

Now that the data has been sent to the amplifier, it brings up the question of which amplifier to use. In the current implementation, we use a board that was designed around the OPA549. There are a few considerations in the selection of which amplifier to use. Namely, power capacity, total harmonic distortion (THD), Voltage supply/Swing,


### Power Transfer

Any amplifier has some power rating either explicitly given (e.g. XXX Watts RMS) or implicit in that it can output a certain voltage and current. At the end of the day, this in tandem with the coil properties will determine the maximum drive field. For instance, the OPA549 can output 10A (peak) and we have it operating with a maximum 10V peak (20V pk-pk), so the maximum power delivered is 100W peak (Ipk*Vpk if the load is resistive). If the load is 500mOhms, and has 1mT/amp (example numbers, not based on actual coil) then the maximum current delivered is sqrt(100W/0.5 Ohms), so 14 Amps peak or 14mT. 

There's no beating this and allows the designer to get a pretty good idea of how much field they can expect. This also ignores thermal issues, which can be dealt with if the duty cycle is kept low and an appropriate wire size is picked. 

The filter design includes the impedance matching section and is absolutely critical to reach this maximum. A poor filter design may have an efficiency of 50%, whereas a proper design may have an order of magnitude lower losses.  


### THD+N 

On amplifier datasheets, there is typically a value that quantifies the linearity of the system as the Total Harmonic Distortion + Noise. With MPI primarily assessing the harmonic distortion due to particles, having a highly linear amplifier is important. We have found a value of 0.1% to be sufficient because the filter attenuates the harmonic distortion considerably past that. The value for THD+N is both a function of frequency and power so the operating point must be considered when looking at the specifications. 

### Voltage Power Supply/Swing

The power supplies for amplifiers such as the Techron or the IPS700 are integrated but for other amplifiers such as drive amplifier we designed require external power supplies. For the design of this drive system, we use a single power supply (as opposed to dual supply. i.e. we provide only +24V, whereas dual power supply would be +12V/-12/GND). This has the advantage of being cheaper/perhaps more spatially efficient (only one supply is needed) at the cost of needing to AC couple the amplifier (i.e. use a series capacitor). 


### Other considerations

The aforementioned parameters are just scratching the surface of what factors play roles in deciding which amplifier will be most well suited for this application. Obviously, cost is an implied consideration given the suggested components (OPA549, IPS700, Techron 7224) span nearly three orders of magnitude (<$100, ~$500, ~$5k respectively). Bandwidth, common-mode rejection, open-loop gain, etc. are all important parameters but as this is not an all-encompassing guide for amplifier design I would recommend [Analog Device's book on amplifiers](https://www.analog.com/en/education/education-library/amplifier-applications-guide.html) as one place to start.

## The filter

See [The page for filter design](https://os-mpi.github.io/MIT-MGH_Drive-Filter/). 

No signal, especially high-power waveforms, will be pure mono-harmonic sinusoids. Besides inherent noise, there is harmonic distortion on the order of 0.1%. Besides the distortions and noise, the other goal of the filtering circuit is to transform the coil's impedance to a value that the amplifier can transfer maximum power into. If the load impedance appears to be too small, the amplifier will be current limited, and it will be voltage limited if the impedance is too high-- the goal is to find the point (or range) where it is equally current and voltage limited. 



The filter is designed to be a maximally sharp band-pass filter with an additional stage that transforms the impedance. This topology restricts the use to a single narrow frequency range, but it performs very well. Filters that allow for a wide bandwidth will inevitably have less attenuation at the harmonics, be less efficient, and/or more complex. 

We transformer-couple the filter to reduce the common-mode noise and match to the amplifier, and for more details see the page for filter design linked above. In short, by keeping the flux in the core low, it will likely not add any significant distortion.
 


## Tx Coil 

The excitation (also called the “Tx” or “Drive” coil) is used to excite the SPIONs with an AC magnetic field and thereby enabling the examination of their behavior. In this case, we chose 23.8kHz (1MHz/42) to drive at, to be similar to the drive frequency of the imaging system. There is no reason why 25 kHz couldn't be used.  


The inner diameter was chosen as small as possible to achieve the highest (and most homogenous) possible field inside (homogeneity increases due to smaller edge effects with increasing length-to-diameter ratio). Among the design considerations are the Rx coil must fit into the Tx coil and a smooth, precise movement between these two coils must be possible, thereby allowing maximal cancellation of the feedthrough. To allow for the sample and sample holder to freely fit within the Rx coil, the ID of the first layer was designed at 21.5 mm. The length of the coil was determined in combination with the Rx coil design. Earlier designs prioritized homogeneity, but axial homogeneity is a bit unnecessary to focus on because there will still be some gradient in the radial direction.

The newer design focused on efficiency. The factors which primarily influence the efficiency of any given turn (mT at the sample per unit power in that turn) are: i) turn diameter, ii) Wire diameter and composition (Litz vs magnet), iii) Axial distance from the turn to the sample.

Turn diameter is critical because if the diameter gets wider, the wire length is longer (more resistance), and it couples much more strongly with the bore inducing more eddy currents. This means the losses go up and field goes down and should be avoided if at all possible. Because of this we removed the second layer from the design as the efficiency of the second layer turns was far lower than the first layer. It also makes it harder for heat to get out.

Wire diameter influences the achievable turn density where smaller wire can have more turns but of course bigger diameters means more copper cross-sectional area. Though, because of the skin (and proximity) effect, beyond about one skin depth (~400um) radius the wire becomes far more resistive. Litz wire (many individually insulated strands) mitigates these effects, but because of imperfect packing density, essentially loses useful copper area. At 25kHz with only one layer Litz wire had very little benefit for a similar cross-sectional area so magnet wire was chosen. Specifically, 18AWG (~1mm diameter) as it is roughly one skin depth radially. 

If the turns are placed far from the sample, they won't contribute to the field at the sample's location. So the turns around the center (far from either the sample or the compensation half of the gradiometer) were not wound. 

### Discussion of old designs:

It is probably useful for the reader to see our old designs to motivate some of the decisions. The first observation is that there are two layers with a plastic spacer. This is not an ideal design because the outer layer is far less efficient (because of its proximity to the tube) but also because it essentially traps the heat in the first layer. More turns also means higher voltages which will couple capacitively to the Rx coil (not ideal). The solenoid is unbroken (turns are the entire length), so the turns in the center don't contribute substantially to field. All things considered, the newer design (picture will be added shortly) increases the efficiency by about a factor of 2.


<img src="Figures_For_Wiki/Electrical/Tx_Coil.jpg">

<img src="Figures_For_Wiki/Electrical/Tx_Zoom.jpg">


#### Citations
     * (1) Pulsed Excitation in Magnetic Particle Imaging, Z. Wei Tay et al. 2019
