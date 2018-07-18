# Custom HP filter 
The module cust_HP_filter reproduces the original HPF filter which is applied on the analog outputs. 

## HP filter pipeline
The module is based on a pipeline like this:
![](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/pipeline_cust_HP_filter.PNG)



## HP filter test bench
A test bench is also associated to this module.
It reads data from a txt file (raw_data_bin.txt) which contains 6.67seconds (@30kHz, i.e. 200001 samples) of activity. The output of the test (i.e. the output of the filter) is saved in a different txt file (output.txt). Both the txt files have the same format: 16bits, in binary notation; this is the same format that the FPGA faces.

Data from the txt file can be retrieved in matlab and compared to the original data.

This is an example of the comparison when the coefficient is:


