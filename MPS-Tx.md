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
     ...gain happens to be. Which is a great way to melt a coil. 
     data = startForeground(s); %Simultaneous data transmission and collection
     end

Now that the data has been sent to the amplifier, it brings up the question of which amplifier to use (briefly discussed in the overall design page). Firstly, we use the Apex PA12A as the "workhorse" amplifier for most normal operation in magnetometry mode, but to do other operations with it we have used the AE Techron 7548 which is orders of magnitude more robust, powerful, and costly. Some parameters to consider when selecting the amplifier are: 
* Total power transfer and what thermal considerations are implied
* THD+N (Total Harmonic Distortion + Noise)
* Voltage Power Supply/Swing

### Power Transfer

This consideration is fairly straightforward in the sense that all amplifiers have a rating of X Watts, and beyond that, it will either break or severely degrade. Yet, this rating is often heavily caveated. From the Apex PA12A datasheet:
     "Rating delivered power is highly application dependent and therefore can be misleading. For example, the 125W internal dissipation rating of the PA12 could be expressed as an output rating of 250W for audio (sine wave) or as 440W if using a single-ended DC load. Please note that all vendors rate maximum power using an infinite heatsink".  Read more [Here](https://www.apexanalog.com/resources/appnotes/an11u.pdf)

Simultaneously, without these specified infinite heat sinks, you can approach the limits of the system by limiting the duty cycle (as is done with this system). With systems such as the Techron 7224/7548 or audio amplifiers like the Crown XTi 2002 (which we have used for the DC Bias) come with built-in thermal regulation and takes the question out of this. 

As with any amplifier, impedance matching is crucial to maximizing power transfer. There have been innumerable written on the topic, but in short, if the load is very high impedance the amplifier is voltage limited, and too low impedance it will be current limited and somewhere in-between is an optimum (often quoted on the datasheet). 

### THD+N 

On amplifier datasheets, there is typically a value that quantifies the linearity of the system as the Total Harmonic Distortion + Noise. With MPI primarily assessing the harmonic distortion due to particles, having a highly linear amplifier is of course essential. We have found a value of 0.1% to be sufficient because the filter attenuates the harmonic distortion by >40dB past that. The value for THD+N is both a function of frequency and power thus operating point is a consideration. 

### Voltage Power Supply/Swing

The power supplies for amplifiers such as the Techron or Crown are integrated but for other amplifiers such as the Apex PA12A they require external power. For the design of this drive system, we use a single power supply (as opposed to dual supply. i.e. we provide +24V and GND, whereas dual power supply would be +12V/-12/GND). This has the advantage of being cheaper/perhaps more spatially efficient at the cost of a bit more complexity on the control circuitry. Implications and application notes are described in more detail [here](https://www.apexanalog.com/resources/appnotes/an21u.pdf). *at this point it is probably clear that I have referenced the Apex application notes quite regularly. They are a great resource!*
Another note when driving a load with an amplifier is to *not* give it too high voltage. Think of it this way, if you supply 48V and the load is 4 Ohms, and you want 2 Amps, Ohms law tells us that will be 8V-- the 40V needs to drop somewhere which means more power dissipation (heat) in the amplifier. For that reason, we are (at the time of writing) using a 24V supply to allow a balance between range of current and heat. This is one of those application-specific parameters, so it may be different if you plan to primarily run in spectroscopy mode, which requires high amplitude drive current. Because the Apex PA12A is not a "rail to rail" amplifier, it cannot drive loads to the supply voltage limits. From the datasheet, if you drive 3Amps, there will be a 2.3V drop from the positive supply and 3.8V drop from the negative supply. 

### Other considerations

The aforementioned parameters are just scratching the surface of what factors play roles in deciding which amplifier will be most well suited for this application. Obviously, cost is an implied consideration given the suggested components (PA12A, Crown XTi 2002, Techron 7224) span nearly three orders of magnitude ($100, ~$700, ~$5k respectively). Bandwidth, common-mode rejection, open-loop gain, etc. are all important parameters but as this is not an all-encompassing guide for amplifier design I would recommend [Analog Device's book on amplifiers](https://www.analog.com/en/education/education-library/amplifier-applications-guide.html) as one place to start.

## The filter

No signal, especially high-power waveforms, will be pure mono-harmonic sinusoids. Besides inherent noise, there is harmonic distortion on the order of 0.1%. Besides the distortions and noise, the other goal of filtering is to reduce the impedance of the load at the driving frequency which limits the burden on the amplifier. 

In the first iteration of this filter, we choose to use a low pass topology allowing the flexibility to drive at a range of frequencies without modifying the hardware and simultaneously applying the near-DC biasing field with the same coil. With this setup, there are a few challenges that immediately arise. First, any DC voltage which (intentionally or not) is outputted from the amplifier will manifest in DC current-- with the NI-DAQ's capacity to crash while outputting (and stay at the last transmitted value) there is a possibility to accidentally send excessive DC current and damage the coils. Second, by employing the drive coil to apply the bias field, there is a tremendous thermal burden on these coils which are quite difficult to cool-- for a simple magnetometry case, we bias from -30mT to +30mT and drive at 1mT-- with these parameters and the Tx Coil's 2mT/Amp, you need 15amps (~10A RMS) to bias whereas the drive is closer to .5A which would lead to much worse drift issues (plus potential damage).
Once we settled on a filter that blocks DC current, we choose to have the response enable a range of drive frequencies. For each capacitor combination, there are two resonant frequencies, and the regions between are low impedance enough to drive with low amplitudes. 
The filter is designed to be fourth-order as it seemed to be the qualitative optimization between cost, complexity, and harmonic attenuation. Spending excessive time optimizing for harmonic attenuation is probably futile if you use the relatively cheap PP-metallized film capacitors because they impart some degree of nonlinearity (discussed slightly more [here](https://github.com/OS-MPI/OS-MPI-Main/wiki/Passive-Component-Selection). For our small-bore imager, we use Celem power capacitors. 

Below are the current filter schematics and filter responses with three different capacitor configurations.

<img src="Figures_For_Wiki/Electrical/txfilter2.png">

<img src="Figures_For_Wiki/Electrical/txfilterschematic2PA2.png">

## Tx Coil 
 
The excitation (also called the “Tx” or “Drive” coil) is used to excite the SPIONs with an AC magnetic field and thereby enabling the examination of their behavior. In our case, we chose to use three different drive frequencies (though these values can be modified to fit other applications): 10 kHz, 25 kHz, and 40 kHz. For transmitting these AC fields, a two-layer solenoid coil is used.

The inner diameter was chosen as small as possible to achieve the highest (and most homogenous) possible field inside (homogeneity increases due to smaller edge effects with increasing length-to-diameter ratio). Among the design considerations are the Rx coil must fit into the Tx coil and a smooth, precise movement between these two coils must be possible, thereby allowing maximal cancellation of the feedthrough. To allow for the sample and sample holder to freely fit within the Rx coil, the ID of the first layer was designed at 18mm. The length of the coil was determined in combination with the Rx coil design. The far edges of the gradiometer should be located in 95% (semi-arbitrary value) of the drive field to achieve high attenuation of the feedthrough. With a longer Tx coil, its field around the Rx becomes more homogenous and with this greater cancellation is achieved, alternatively, the two halves of the gradiometer can be separated more which limits the amount of signal picked up in the second half of the gradiometer-- previous simulations have shown this effect to be very minor past ~4 diameter's spacing between sections. With these considerations in mind, we settled for 96mm length.

To achieve a higher field with these given coil parameters, you can increase the turn density. For this, it’s possible to use thinner wire to have more turns per length, but it’s also possible to add more layers. We decided on the thinnest Litz wire we have (~20AWG equivalent). Thinner wire means more resistance and thus more heating, but we decided for the thinner wire as the alternative (more layers) decreases homogeneity, increases cost, and once the heat has accumulated having more layers makes it difficult for heat to dissipate as there is no direct contact with the air. Litz wire is probably the best choice for high frequencies to keep the impedance as low as possible.

On the note of wire selections, we primarily use Litz wire for AC applications largely for the lower high-frequency impedance, but also because of availability. Though in the case that it isn't available at these drive frequencies and wire diameters Litz wire versus solid wire isn't a major difference -- in fact, a solid wire may be just as good to increased packing density of the conductor. Our coil is 325mOhms at 10kHz and 1.3mm diameter wire of equal length would be 100mOhms according to [this online calculator](http://www.chemandy.com/calculators/round-wire-ac-resistance-calculator.htm) though that does *not* include coil geometry effects such as proximity effect. Using 16AWG magnet wire (1.3mm diameter), a nearly equivalent coil (130 turns) was measured to have 680mOhms-- so despite not being quite as good, the difference is not going to fundamentally alter the project's outcome. 

For manufacturing the coil we printed a holder with a track for the wire. We designed two half tubes, also with tracks for winding, which fit over the first wound layer (a "clam-shell" construction). This helps to wind the second layer neatly. On both ends of the half tubes, we filed a bit material down to make sure that the litz wire can be wound from one layer to the next without breaking it (see below). In summary, the procedure to wind the drive coil is: printing all parts, winding the first layer on the main holder, adding the two half tubes and then winding the second layer. To make sure that everything stays in place and doesn’t break, we epoxied the coil.The wound coil is shown in the figures below.

<img src="Figures_For_Wiki/Electrical/Tx_Coil.jpg">

<img src="Figures_For_Wiki/Electrical/Tx_Zoom.jpg">


#### Citations
     * (1) Pulsed Excitation in Magnetic Particle Imaging, Z. Wei Tay et al. 2019
