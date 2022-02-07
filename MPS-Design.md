# Big picture

When designing a new MPI system, the first things to consider are what data do you want, and what is the budget. These questions will allow you to weight the importance of the different coil assemblies. 

* If for instance you only want to measure the harmonic response and relaxation behavior of SPIONs, then the bias coils aren't nearly as important and increasing the diameter the shielding bore will *profoundly* increase the efficiency of the drive coils at the cost of lower bias coil efficiency.

* If you want to study new SPIONs which may not saturate until 50mT or higher, then having high-quality bias coil is critical (because the drive coil simply won't achieve that without major changes to the filter/amplifier). I would also make the bore smaller because if "magnetometry"/"ac-susceptometry" is the main operational mode, then only a few mT of drive is needed and the higher efficiency is better in the bias coil. 
 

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

* The high frequency of the Tx coil is important for the wire selection, which we used Litz wire to keep the AC impedance as low as possible. We used about 1.2 mm diameter wire. 

* The homogeneity was a consideration when looking at the pairwise design of the Tx and Rx coils. We elected to have the edges of the Rx coil be within 95% of the maximum B-field amplitude within the coil. High homogeneity both allows for easier drive field feed-through, and as Panagiotopoulos et al also mention, inhomogeneity can excite particles differently causing errors with interpretation. Although with a longer drive coil comes more energy required and thus it becomes harder to drive it with a simple amplifier. 
The two figures below show A) field maps down the center axis of the drive solenoid, and B) the required length of the gradiometer if it is within 95% of the maximum of the drive field. 

* One thing that *wasn't* included in the design, and in hindsight would have been beneficial is removing a large portion of turns from the middle-- the field there is essentially wasted energy and only reduces efficiency and homogeneity to some degree (depending on the extent of turns removed/kept). One could probably remove about 1/3 of the turns and still have similar field/amp but much higher efficiency (Watt per mT).  

<img src="Figures_For_Wiki/Electrical/Drive_Fields_3cm_To_10cm.jpg">

***Figure 2:** The axial field magnitudes for a variety of drive coil lengths. Each of these coils simulated has the samed turn density (~1turn/mm) and two layers.*

<img src="Figures_For_Wiki/Electrical/NeededGradLength.jpg">

***Figure 3:** The maximum gradiometer length if the ends of the gradiometer are constrained to be within 95% of |B| max.*


2. [Receive Coils](MPS-Rx)

* **900 Turns (450 each half)**
* **12.5mm long segments**
* **34AWG Magnet Wire**
* **2.3mH, 27.0 Ohms @10kHz**

Optimizing the Rx coils is a challenge still being investigated. 

Some designs support using Litz wire for low impedance Rx, yet inherently this is going to result in a lower number of turns because Litz isn't spatially efficient-- at least the Litz wire which we had available. The premise is that Litz wire has many small strands that are individually isolated, but electrically parallelized. Because the current will only penetrate about one skin depth in the wire, the remaining copper is essentially wasted and only serves to increase losses from the nearby wires causing losses due to the proximity effect. These losses can be thought of as increased resistance, and noise is proportional to the square root of resistance, therefore Litz will have lower noise for the same cross-sectional area( [thermal coil noise](https://en.wikipedia.org/wiki/Johnson–Nyquist_noise) ). For very low-noise pre-amplifiers (<1nv/sqrt(Hz)) this is important because the "coil noise" can easily dominate.

Alternatively, you can use thin (~0.1mm) wire and get *many* turns and because signal/emf is proportional to turn count assuming the same turn locations, you increase your signal. With the high turn approach, you simultaneously increase resistance linearly (ignoring proximity/skin effect, which is a bad assumption). The SPaQ uses this approach(3). The downfall of adding too many turns is that the inductance eventually bandwidth limits the amplifier reducing the system's efficacy when looking at higher-order harmonics. 

The inductance has two implications: first is on noise, the second is self-resonance. The noise will increase with large inductive loads because the equivalent input noise is thermal noise from the load (already discussed), preamp voltage noise, and the current noise multiplied by the impedance. At high frequencies the inductive impedance may cause that term to dominate. For example, the INA217 has about 1pA/sqrt(Hz) current noise and 1nV/sqrt(Hz) voltage noise. If the equivalent impedance of the load is over 1kOhm, then the current noise will dominate. FET input preamps have very low current noise (generally), so they are popular in MPI. 

An approach that may be successful is by calculating the length of wire which would cause the noise from the coils to be equal to the noise from the pre-amp and winding the coil with that length of wire. Then simulate the coil in FEMM 4.2 (or other software) and see what the resistance and inductance is in roughly the middle of the bandwidth is. If the resistance is too high, use Litz wire. If the inductance is too high, reduce turns. If you are more interested, reading Optimal Broadband Noise Matching to Inductive Sensors: Application to Magnetic Particle Imaging by B. Zheng is a good place to start. 


3. [DC Biasing Coils](MPS-DC-Bias)

* **600 Turns**
* **96mm long**
* **20AWG Magnet Wire**

These coils are very important in keeping the cost and simplicity of the system down and are essential for magnetometry and relaxometry mode. The thought behind these coils is that a 20Hz (or so) field has *much* different requirements than a high fidelity 25kHz signal, so why combine them? By using 20AWG magnet wire with enough turns to match it to an inexpensive audio amplifier such as [the TDA7293](https://www.st.com/resource/en/datasheet/tda7293.pdf), or the [RCF IPS 700](https://www.rcf.it/products/product-detail/-/journal_content/56_INSTANCE_2MT9qNpeXdu4/20195/717908) which in our case was ~600 turns, you can get this "DC biasing" (perhaps "Near-DC" is a more fitting name?) field for much less than if we needed to maintain the high fidelity and bandwidth standards of the drive coil. Plus by doing this, you take less stress off of the drive amplifier which results in better noise/THD performance. To attenuate any noise from this coil from interfering with the Tx/Rx system, we employ a thick-walled copper tube between the biasing coils and the Tx/Rx coils. 

The tube acts as a shield for high-frequency components via eddy current cancellation but doesn't substantially diminish the efficacy of the low-frequency components (though there is a phase-lag from current to field within the tube, still). 


To mitigate the heating issue, we separate every two layers of this coil with spacers, the innermost layer is cooled by the copper tube which acts as a heat sink and the other layers act as "fins" that let passive (or forced) airflow to cool them off. See the rendering below. Otherwise, with that many layers, heat may build up over time between layers. The amplifier is thermally connected to the metal enclosure which acts as a large heat sink. The decision to include the "fins" or not is governed by how you anticipate using the system. They are great if you want to operate it for long time periods at high duty cycles. But for occasional use, they aren't worth it. They substantially reduce the efficiency (W/mT).

When designing the coil, be careful to consider the inductance of the coil. Using thick wire, adding enough turns to match to 8 Ohms seems attractive but the inductive impedance can easily overwhelm the resistive component. If you are using a DC-coupled amplifier, this is not an issue.  

<img src="Figures_For_Wiki/Electrical/DC_Bias_Coil_Explicit.png">





### Citations
     (1) N. Panagiotopoulos, Magnetic particle imaging: Current developments and future directions, 2015
     (2) A. Malhotra, Tracking the Growth of Superparamagnetic Nanoparticles with an In-Situ Magnetic Particle Spectrometer (INSPECT)
     (3) M. Van De Loosdrecht, A novel characterization technique for superparamagnetic iron oxide nanoparticles: The superparamagnetic quantifier, compared with magnetic particle spectroscopy, 2019