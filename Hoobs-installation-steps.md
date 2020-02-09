* Hoobs zip ([latest version](https://github.com/hoobs-org/HOOBS/releases)) to SD card via [Etcher](https://www.balena.io/etcher/)
* Boot the pi and set up wireless connection via the Hoobs hotspot (or via ethernet)
* SSH into the pi and install the node-canvas dependencies manually:
  - default hoobs ssh login: hoobs/hoobsadmin
  - [node-canvas prereqs wiki](https://github.com/beele/homebridge-unifi-protect-camera-motion/wiki/node-canvas-prerequisites)
* [Make and install ffmpeg](https://github.com/beele/homebridge-unifi-protect-camera-motion/wiki/Installing-FFmpeg)
* Open the Hoobs web interface
* Install the plugin by searching for it in the plugin section:
  - ![Hoobs interface](https://raw.githubusercontent.com/beele/homebridge-unifi-protect-camera-motion/master/resources/images/hoobs-install.jpg)
* Set the correct config in the Hoobs UI
* Check the log ==> fully working