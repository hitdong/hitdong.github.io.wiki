## Why we need SPL
* Unlike NOR flash, many boot sources are not directly memory mapped and can not read directly by the CPU for code execution.   
* On-chip ROM or other mechanism loads a binary into an SRAM.  
  - This SRAM is often very small, sometimes 64 KiB or less.    
  - The ROM can't load us into main system RAM yet, since initialization is too complex and must be handled by U-Boot.

## How SPL working
There is a new directory TOPDIR/spl which contains only a Makefile.
The object files are built separately for SPL and placed in this directory.
The final binaries which are generated are u-boot-spl, u-boot-spl.bin and
u-boot-spl.map.


During the SPL build a variable named CONFIG_SPL_BUILD is exported
in the make environment and also appended to CPPFLAGS with -DCONFIG_SPL_BUILD.
Source files can therefore be compiled for SPL with different settings.
ARM-based boards have previously used the option CONFIG_PRELOADER for it.  
For example:  
`ifeq ($(CONFIG_SPL_BUILD),y)`   
`COBJS-y += board_spl.o`  
`else`  
`COBJS-y += board.o`  
`endif`  
`COBJS-$(CONFIG_SPL_BUILD) += foo.o`  
`#ifdef CONFIG_SPL_BUILD`  
`foo();`  
`#endif`  

## What SPL can do 
1. Basic ARM initialization    
2. UART console initialization  
3. Clocks and DPLL locking (minimal)  
4. SDRAM initialization  
5. Mux (minimal)  
6. BootDevice initialization(based on where we are booting from eMMC/SD/QSPI)
7. Bootloading real u-boot from the BootDevice and passing control to it. 

