# Mechanical Design 

The mechanical design of the MPS system is rather flexible though there are some notes which may not be immediately obvious. This page will focus on the finer points. First, the symmetry of the coils in the bore plays a role in ensuring the fields generated due to the inevitable eddy currents are symmetric. The spatial distribution of the eddy currents is frequency-dependent, thus if you locate your gradiometer Rx coil to cancel out the drive frequency feed-through, in an asymmetric system you will *not* be positioned to ideally cancel out higher harmonics due to their different spatial maps. Below is a figure of a simple coil in an asymmetric copper tube at 1MHz showing an obvious asymmetry in the field with the |B| being ~5% different at each end of the solenoid (the simulation files are included in the project repository). 

<img src="Figures_For_Wiki/Simulations/Electrical/Symmetry_Sims_Figure.png">

***Figure 1:** An example of the fields produced by a solenoid asymmetrically located in a copper tube. The coil geometry is arbitrary, and the frequency is 1MHz to clearly illustrate the asymmetric field pattern.*

Another point is the sample holder's rigidity. The shape of the actual sample holder should, of course, be modified to accommodate whatever you are planning to scan, but keep in mind that if you include a long cantilevered beam, it will have the tendency to slowly oscillate which will impart a sinusoidal variation in your signal if the beam has not settled. Also the angle of the sample plays a role. If the sample is horizontal, so that axial direction of the coils are orthogonal to gravity, any bubbles in the phantom will tend to move around due to the magnetic forces on the nanoparticles. This will cause major artifacts in the data. Having the axial direction aligned with gravity makes it so that the magnetic forces when the bias/drive coils are powered is in the same direction as gravity, so any bubbles that are present will not move.

Lastly, we have a stepper motor built in to put the same into a reliable location or get 1D sensitivity maps of our system, but it is important to utilize the "sleep" or "enable" functionality included in the motor driver so there is no substantial current going through the driver (which is quite noisy) when you are sampling. This is a general note that should be included in the many stepper motors across the imager too.

# Electrical Design

The design of the MPS system was largely built around pragmatism and cost-efficiency. The components are generally cheap and replaceable as by keeping it cheap and simple the MPS system would be more accessible. There is a performance compromise in the form of bandwidth and harmonic distortion on the transmit end and noise performance on the receiving end. But the context of characterizing particles is important as well because there are no typically temporal limitations -- so in the case of low SNR, you can average for longer (taking note that SNR is proportional to the square root of time measured). Also because it is a spectrometer, typically it is not going to particle concentration limited unless that is what you are studying; ([Panagiotopoulos et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4411024/) suggests that significant dilutions affect physical properties in the context of MPS.(1))

## Coil Design

There are three main coils in the signal chain of this system each with an associated amplifier.

### [Transmit Coils](MPS-Tx)

* **140 Turns (70 each layer)**
* **95mm long**
* **20AWG equivalent Litz Wire**
* **61.6uH (measured in situ), 0.325 Ohms @10kHz**

The Tx coils are designed for high fidelity, high frequency, homogeneous field production. Each one of these factors played a role in the design. 
* The high fidelity came into play with the amplifier selection, as the fidelity (often quoted as "THD+N" meaning "total harmonic distortion + noise". We selected the [OPA549](https://www.ti.com/lit/ds/symlink/opa549.pdf) for its high power capacity (10A which would be ~20mT with our drive coil) as well as the low THD+N. This power op-amp is quoted with ~0.2% THD at relevant frequencies and power levels, which when combined with our Tx filter is sufficient to limit the feed-through to insignificant levels. This power op-amp is fairly cheap at $22.93 @QTY1 from Digikey at the time of writing. 
* The high frequency of the Tx coil is important for the wire selection, which we used Litz wire to keep the AC impedance as low as possible. 
* The homogeneity was a consideration when looking at the pairwise design of the Tx and Rx coils. We elected to have the edges of the Rx coil be within 95% of the maximum B-field amplitude within the coil. High homogeneity both allows for easier drive field feed-through, and as Panagiotopoulos et al also mention, inhomogeneity can excite particles differently causing errors with interpretation. Although with a longer drive coil comes more energy required and thus it becomes harder to drive it with a simple amplifier. 
The two figures below show A) field maps down the center axis of the drive solenoid, and B) the required length of the gradiometer if it is within 95% of the maximum of the drive field. 

<img src="Figures_For_Wiki/Electrical/Drive_Fields_3cm_To_10cm.jpg">

***Figure 2:** The axial field magnitudes for a variety of drive coil lengths. Each of these coils simulated has the samed turn density (~1turn/mm) and two layers.*

<img src="Figures_For_Wiki/Electrical/NeededGradLength.jpg">

***Figure 3:** The maximum gradiometer length if the ends of the gradiometer are constrained to be within 95% of |B| max.*


2. [Receive Coils](MPS-Rx)

* **900 Turns (450 each half)**
* **12.5mm long segments**
* **34AWG Magnet Wire**
* **2.3mH, 27.0 Ohms @10kHz**

Optimizing the Rx coils is a challenge still being investigated. Some designs support using litz wire for low impedance Rx, yet inherently this is going to result in a minimal number of turns because Litz isn't spatially efficient (1,2 are two examples) for very low-noise pre-amplifiers (<1nv/sqrt(Hz)) this is more important. Alternatively, you can use thin (~0.1mm) wire and get *many* turns and because signal/emf is proportional to turn count assuming the same turn locations, you increase your signal. With the high turn approach, you simultaneously increase resistance linearly (ignoring proximity/skin effect). This signal gain but resistance increase come into play when looking at the resultant SNR because [thermal coil noise](https://en.wikipedia.org/wiki/Johnson–Nyquist_noise) is proportional to the square root of resistance it appears advantageous to use more turns of thin wire. The SPaQ uses this approach(3). The downfall of adding too many turns is that the inductance eventually bandwidth limits the amplifier reducing the system's efficacy when looking at higher-order harmonics. An approach that may be successful is by calculating the length of wire which would cause the noise from the coils to be equal to the noise from the pre-amp (for the INA217 it is ~4nV/sqrt(Hz)) and winding the coil with that length of wire. That would result in prohibitively large inductances, so it becomes a balancing act largely driven by how you plan to use the system. For certain applications, high-frequency performance is less important such as in magnetometry and relaxometry to a lesser degree, so bandwidth is less crucial. Though for spectroscopy the high bandwidth is essential. 

3. [DC Biasing Coils](MPS-DC-Bias)

* **600 Turns**
* **96mm long**
* **20AWG Magnet Wire**

These coils are very important in keeping the cost and simplicity of the system down and are essential for magnetometry and relaxometry mode. The thought behind these coils is that a 20Hz (or so) field has *much* different requirements than a high fidelity 25kHz signal, so why combine them? By using 20AWG magnet wire with enough turns to match it to an inexpensive audio amplifier such as [the TDA7293](https://www.st.com/resource/en/datasheet/tda7293.pdf), or the [RCF IPS 700](https://www.rcf.it/products/product-detail/-/journal_content/56_INSTANCE_2MT9qNpeXdu4/20195/717908) which in our case was ~600 turns, you can get this "DC biasing" (perhaps "Near-DC" is a more fitting name?) field for much less than if we needed to maintain the high fidelity and bandwidth standards of the drive coil. Plus by doing this, you take less stress off of the drive amplifier which results in better noise performance. To attenuate any noise from this coil from interfering with the Tx/Rx system, we employ a thick-walled copper tube between the biasing coils and the Tx/Rx coils. The tube acts as a shield for high-frequency components via eddy current cancellation but doesn't substantially diminish the efficacy of the low-frequency components (though there is a phase-lag from current to field within the tube, still). 
To mitigate the heating issue, we separate every two layers of this coil with spacers, the innermost layer is cooled by the copper tube which acts as a heat sink and the other layers act as "fins" that let passive (or forced) airflow to cool them off. See the rendering below. Otherwise, with that many layers, heat may build up over time between layers. The amplifier is thermally connected to the metal enclosure which acts as a large heat sink.

<img src="Figures_For_Wiki/Electrical/DC_Bias_Coil_Explicit.png">





### Citations
     (1) N. Panagiotopoulos, Magnetic particle imaging: Current developments and future directions, 2015
     (2) A. Malhotra, Tracking the Growth of Superparamagnetic Nanoparticles with an In-Situ Magnetic Particle Spectrometer (INSPECT)
     (3) M. Van De Loosdrecht, A novel characterization technique for superparamagnetic iron oxide nanoparticles: The superparamagnetic quantifier, compared with magnetic particle spectroscopy, 2019