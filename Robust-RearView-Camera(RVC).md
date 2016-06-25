## Why Robust Rear View Camera(RVC)
NHTSA’s final rule on Rear Visibility, released in 2014, requires car makers for the U.S. to have a video display of the rear view from the car, when put into reverse, for all cars made after 5/1/2018.   
This final rule also indicates certain timing requirements and implies a certain level of stability & robustness that car makers are eager to meet.  
This can fit in nicely for cars that will have Infotainment systems anyway.  
 
## older solution 
Previously, the solutions for the RVC feature in an Infotainment (IVI) system were:  
A) RVC function is handled as part of the OS on the main processor  (Note: this may not be a very robust solution), or  
B) a hypervisor was used to handle RVC separately (but this is still running on the main processor, and this option is expensive for overall SW & system development), or  
C) another chip outside the SoC was added for ensuring a robust RVC function  (Note: this adds a lot to a customer’s BOM cost and extra complication to the layout/routing and congestion on the PCB)  

