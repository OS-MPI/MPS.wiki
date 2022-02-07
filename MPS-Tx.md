# MPS Transmit

* **140 Turns (70 each layer)**
* **95mm long**
* **20AWG equivalent Litz Wire**
* **61.6uH (measured in situ), 0.325 Ohms @10kHz**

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

There's no beating this and allows the designer to get a pretty good idea of how much field they can expect. This also ignores thermal issues, which can be dealt with if the duty cycle is kept low. 

The filter design includes the impedance matching section and is absolutely critical to reach this maximum. A poor filter design may have an efficiency of 50%, whereas a proper design may have an order of magnitude lower losses.  


### THD+N 

On amplifier datasheets, there is typically a value that quantifies the linearity of the system as the Total Harmonic Distortion + Noise. With MPI primarily assessing the harmonic distortion due to particles, having a highly linear amplifier is important. We have found a value of 0.1% to be sufficient because the filter attenuates the harmonic distortion by >40dB past that. The value for THD+N is both a function of frequency and power thus operating point is a consideration. 

### Voltage Power Supply/Swing

The power supplies for amplifiers such as the Techron or the IPS700 are integrated but for other amplifiers such as drive amplifier we designed require external power supplies. For the design of this drive system, we use a single power supply (as opposed to dual supply. i.e. we provide only +24V, whereas dual power supply would be +12V/-12/GND). This has the advantage of being cheaper/perhaps more spatially efficient (only one supply is needed) at the cost of needing to AC couple the amplifier (i.e. use a series capacitor). 


### Other considerations

The aforementioned parameters are just scratching the surface of what factors play roles in deciding which amplifier will be most well suited for this application. Obviously, cost is an implied consideration given the suggested components (OPA549, IPS700, Techron 7224) span nearly three orders of magnitude (<$100, ~$500, ~$5k respectively). Bandwidth, common-mode rejection, open-loop gain, etc. are all important parameters but as this is not an all-encompassing guide for amplifier design I would recommend [Analog Device's book on amplifiers](https://www.analog.com/en/education/education-library/amplifier-applications-guide.html) as one place to start.

## The filter

See [The page for filter design](https://os-mpi.github.io/MIT-MGH_Drive-Filter/). 

No signal, especially high-power waveforms, will be pure mono-harmonic sinusoids. Besides inherent noise, there is harmonic distortion on the order of 0.1%. Besides the distortions and noise, the other goal of filtering is to reduce the impedance of the load at the driving frequency which limits the burden on the amplifier. 

In the first iteration of this filter, we choose to use a low pass topology allowing the flexibility to drive at a range of frequencies without modifying the hardware and simultaneously applying the near-DC biasing field with the same coil. With this setup, there are a few challenges that immediately arise. First, any DC voltage which (intentionally or not) is outputted from the amplifier will manifest in DC current-- with the NI-DAQ's capacity to crash while outputting (and maintain the output at the last transmitted value) there is a possibility to accidentally send excessive DC current and damage the coils. Second, by employing the drive coil to apply the bias field, there is a tremendous thermal burden on these coils which are quite difficult to cool-- for a simple magnetometry case, we bias from -50mT to +50mT and drive at ~1mT-- with these parameters and the Tx Coil's 2mT/Amp, you need 25amps (~17A RMS) to bias whereas the drive is closer to .5A which would lead to much worse drift issues (plus potential damage).
Once we settled on a filter that blocks DC current, we choose to have the response enable a range of drive frequencies. For each capacitor combination, there are two resonant frequencies, and the regions between are low impedance enough to drive with low amplitudes. 
The filter is designed to be fourth-order as it seemed to be the qualitative optimization between cost, complexity, and harmonic attenuation. Spending excessive time optimizing for harmonic attenuation is probably futile if you use the relatively cheap PP-metallized film capacitors because they impart some degree of nonlinearity (discussed slightly more [here](https://github.com/OS-MPI/OS-MPI-Main/wiki/Passive-Component-Selection). For our small-bore imager, we use Celem power capacitors. 


## Tx Coil 
 
* This section is fairly out of date, but will be updated soon. 

The excitation (also called the “Tx” or “Drive” coil) is used to excite the SPIONs with an AC magnetic field and thereby enabling the examination of their behavior. In our case, we chose to use three different drive frequencies (though these values can be modified to fit other applications): 10 kHz, 25 kHz, and 40 kHz. For transmitting these AC fields, a two-layer solenoid coil is used.

The inner diameter was chosen as small as possible to achieve the highest (and most homogenous) possible field inside (homogeneity increases due to smaller edge effects with increasing length-to-diameter ratio). Among the design considerations are the Rx coil must fit into the Tx coil and a smooth, precise movement between these two coils must be possible, thereby allowing maximal cancellation of the feedthrough. To allow for the sample and sample holder to freely fit within the Rx coil, the ID of the first layer was designed at 18mm. The length of the coil was determined in combination with the Rx coil design. The far edges of the gradiometer should be located in 95% (semi-arbitrary value) of the drive field to achieve high attenuation of the feedthrough. With a longer Tx coil, its field around the Rx becomes more homogenous and with this greater cancellation is achieved, alternatively, the two halves of the gradiometer can be separated more which limits the amount of signal picked up in the second half of the gradiometer-- previous simulations have shown this effect to be very minor past ~4 diameter's spacing between sections. With these considerations in mind, we settled for 96mm length.

To achieve a higher field with these given coil parameters, you can increase the turn density. For this, it’s possible to use thinner wire to have more turns per length, but it’s also possible to add more layers. We decided on the thinnest Litz wire we have (~20AWG equivalent). Thinner wire means more resistance and thus more heating, but we decided for the thinner wire as the alternative (more layers) decreases homogeneity, increases cost, and once the heat has accumulated having more layers makes it difficult for heat to dissipate as there is no direct contact with the air. Litz wire is probably the best choice for high frequencies to keep the impedance as low as possible.

On the note of wire selections, we primarily use Litz wire for AC applications largely for the lower high-frequency impedance, but also because of availability. Though in the case that it isn't available at these drive frequencies and wire diameters Litz wire versus solid wire isn't a major difference -- in fact, a solid wire may be just as good to increased packing density of the conductor. Our coil is 325mOhms at 10kHz and 1.3mm diameter wire of equal length would be 100mOhms according to [this online calculator](http://www.chemandy.com/calculators/round-wire-ac-resistance-calculator.htm) though that does *not* include coil geometry effects such as proximity effect. Using 16AWG magnet wire (1.3mm diameter), a nearly equivalent coil (130 turns) was measured to have 680mOhms-- so despite not being quite as good, the difference is not going to fundamentally alter the project's outcome. 

For manufacturing the coil we printed a holder with a track for the wire. We designed two half tubes, also with tracks for winding, which fit over the first wound layer (a "clam-shell" construction). This helps to wind the second layer neatly. On both ends of the half tubes, we filed a bit material down to make sure that the litz wire can be wound from one layer to the next without breaking it (see below). In summary, the procedure to wind the drive coil is: printing all parts, winding the first layer on the main holder, adding the two half tubes and then winding the second layer. To make sure that everything stays in place and doesn’t break, we epoxied the coil.The wound coil is shown in the figures below.

<img src="Figures_For_Wiki/Electrical/Tx_Coil.jpg">

<img src="Figures_For_Wiki/Electrical/Tx_Zoom.jpg">


#### Citations
     * (1) Pulsed Excitation in Magnetic Particle Imaging, Z. Wei Tay et al. 2019
