# Overview

The DC bias coil is really the keystone component of the magnetometry mode. It enables us to characterize the particles' magnetization response up to much higher amplitudes (+/- ~25mT, but this value varies depending on heating limits and duration). The reason it enables this flexibility is that we utilize the context of the coil (high amplitude, low frequency, and high acceptable noise limits) to employ components that would be unacceptable to use for the drive coil. To mitigate heat build-up between layers, we include air-gaps every two layers. 

## Design

For the design, there are a few primary desisions which must be made, among these are the diameter of the wire, length of the coil, turn count, and location of the coil. 

### Wire diameter

This point is discussed in every coil design so as to not belabor the discussion from the parent page on [the overall MPS system design](MPS-design), I'll leave it at thinner wire is more resistive, but higher turn density. In thermally limited cases, the resistance (and thus power density) is the driving factor. In this case, we are limited by the amplifier's limit at ~5A so turn density wins out and we go with a thinner, 20AWG (0.81mm) wire. A more generalized disucssion is in the turn count section, though. 

### The length of the coil

The length of the coil is somewhat pre-determined by the Rx coil geometry, which in turn is loosely determined by the sample (3mm bulb). The reason in that for a solenoid of finite length (i.e. it is real) there are going to be "edge effects", this is when the homogeneity of the field at the core of the solenoid breaks apart and starts wrapping around to the other pole and thus lowers the magnitude of flux density when compared to the center. A fascinating technical note discussing the topic written in 1960 by NASA is [linked here](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19980227402.pdf). For the purposes of this design, the coil should extend about one radius' length beyond the edge of the Rx coil to minimize edge effects.

### Turn count, N

Before getting into the design discussion it is worth noting that turn *count* is perhaps not the right variable to optimize rather it is the turn *density* that is the number of turns per axial distance along the solenoid. But as discussed before, that has been already determined so they are one and the same.
With that out of the way, the turn count is inseparably coupled to the wire diameter, and for all intents and purposes needs to be determined together. To do this we wrote a MATLAB script which given a current limit and length determined the "ideal" wire.
What the script does is first calculates the length of wire needed to math the 3.3 Ohms which the amplifier specifies is the max-power load in the datasheet, and from there the script determines the number of turns for that length of wire, discretizes that into pairs of layers, calculates the field from a given layer, and then repeats the process for multiple wire thicknesses. By knowing the approximate cost of wire (based on ~15 USD per pound) we can also approximate the cost of the DC biasing coil. Below is a set of figures from this script. 


## Fabrication

## Thermal considerations