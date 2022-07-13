# Portable Buck Converter Battery Electric Vehicle Charger  
## This Wiki contains documentation for the design of our portable buck battery electric vehicle (EV) charger.
This project was done for the [MathWorks Excellence in Innovation](https://github.com/mathworks/MathWorks-Excellence-in-Innovation) program, specifically for Project 216 ([Portable Charging System for Electric Vehicles](https://github.com/mathworks/MathWorks-Excellence-in-Innovation/tree/main/projects/Portable%20Charging%20System%20for%20Electric%20Vehicles)). We wish to thank MathWorks for motivating this project and we highly recommend that you check their Excellence in Innovation program for new and creative projects that are very applicable to industry. We also wish to thank MathWorks Senior Research Scientist Roberto G. Valenti ([GitHub](https://github.com/robertogl)) It was an honor participating in the program and we encourage others to enter as well. Please check out our [YouTube video](https://www.youtube.com/watch?v=Y8a-tFFdz80) for further explanation.


## Problem Statement:
As the world moves away from internal combustion engine powered vehicles due to the threat of climate change, EVs are becoming more and more common on the roads. This novel technology presents a number of challenges that will necessitate the development of novel engineering solutions to overcome. For example, it is possible that the battery of an EV runs out of charge before arriving to the nearest charging station. Instead of towing the EV to the nearest charging station, which is expensive and time-consuming, we might design a portable battery pack that can be carried in the trunk of the EV such it now has a little bit more charge to carry itself to the nearest charging station for a full recharge. As such, we have designed a portable buck converter battery EV charger (referred to onwards as the BCEVC). The objectives of the BCEVC is to allow for quick and convenient BEV (battery EV) portable recharging in the case of emergencies.

## BCEVC Design:
This section describes the electrical and thermal characteristics of the BCEVC. The control and the battery management system is discussed here. There are further details for each section provided in each of the Simulink files. 
### Charging circuit parameters and BEV parameters
The BCEVC utilizes the classical buck DC-DC converter as its power electronics charging circuit, which is presented in Fig. 1. To learn more about buck converter design, please see [this link.](https://www.ti.com/lit/an/slva477b/slva477b.pdf?ts=1650099333582&ref_url=https%253A%252F%252Fwww.google.com%252F). 

To summarize briefly, the there is a strong trade-off between the magnitude of the input voltage and the cost and physical size of the external battery. While having a higher input voltage would allow for faster charging, it would make the external charger less portable (hence defeating the purpose) and more expensive. Furthermore, higher input voltages means higher voltage stress on the semiconductor devices used in the buck circuit. As such, the input voltage is taken to be 500V. STMicroelectronics has developed a series of MOSFETs capable of handling such high voltage stress. Check out this [presentation done by them.](https://www.st.com/content/dam/pcim-2020/presentations/stmicroelectronics-pcim2020-sic-power-modules-for-your-electric-vehicle-designs.pdf)

The values of the capacitance (C) and inductance (L) control the voltage and current ripples of the BEV respectively. As such, reasonable values for C and L are: C = 1 mF and L = 750 μH. These values will allow for low ripples while being economically sustainable and of reasonable size. 

Next is to figure out the model of BEV voltage. The battery of the EV modeled in this project is modeled after the Tesla Model S battery. The Tesla Model S consists of 16 modules in series, where each module consists of 74 submodules in parallel, and each submodule consists of 6 [Panasonic NCR18650B](https://eu.nkon.nl/panasonic-ncr18650b-made-in-japan.html) battery cells. As seen from the data sheet of the Panasonic NCR18650B battery cell, each cell has a nominal voltage of 3.6V and the rated capacity is 3.250Ah. As such it can be shown that the nominal voltage of the Tesla Model S battery consists of 346V and its capacity is 345Ah. 

### Control 
The current flowing to the BEV is controlled through PID control of the inductor current. The reference current for the BEV is set to 50A in the model, however this value maybe increased or decreased depending on application. The parameters for the PID were found from the Frequency Response Based PID Tuner from the Simulink Control Design toolbox. The optimal parameters were found to be approximately Kp = 0.007, Ki = 10.5, Kd = 0. The measurement delay block at the feedback of the inductor current serves the purpose of avoiding an [algebraic loop](https://www.mathworks.com/help/simulink/ug/algebraic-loops.html), which would slow down simulation speed drastically.

### Thermal Modelling:
The diode and MOSFET were selected as having the most significant heat dissipation. Both components are thermally modeled, though the models do not interact as the diode is only modeled to confirm that it’s thermal output is negligible compared to the MOSFET. The Heat dissipation of the MOSFET averages to approximately 300W.

### Battery Management System:
The battery management system (BMS) in any EV is needed to estimate the state of charge (SoC) of the EV battery. As such, the BMS modeled here applies the [Coulomb counting technique](https://www.youtube.com/watch?v=0v4IWgx83RA). There are some disadvantages from this technique as it does not consider temperature effects, battery degrading. Furthermore, one needs to know the initial value for the SoC, which is often not provided. However, this simple model allows for a faster simulation speed. This is more important at this moment as we are more focused on the electrical and control aspects of the design.

## BCEVC Models:
We have created three separate models on Simulink for the BCEVC. Each model is stored in a separate Simulink file for clarity and each model has its own advantages and disadvantages. Model I is found in the BCEVC_Model_I.slx file. Model II is found in the BCEVC_Model_II.slx file. Model III is found in the BCEVC_Model_III.slx file.

### Model I:
Model I utilizes the [Simscape Electrical Specialized Power Systems (SESPS)](https://www.mathworks.com/help/physmod/sps/specialized-power-systems.html?s_tid=CRUX_lftnav) platform on Simulink to model the electrical behavior of buck converter power electronics charging circuit. While this model provides fast simulation speed, it does not include details on the other aspects such thermal analysis and the battery management system. 

### Model II:
Model II seeks to remove the limitations of Model I. It abandons the SESPS platform for classical [Simscape](https://www.mathworks.com/products/simscape.html#:~:text=Simscape%E2%84%A2%20enables%20you%20to,diagrams%20and%20other%20modeling%20paradigms.), which allows for the modelling of multi-domain systems. This can provide a more advanced model that generates more detailed insight. However, the modelling speed is much slower. Model II provides thermal modelling and BMS modelling as well. However, it treats the EV battery as one large cell.

### Model III:
Model III is identical to Model II. However, the EV battery is modeled with the same cell architecture as the Tesla Model S battery. This model is very slow to run.

## Discussion and Contact Information:
If anyone has any comments/questions on the models. Please check out the Discussions section and put your comment/question there so everyone can benefit.

If anyone wants to collaborate on any future project, see our contact information below.

Amr Marey:
Email: amarey@ualberta.ca
LinkedIn: https://www.linkedin.com/in/amrmarey22/

Ahsan Elahi: 
Email: aelahi@ualberta.ca
LinkedIn: https://www.linkedin.com/in/ahsan-elahi-757b1414a/


