## Why we need SPL
* Unlike NOR flash, many boot sources are not directly memory mapped and can not read directly by the CPU for code execution.   
* On-chip ROM or other mechanism loads a binary into an SRAM.  
  - This SRAM is often very small, sometimes 64 KiB or less.    
  - The ROM can't load us into main system RAM yet, since initialization is too complex and must be handled by U-Boot.

## How SPL working 
## What SPL can do 
1. Basic ARM initialization    
2. UART console initialization  
3. Clocks and DPLL locking (minimal)  
4. SDRAM initialization  
5. Mux (minimal)  
6. BootDevice initialization(based on where we are booting from eMMC/SD/QSPI)
7. Bootloading real u-boot from the BootDevice and passing control to it. 


