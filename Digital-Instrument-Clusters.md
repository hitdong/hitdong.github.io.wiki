## Why Digital Instrument Clusters
Digital Instrument clusters are poised to supersede analog clusters in next-generation Vehicles. Why are automakers adopting them? Here are some of the reasons:  
    &emsp;&emsp; 1. Reusable: With digital cluster, automaker can deploy the exact same hardware across multiple vehicle lines simply by reskining graphics.  
    &emsp;&emsp;2. Dynamic: A digital cluster can dynamically change what information is displayed as the car shifts from one drive mode to another: off-road, performance, highway, and so on.  
    &emsp;&emsp;3. Simple: Digital clusters can help reduce driver distraction by displaying only the information that the driver currently requires.  
    &emsp;&emsp;4. Scalable: Automakers can pack more functionality into a digital cluster by chaning the software only; They don't have to incur the cost of machining or adding new physical components.  
    &emsp;&emsp;5. Attractive: A digital instrumnet cluster can enhance the appeal of a vehicle with eye-catching graphics and features.  
In addition to these benefits, the costs of large LCD panel and the CPUs needed to drive them are dropping, making digital instrument clusters an increasingly affordable alternative.   
## Analog Clusters have
To appreciate both the benifits and the challenges of digital instrument clusters, we first need to examine what they have evolved from: analog cluster. A typical analog cluster includes the following components:  
  &emsp;&emsp; 1. Stepper motors: Long gone are the days when a speedometer cable reached from the engine to directly transmit the speed; modern gauges use a stepper motor to control the needles, one for each needle. The CPU sends pulses to the motors to set the needles appropriately.   
  &emsp;&emsp; 2. Processor(CPU): An analog cluster typically use an 8- or 16-bit CPU that has the onboard analog-to-digital converts,  general-purpose I/O(GPIO) pins, and other peripherals. Because the CPU needs only enough horsepower to read the CAN bus for speedometer updates and to drive the stepper motors, most designs uses a lower-cost CPU.  
  &emsp;&emsp; 3. Analog-to-digital convert(ADCs): These measure fuel level, battery charge,  and other information by directly sampling the voltage level. They can also detect failure conditions(for instanct, voltage drop on a backup battery) and detect when a single wire carries multiple signals(for instance, a resistive ladder on a steering wheel buttton). The ADCs may reside on the system-on-chip or on a discrete chip.  
  &emsp;&emsp; 4. LED/LCD drivers: An analog cluster has a large number of indicator lights, including seat belt, turn signals, low fuels, low battery, low oil pressure, and service engine. The CPU or another module may drive some of these indicators directly, but in most cases, the CPU intercepts a CAN message and sends a signal through a GPIO to turn the indicator on or off. Some clusters use a segment display for the speedometer or the odometer/trip meter.  
    &emsp;&emsp;5. CAN bus interface: The cluster gets most of the information that it displays from the CAN bus. To minimize costs, most designs use a CPU that has the CAN interface built in.  
The software behind a analog clusters is fairly simple. It doesn't need an operating system(OS), since all tasks can execute within a fixed duration in a small, tight loop. To develop the software, engineers need traditional embedded skills: setting and reading bits for GPIOs, debouncing switches, reading ADC, receiving and sending CAN message, and performing other direct-to-hardware tasks. 
## Digital Clusters are the future
### RTOS required 
### Graphics 
### GUI tools
### safety Critical Software
### Security

