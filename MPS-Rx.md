# Receive Coil Overall Design

The detected particle signal is always superimposed by drive field feedthrough. Therefore, to minimize the dynamic range requirement on the pre-amp, it’s good to use a gradiometric receive coil to cancel out the unwanted signal. While there have been a few proposed designs (all which have pros and cons and discussed further below) we have elected to use a two-part gradiometer of 450 turns per side (900 total). The gradiometer has a resistance of 27.0 Ohms (@10kHz) and an inductance of 2.30mH. 

The parameters of this coil are chosen based on a few assumptions: The length of each coil (receive and cancellation part) should be bigger than its radius to maximize the homogeneity of the sensitive region. A certain distance between both coils is also needed to prevent signal in one coil from significantly inducing a signal in the opposite one. Both coils should also be located in the most homogeneous part of the drive field to detect the same field and enable more accurate Tx decoupling. We decided that both coils should be located in 95% of the drive field semi-arbitrarily.

To get a high induced voltage through the particles, a high turn density is necessary based on the law of reciprocity. To reach that, we are using thin magnet wire (34 AWG, 0.16mm diameter) and determined the number of turns with noise matching to the preamplifier (more turns, higher resistance, higher noise -> match with preamp noise). For now, we are using 450 turns on each part of the gradiometer, though in theory more would be better as the preamplifier states an ideal input impedance of ~200 Ohms. In order to get the right number of turns, we rotated the Rx coil holder with a stepper motor and set the number of turns of the motor to 10 and used a for us reasonable speed. Due to that, we had to wind 45 times the 10 steps for each coil. After the first part, we rotated the coil holder 180 degrees to wind the cancellation coil in the opposite direction. After winding, we soldered the ends of the wire to a coaxial cable ("coax"). The coax enables some protection from external interfering fields, but to bolster this protection we use a third braided copper shell around the coil (not connected to either line) which then is connected to the copper tube as well as our [star ground](Grounding). The ends and the soldered parts are also epoxied to the holder acting as a strain relief. 

## Gradiometer Design and Discussion

As mentioned, there are many different designs for "gradiometers", but first it is worth defining what a "gradiometer" is and why it is called that. As the name implies, the gradiometer meters a gradient, specifically the magnetic gradient/differential induced due to particles disrupting the otherwise homogeneous drive field. Now, this principle can be manifested in many forms--below are three illustrations of designs that have been used. 

First, looking at the top gradiometer example design below, the one used on this system, the large Tx coil creates a field around both Rx coil A and B (in blue), coils A and B are identically wound in opposite directions, therefore the voltage induced due to the drive field (H) cancel each other out. When particles are moved within coil A (or B) the flux density increases locally as seen in the equation:

     B = mu0*(H+M)

Where H is the external homogeneous magnetic field and M is the magnetization. Thus in the coil with particles, the "M" contribution is proportional to the signal/voltage induced because:
     
     emf(volts)  = -N*dB/dt 

In coil A (with particles) the induced voltage is -N*mu0*(dH/dt+dM/dt) whereas coil B is +N*mu0(dH/dT) with the sign change due to opposite handedness of the winding. The summation is therefore -N*mu0*(dM/dt) in an ideal world. Yet, in reality the signal is closer to  -N*mu0*(dM/dt+ K*dH/dt) with K being a constant less than 1 which describes the "feedthrough", in our case it was measured at -71dB. 

In each design, the functional principle is the same, with the goal to be to minimize K.

<img src="Figures_For_Wiki/Electrical/Gradiometer-A.png">

<img src="Figures_For_Wiki/Electrical/Gradiometer-B.png">

<img src="Figures_For_Wiki/Electrical/Gradiometer-C.png">

In these designs, there are pros and cons associated with each. Here are my personal thoughts on each of these selected designs and why we elected for the top one (design A)

*A:*
     Pros: Simple to implement, easy to adjust mechanically, robust design
     Cons: Low efficiency because the sensitive regions (coils A/B) are near the edges of the drive/ bias field they need to be longer to create the required fields within the Rx coils (i.e. the drive/bias field is strongest in the center of the coil, yet there is no recieve coil there so that energy is wasted.

*B:*
     Pros: More efficient because the strongest field (bias/drive) is at the center where the Rx coil with particles are.
     Cons: A bit more mechanically complex to adjust and implement-- despite this, other groups have had success and high feedthrough attenuation

*C:* 
     Pros: very simple Rx coil and it can probably have a very narrow diameter allowing for a more narrow Tx coil which would then improve efficiency by limiting edge effects. It also allows for the possibility to electrically tune the gradiometer by differentially powering the two drive coils (though I haven't seen this implemented in literature yet). 
     Cons: There may be destructive interference of the Tx coils lowering efficiency depending on the exact geometry.


All in all, we went with design A because of its reliable and simple nature. Design B would be another great candidate for this project which we may use on future iterations given its high efficiency. 



