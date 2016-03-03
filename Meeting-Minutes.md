# Weekly Meeting Minutes

## 10/1/2015:
* Decided to use GPL license for now. We might decide to change that if we end up making a plugin for cesium that is profitable
* Talked about using Github pages to document instructions for how to install and test modules
* Went over user stories
* Brought up MarsTrek example; it seems like that is the direction we are heading in for our design
* Talked about using Docker
* NSIDC team mentioned they will help suggest unit testing tools
  
## 10/15/2015: 
* Decided bi-weekly email updates are ok even if there isn't much to add
* Went over Marstrek example; this is not open source so we won't be able to build off of it
* Cesium Sandcastle is a good alternative to learning Cesium and examples
* Talked about getting Slack info and pushing Kevin's example repo
* Spoke about terriajs, this is a tool built on cesiumjs that may be helpful
* Plan on breaking down Trello stories and going over them with NSIDC team before starting work

## 10/29/2015:
Cancelled Meeting.

## 11/12/2015:
* Talked about Nginx for web hosting and Jekyll for blogging/posting updates
* Discussed Pandoc for additional documentation
* Vagrant plugin for Docker
* NSIDC team will provide us with Map layers as soon as possible
* Went over basic Docker usages
* OGC/Web Mapping Services
* Discussed Circle CI as a testing platform instead of Jenkins because it integrates with GitHub and is easier to use

## 12/3/2015:
* Plan on using Yuidoc for auto-documentation 
* Talked about scheduling a new meeting time for next semester. This current meeting is the last we will have for the rest of the semester.
* Docker image with Nginx server is up and running. We can now pursue testing of CircleCI.
* Will revisit overall project goals and whether everything can be accomplished once basic flight paths have been implemented
* Oculus Rift and Google Cardboard are on the back burner.
* By our next meeting we aim to have CircleCI integration completed.
* Talked about potentially breaking up project into multiple repos later on as project complexity increases.

## 1/21/2016:
* Documentation plan: Yuidoc - technical documentation for JS, user documentation on Github Pages
* Specific documentation:
* Docs on different roles, users and how they would interact with the system
* Screenshots / screencasts on how to use web interface
* GDAL
* Talked about priorities and designations for Trello stories
* Will work on and present progress for first few stories - flight paths
* Sponsors will pre-select data sets for us to use and investigate

## 2/4/2016
* Demoed project with menu bar and HTML changes
* Talked about progress with entity objects, waypoints, flightpaths, etc.
* Have the admin login be able to switch between modes
* WMS layer - cesium - can use GDAL to run geotiff - defer data sets for now - wait for files that integrate with Cesium
* Defer database decision for storing flightpath/waypoints to next meeting
* Get waypoints to work with UI first
* Digital Elevation Model - Antarctica/Greenland - 3D data
* Swap out Bing's terrain model with NSIDC
* Create flightpath (admin/user), then find 2D data layers on top of existing terrain layers with Bing

## 3/3/2016
* Talked about docker back end changes with php and mysql
* Specified and prioritized trello stories to continue working on
* Talked about solving layers issue
* Moved up story for Oculus Rift to higher priority
* Testing framework moved to QUnit from Jasmine/Karma
* Demo for docker
