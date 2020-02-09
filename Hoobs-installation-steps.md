* Hoobs zip ([latest version](https://github.com/hoobs-org/HOOBS/releases)) to SD card via [Etcher](https://www.balena.io/etcher/)
* Booted pi and set up wireless connection via the Hoobs hotspot (or via ethernet)
* SSH'ed into the pi and installed the node-canvas dependencies manually:
  - default hoobs ssh login: hoobs/hoobsadmin
  - sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev
* made and installed ffmpeg:
  - https://github.com/beele/homebridge-unifi-protect-camera-motion/wiki/Installing-FFmpeg
* Opened the Hoobs web interface
* Installed the plugin by searching for it in the plugin section
* Set the correct config in the Hoobs UI
* Check the log ==> fully working