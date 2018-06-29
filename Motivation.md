### Motivation ###

This was all started by trying to create a better method to conduct real-time, neural-activity-dependent stimulation.
Because the stimulus artifact causes saturation of the hardware amplifiers, often a simple thresholding method
is insufficient for the detection of events of interest in neurophysiological recordings (such as spikes). 
A finite state machine (FSM), similar to the one detailed in [Azin, Guggenmos et. al. (2011)](https://ieeexplore.ieee.org/document/5723023/ "A Battery-Powered Activity-Dependent Intracortical Microstimulation IC for Brain-Machine-Brain Interface"),
was rudimentarily implemented in the existing FPGA interface to the Intan amplifier chips, by cobbling together
a modified set of threshold detectors from the existing DAC threshold detection machinery provided in the original
Intan Stimulation Controller FPGA interface. 

It has so far been determined that this FSM outperforms pure threshold detection (in terms of rejecting false-positive
spiking events), and does not have a significant overall degradation on the performance of the Intan stimulation system.

Therefore, the current status is in modularizing this new FSM which will be used for detecting neural events of interest,
as well as in simplifying the main SPI FSM code. 

The currently most-pressing concern is to de-couple the FSM from the existing DAC machinery, and isolate it as its own
module within the Verilog code. This will allow (in conjunction with modifications to the software UI), the simultaneous
activation of multiple independent "neural event" discriminators- both in highpass filtered data and lowpass filtered data.
