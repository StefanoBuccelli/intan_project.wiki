# Window discriminator model on Simulink
This model [window_discriminator_3](https://github.com/StefanoBuccelli/intan_project/blob/master/debugging/simulink/window_discriminator_3.slx) was created to better understand the window discriminator algorithm implemented in Verilog.

### This is the model
![alt text](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/Window_discriminator_simulink.png)

### This is the logic before the state machine
![alt text](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/Logic_before_fsm.png)

### This is the state machine, implemented with stateflow
![alt text](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/FSM_stateflow_window_discriminator.png)

### This is the output of the model
![alt text](https://github.com/StefanoBuccelli/intan_project/blob/master/doc/Images/results_window_simulink.png)

On the left the spikes detected and aligned. On the right the Simulink scope with all the main parameters useful to understand if the algorithm was well designed.