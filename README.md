Dune HD Smart D1 Media Player
=============================
- http://192.168.5.23/cgi-bin/do?cmd=start_file_playback&media_url=storage_name://MULTIBOOT_1e00_3a66/silang/1.mp4
- http://192.168.5.23/cgi-bin/plugins/remote-control/do?cmd=ls&folder_url=/MULTIBOOT_1e00_3a66
- Local M3U playlist
  - http://192.168.5.23/cgi-bin/do?cmd=start_playlist_playback&media_url=storage_name://MULTIBOOT_1e00_3a66/testing/213.m3u&start_index=0
    - ```
      #EXTM3U
      #EXTINF:-1,1.mp4
      ./1.mp4
      #EXTINF:-1,2.mp4
      ./2.mp4
      ```
- IPTV
  - http://192.168.5.23/cgi-bin/do?cmd=start_playlist_playback&media_url=http://85.237.89.70:9590/uk-s/Discovery-Channel/index.m3u8
  - http://192.168.5.23/cgi-bin/do?cmd=start_playlist_playback&media_url=http://15.204.246.24:8080/NatGeoHD/index.m3u8
  - https://github.com/akiralereal/iptv
- IR
  - Power: http://192.168.5.23/cgi-bin/do?cmd=ir_code&ir_code=BC43BF00
  - OK: http://192.168.5.23/cgi-bin/do?cmd=ir_code&ir_code=FB04BF00
- `ffmpeg -i "${file}" -vf "scale='min(1920,iw)':'min(1080,ih)':force_original_aspect_ratio=decrease,format=yuv420p" -c:v libx264 -profile:v high -level:v 4.1 -crf 20 -preset medium -c:a aac -b:a 256k -movflags +faststart  "${FILE_NAME_WITHOUT_EXTENSION}-converted.mp4"`
- https://dune-hd.com/firmware/mobile_apps/
- https://dune-hd.com/support/ip_control/dune_ip_control_overview.txt
- https://dune-hd.com/support/ip_control/dune_ip_control_overview.txt
- https://dune-hd.com/firmware/
- https://dune-hd.com/firmware/mobile_apps/
- https://dune-hd.com/dunecontrol/
- https://dune-hd.com/firmware/ip_control/remote_control_plugin_http_api.txt
- https://dune-hd.com/firmware/ip_control/dune_ip_control_overview.txt
- https://dune-hd.com/firmware/ip_control/dune_ip_control_overview.txt
- http://192.168.5.23/cgi-bin/do?cmd=launch_media_url&media_url=www://http://google.com
- http://dune-hd.com/support/misc/media_url.txt
- http://192.168.5.23/cgi-bin/do?cmd=status
