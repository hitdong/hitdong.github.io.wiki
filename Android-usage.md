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
