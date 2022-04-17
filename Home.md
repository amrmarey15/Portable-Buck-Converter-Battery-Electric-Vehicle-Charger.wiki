# Portable Buck Converter Battery Electric Vehicle Charger  
## This Wiki contains documentation for the design of our portable buck battery electric vehicle (EV) charger.
This project was done for the [MathWorks Excellence in Innovation](https://github.com/mathworks/MathWorks-Excellence-in-Innovation) program, specifically for Project 216 ([Portable Charging System for Electric Vehicles](https://github.com/mathworks/MathWorks-Excellence-in-Innovation/tree/main/projects/Portable%20Charging%20System%20for%20Electric%20Vehicles)). We wish to thank MathWorks for motivating this project and we highly recommend that you check their Excellence in Innovation program for new and creative projects that are very applicable to industry. It was an honor participating in the program and we encourage others to enter as well.

## Problem Statement:
As the world moves away from internal combustion engine powered vehicles due to the threat of climate change, EVs are becoming more and more common on the roads. This novel technology presents a number of challenges that will necessitate the development of novel engineering solutions to overcome. For example, it is possible that the battery of an EV runs out of charge before arriving to the nearest charging station. Instead of towing the EV to the nearest charging station, which is expensive and time-consuming, we might design a portable battery pack that can be carried in the trunk of the EV such it now has a little bit more charge to carry itself to the nearest charging station for a full recharge. As such, we have designed a portable buck converter battery EV charger (referred to onwards as the BCEVC). The objectives of the BCEVC is to allow for quick and convenient BEV (battery EV) portable recharging in the case of emergencies.

## BCEVC Design:

### Charging circuit parameters and BEV parameters
The BCEVC utilizes the classical buck DC-DC converter for its power electronics charging circuit, which is presented in the figure below. To learn more about buck converter design, please see [1] or visit [this link.](https://www.ti.com/lit/an/slva477b/slva477b.pdf?ts=1650099333582&ref_url=https%253A%252F%252Fwww.google.com%252F). 

To summarize briefly, the there is a strong trade-off between the magnitude of the input voltage and the cost and physical size of the external battery. While having a higher input voltage would allow for faster charging, it would make the external charger less portable (hence defeating the purpose) and more expensive. Furthermore, higher input voltages means higher voltage stress on the semiconductor devices used in the buck circuit. As such, the input voltage is taken to be 500V. STMicroelectronics has developed a series of MOSFETs capable of handling such high voltage stress. Check out this [presentation done by them.](https://www.st.com/content/dam/pcim-2020/presentations/stmicroelectronics-pcim2020-sic-power-modules-for-your-electric-vehicle-designs.pdf)

The values of the capacitance (C) and inductance (L) control the voltage and current ripples of the BEV respectively. As such, reasonable values for C and L are: C = 1 mF and L = 750 μH. These values will allow for low ripples while being economically sustainable and of reasonable size. 

Next is to figure out the model of BEV voltage. The battery of the EV modeled in this project is modeled after the Tesla Model S battery. The Tesla Model S consists of 16 modules in series, where each module consists of 74 submodules in parallel, and each submodule consists of 6 [Panasonic NCR18650B](https://eu.nkon.nl/panasonic-ncr18650b-made-in-japan.html) battery cells. As seen from the data sheet of the Panasonic NCR18650B battery cell, each cell has a nominal voltage of 3.6V and the rated capacity is 3.250Ah. As such it can be shown that the nominal voltage of the Tesla Model S battery consists of ___ and its capacity is ____. 

### Control 
The current flowing to the BEV is controlled through PID control of the inductor current. The reference current for the BEV is set to 50A in the model, however this value maybe increased or decreased depending on application. The parameters for the PID were found from the Frequency Response Based PID Tuner from the Simulink Control Design toolbox. The optimal parameters were found to be approximately Kp = 0.007, Ki = 10.5, Kd = 0. The measurement delay block at the feedback of the inductor current serves the purpose of avoiding an [algebraic loop](https://www.mathworks.com/help/simulink/ug/algebraic-loops.html), which would slow down simulation speed drastically.

### Thermal Modelling:

### Battery Management System:
In order

## BCEVC Models:
We have created three separate models on Simulink for the BCEVC. Each model is stored in a separate Simulink file for clarity and each model has its own advantages and disadvantages. The first model (foun) is the 


## References
[1] -  
