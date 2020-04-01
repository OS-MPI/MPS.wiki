# Data Acquisition (DAQ) Board Selection

As one of the most costly items in the system, there is clearly a strong incentive to know what the minimum operational requirements are. This page may be a starting point for the decision of which data acquisition board to utilize, but the application will drive the final choice. 

There are two primary hardware considerations: sampling rate and ADC resolution. The sampling rate defines how rapidly the computer can record a discrete signal point, and the ADC resolution determines how precise those individual points are. If you want to read more on these topics there are numerous resources online [such as this](https://www.allaboutcircuits.com/technical-articles/understanding-analog-to-digital-converters-deciphering-resolution-and-sampl/), but to keep this discussion directed at the MPS system, below are two figures showing what happens to some simulated relaxometry data when it is artificially down-sampled and its digital resolution is lowered.
 
<img src="Figures_For_Wiki/Simulations/Electrical/Relax_Digitized_AllThree.PNG">

<img src="Figures_For_Wiki/Simulations/Electrical/Relax_Digitized_AllThree_Freq.PNG">

In the top figure, you can see that when the ADC resolution is reduced to 14 bit, there is a slight decrease in fidelity which becomes quite profound at 12 bit. In this demonstration even when the data are reduced to 12 bit resolution, it is still is usable for this purpose, BUT this is the best case scenario as I ensured that the full dynamic range of the bits are used. If for instance instead of using +/- 1V range (in this case would represent the full range), you use a slightly more diluted sample and your signal is only from +/- 100mV, you have essentially "wasted" the three most significant bits and the 16bit DAQ is now effectively 13bits. On the other hand, you can also "gain" bits of resolution by oversampling and then averaging. Take a string of binary numbers: [0 1 1 0 1 1 1 0 1 0], now we can say that the mean value is 0.6 in the time that these were acquired, but now instead of 10 data points we have 1, so our sampling rate has been decreased by a factor of 10, but our resolution has increased. This is often called "oversampling and averaging", see [this article](https://www.cypress.com/file/236481/download) for a more quantitative discussion.

In the second figure we look at the impact of sampling rate. Like ADC resolution, even when you get close to the limit ("Nyquist rate") the code can still made reasonably good interpretations of the data in relaxometry and magnetometry mode, but you become very susceptible to errors, especially phase drift. Anecdotally, when very sampling rate limited, I have found some (though very limited) benefit in interpolating the data by a factor of two. Past this, there is not much you can do to recover signal that was never acquired. Further, in spectroscopy mode, the wide bandwidth is essential to see the higher order harmonics of excited SPIONs. 

## Commercial options

* We have used two DAQs for this project: On the cheaper end, the NI USB-6211 from National Instruments has a 16 bit 250kS/s (kiloSamples per second) ADC and two analog inputs which share that ADC. So, in practice you can use two analog inputs each at 125kS/s and 16bits still. This seems to work fine for magnetometry mode. We collected plenty of good data with this setup, and futher it costs only $1000 new. It has enough digital channels to control periperals as well, which is important.

* The other DAQ which has been excellent is the NI-USB-6363 which has 2MS/s and 16 bit ADC resolution. This should have all the capacity necessary for research projects that the MPS is designed for. Though this device costs ~$2500. The benefit of both of these devices is that they interface with MATLAB and LabVIEW very well.

* There are also options outside of National Instruments. For instance, [the Red Pitaya](https://www.redpitaya.com/) is an open-source device that has recievec sigificant positive press due to its high sampling rate (125MS/s) at 14 bits of resolution, and low cost (~$300-800) depending on if you are in academia and which version you get. It also works with MATLAB and LabVIEW, though I have never tried operating the MPS system with this (yet). 

