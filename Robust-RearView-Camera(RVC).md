## Why Robust Rear View Camera(RVC)
NHTSA’s final rule on Rear Visibility, released in 2014, requires car makers for the U.S. to have a video display of the rear view from the car, when put into reverse, for all cars made after 5/1/2018.   
This final rule also indicates certain timing requirements and implies a certain level of stability & robustness that car makers are eager to meet.  
This can fit in nicely for cars that will have Infotainment systems anyway.  
 
## older solution 
Previously, the solutions for the RVC feature in an Infotainment (IVI) system were:  
A) RVC function is handled as part of the OS on the main processor  (Note: this may not be a very robust solution), or  
B) a hypervisor was used to handle RVC separately (but this is still running on the main processor, and this option is expensive for overall SW & system development), or  
C) another chip outside the SoC was added for ensuring a robust RVC function  (Note: this adds a lot to a customer’s BOM cost and extra complication to the layout/routing and congestion on the PCB)  
## solution summary
The solution in our invention implements RVC in a separate subsystem (on same SoC) with added fault-tolerant features that allow the RVC to function even after the main processor has crashed (it handles other robustness issues as well)  
Basic parts of the solution:  
* **Independent processor core** (RVC-SS) on the same SoC to handle RVC function that has a lower complexity (and lower   failure rate)    
* RVC-SS can be **booted in parallel** to the HLOS on the main processor  
* RVC-SS runs **initial diag’s**. to ensure the SoC is up & ready for RVC  
* RVC-SS **initializes & monitors all necessary peripherals**, and gets RVC frames to display sub-system (DSS) quickly after power-ON  
* RVC-SS initiates **freeze-frame detection** feature for the incoming camera frames and likewise for the final display output  
* RVC-SS implements **register & VSYNC monitoring** functions that check for the health of key SoC peripherals (camera interface, DSS, etc.)   


