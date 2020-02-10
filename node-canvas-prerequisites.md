This plugin uses [node-canvas](https://github.com/Automattic/node-canvas).
Newer node versions or exotic combinations of node on ARM don't have prebuilt binaries available.

The plugin installation process will automatically try to build node-canvas if a prebuilt binary cannot be found.
However this requires some dependencies which need to be present before installing this plugin.

# Mac OS: 
Install via hombrew `brew install pkg-config cairo pango libpng jpeg giflib librsvg`

# Raspberry pi/raspbian/ubuntu/debian:
`sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev`

## Other OSes:
See the compilation section on the [node-canvas github](https://github.com/Automattic/node-canvas).