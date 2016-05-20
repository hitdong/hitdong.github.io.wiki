## Video playback in android     
Following works on Android ICS (4.0.3) version     
`am start -n  com.android.gallery3d/.app.MovieActivity -d <URI>` 
      
For example, following command plays clip in /data/local/tests/ directory.    
    `am start -n  com.android.gallery3d/.app.MovieActivity -d file:////data//local//tests//big_buck_bunny_1080p_H264_AAC_25fps_7200K_short.MP4`

#Enable ethernet in Android 
1) Push the attached file to EVM using instructions below  
`adb root`  
`adb remount`      
`adb push ipconfig.txt /data/misc/ethernet/ `     
`adb shell chown system.system /data/misc/ethernet/ipconfig.txt `   
`adb shell sync `   
 
2) Restart the board with Ethernet connected to port (trial and error to find out which port works)
  (You can check using browser)

#Flash the u-boot and SPL into the QSPI and reboot.  
`sudo ./fastboot oem spi`
`sudo ./fastboot flash xloader <path to built MLO>`
`sudo ./fastboot flash bootloader <path to built u-boot.img>`
`sudo ./fastboot reboot`
#Enter fastboot on the device and flash IPU1 binary, zImage and dtb into eMMC and reboot.  
`sudo ./fastboot flash ipu <mydroid>/hardware/ti/ipc/dra7-ipu1-fw.xem4`
`sudo ./fastboot flash environment <path to built dra7-evm.dtb>`
`sudo ./fastboot flash zImage <path to built zImage>`
`sudo ./fastboot reboot`