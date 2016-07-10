## Appnote write plan for 2016
### 1. VIP driver support and debug
logic: how to use, how to implement, and frequent issue debug.
1. video capture typical application block diagram
* analog camera  
* cvbs + video decoder + VIP port + display  
* video decoder driver 
* VIP block diagram 
* VIP port configuration  
* implement in VIP driver 
how tvp5158 works in kernel
how vip setting works in kernel
* test capture, vpe and display    
* Common debug issue  
1. source width and height is '0'  
2. source width and height is not '0' and did not match input width/height from video decoder  
*digital camera
 
## eMMC boot support 
1. DFU for eMMC only  
boot dra7xx from eMMC without uart and sd card.
2. eMMC boot sequence
partition type select: MBR/GPT
How to put MLO FAT32 or RAW?

## Robust RVC  
feature
software partition: what MLO do, what M4 do?
How to customize for customer?

 
