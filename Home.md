![][Logo_Small] 

# Intan Modifications #

This repository includes:  
* C++/Qt code for the modified RhythmStim [software interface](GUI) to the [OpalKelly XEM 6000 series FPGA](https://www.opalkelly.com/products/xem6010/ "Opal Kelly") used to run the serial parallel interface (SPI) to the [Intan](http://www.intantech.com/) analog-to-digital converter (ADC) integrated circuit.
* [Verilog code](Hardware) for modifying FPGA hardware communication and updates from the OpalKelly USB interface, as well as implementing new state machine and filtering logic for improved artifact rejection and use of LFP for adaptive neuromodulation.
* [Debugging](debugging) sub-folder with some Matlab/Simulink code and a little bit of sample data for characterizing performance and the new filter and state machine performance.
* A sub-folder with [documentation](doc) from [Intan](http://www.intantech.com/downloads.html  "Intan Downloads") for convenience.

## Table of Contents ##

* [Motivation](#motivation)  
* [Goals](#goals)  
* [Examples](#examples)
	* [Filters](#filter-updates)
	* [Window Discriminator](#window-discriminator)
	* [FPGA Signal Routing](#fpga-signal-routing)
* [Significance](#significance)






### Examples ###

Examples of substantial modifications


### Significance ###

The end-goal is to make a user interface which can easily be reconfigured to work with a greater number of data streams, and with different combinations of online functionality.

Closed-loop neuromodulation strategies have, in recent years (as of writing this in 2018), become a widespread approach for a variety of neurorehabilitation and therapeutic strategies. It is important to not only be able to use event-detection algorithms, in near-real-time, for spiking events, but also for broader population measures such as the LFP (which is in the low-frequency component of the extracellular field data). It is not inconceivable that the combination of detected LFP events as well as detected spiking events could prove useful as a biomarker of critical periods for introducing stimulation to the system. Therefore, the improvements to the existing Intan interface architecture provided by this collaboration will hopefully be of use to others such as ourselves, who endeavor to improve the field of adaptive neuromodulation through technological advancement.

[Logo_Small]: https://github.com/StefanoBuccelli/intan_project/blob/KUMC/doc/Images/Logo_Small.png "Intan Modifications"