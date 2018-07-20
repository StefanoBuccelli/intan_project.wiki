# Custom HP filter 
The module cust_HP_filter reproduces the original HPF filter which is applied on the analog outputs. 

## HP filter pipeline
The module is based on a pipeline like this:
![](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/pipeline_cust_HP_filter.PNG)
The purpose of this pipeline is to increase the throughput of the module. 

## HP filter test bench
A test bench is also associated to this module.
It reads data from a txt file (raw_data_bin.txt) which contains 6.67seconds (@30kHz, i.e. 200001 samples) of activity. The output of the test (i.e. the output of the filter) is saved in a different txt file (output.txt). Both the txt files have the same format: 16bits, in binary notation; this is the same format that the FPGA faces.

# Simulation when no filter is applied
![](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/HP_filter_tb_no_filter.PNG)
the output is equal to the input just with a delay of 3 clock cycles.

# Simulation when a one-pole HP filter @300Hz is applied
![](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/HP_filter_tb_filter_300.PNG)
output values are different now.

# Comparison between original and filtered data
![](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/HP_filter_tb_filter_300_signals.PNG)

Using this [matlab code](https://github.com/StefanoBuccelli/intan_project/blob/master/debugging/Matlab/Cust_HP_filter_tb/check_cust_HP_filter_tb.m) we were able to save the input file that is taken by the test bench, load the output file and plot it.

# comparison between power spectrum of different signal
![](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/power%20spectrum%20comparison_correct.PNG)

Raw data has an high power on low frequency (<300Hz). The output of the cust_HP_filter module, the offline one-pole HP filter and the saved analog output look very similar in terms of attenuation at low frequency. 




