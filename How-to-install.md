GDAL dependency (used to export orthomosaic as geotiff format):
```
sudo apt-get update
sudo apt-get install libgdal-dev
```
Curl dependency for Google Maps Api (used for visualization):
```
sudo apt-get update
sudo apt-get install libcurlpp-dev
sudo apt-get install libcurl4-openssl-dev
```

e.g. for Ubuntu 14.04, ROS indigo
```
mkdir -p ~/catkin_ws_aerial_mapper/src
cd catkin_ws_aerial_mapper
catkin init
catkin config --merge-devel # Necessary for catkin_tools >= 0.4.
catkin config --extend /opt/ros/indigo
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
cd src
wstool init
git clone git@github.com:ethz-asl/aerial_mapper.git
wstool merge aerial_mapper/install/dependencies.rosinstall
wstool update -j8
```
Then to compile:
```
catkin build aerial_mapper
```