### This document is to help future developers figure out what files are important to mess with.

## Back-end and Docker Config
* `static/run.sh` - Use this file to modify any of the run flags or call any extra routines you want to execute at runtime.
* `helper_scripts/docker_commands.sh` - This file handles all the operations of configuring and starting the Docker containers. This includes the separate MySQL, PHP, and Nginx containers. 
* `vhost.conf` - Configures options for the Nginx server. You should only have to modify the server_name variable here depending on the OS version you are using. Change it to localhost if using Linux, or the specific DockerHost address if using OSX/Windows.

## Front-end Web Interface
* `index.html` - Edit this page to change how the homepage looks. Note: The cesiumContainer div is essential to getting the cesiumJS globe plugin to load.
* `static/PHP` - This folder contains PHP code that is necessary to interface the back-end MySQL database with the front-end  menus. The MySQL database stores waypoints and flight paths. 

## Modifying Flight Paths and Waypoints
* `static/Javascript` - This folder contains all js code that we wrote to build on top of Cesium. Some useful files here are autopilot.js and flightPathFunctions.js which outline drawing of flightpaths and flying through them on the globe.
* `static/PHP` - This folder contains PHP code that is necessary to interface the back-end MySQL database with the front-end  menus. The MySQL database stores waypoints and flight paths.  

## Layers
* `static/Javascript/layers.js` - This file has several examples of how to load various layer imagery data on the globe. The alpha variable is important to set because it gets modified to toggle whether a layer is visible or not.
* `static/Javascript/layerPickerModal.js` - Make sure to update this file when adding new layers so that they can be visible in the layers menu button. This will create a slider for each layer that allows you to turn a layer "on" or "off". This is really just modifying the alpha variable discussed in layers.js

## Testing
Testing is incomplete and not rather useful. While Cesium allows you to set variables upon creation, later access of those variables return inconsistent and usuable types. For example, setting VR-Mode = true an then trying to access it later will spit out lines of XML as opposed to a boolean value. 
* `static/Tests/qunit.html` - Edit this file to modify how the web based testing suite looks. 
* `static/Tests/tests.js` - Add additional Qunit tests here.

## Oculus 
* `static/Javascript/initViewer.js` - This file describes the basics of what the globe will look like. For example you can modify whether the timeline widget is visible or not. Change the 'vrButton' variable to true to enable VR Mode. This will show up as a button on the bottom right of the screen. Note: This Oculus plugin is only supported on Firefox browsers. 