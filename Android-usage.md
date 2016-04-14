## Video playback in android     
Following works on Android ICS (4.0.3) version     
`am start -n  com.android.gallery3d/.app.MovieActivity -d <URI>` 
      
For example, following command plays clip in /data/local/tests/ directory.    
    `am start -n  com.android.gallery3d/.app.MovieActivity -d file:////data//local//tests//big_buck_bunny_1080p_H264_AAC_25fps_7200K_short.MP4`
