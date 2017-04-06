# Base Station
If you have already surveyed the Base Station location and it is placed on the exact same spot, you can skip the section "Base Station Survey"
## Base Station Survey
There are two ways to survey base station position, before start broadcasting corrections to MAVs:
* Use the built in function of Piksi Console
 
  OR

* Use python script to average a fixed number of SPP (Single Point Positioning) GPS coordinates

**Built In Function To Survey Base Position**

Attach Piksi of the Base Station to your PC and open Piksi Console.
Go to "Settings -> surveyed position", click to any field in this section and then click the button on the top right corner "Auto Survey".
The last 1000 GPS points will be used to compute the position of the Base Station.

After that, make sure the four fields in "surveyed position" (broadcast, surveyed lat, surveyed lon, surveyed alt) "make sense".

![BaseSurvey](https://cloud.githubusercontent.com/assets/5328930/24755766/ad389370-1adb-11e7-8847-3ef72df36889.png) 

**Python Script**
**TODO (marco-tranzatto)**

## Base Station Start
Attach Piksi to the Upboard, log in with ssh, start Piksi driver in base mode and let it run:
```
roslaunch piksi_rtk_gps piksi_base_station.launch
```
Tip: you can use the application "screen" and its [detach mode](https://www.rackaid.com/blog/linux-screen-tutorial-and-how-to/#detach): open screen, launch piksi_base_station and then detach screen. You can now close the ssh session and the ROS driver will still run.

# MAV
Once you started piksi_base_station.launch you can power Piksi on your MAV.

## Waiting for and RTK Fix
An example of launch procedure is given by:
```
roslaunch piksi_rtk_gps piksi_mav.launch
```

You can use our MAV-Piksi-GUI to check the status of your fix:
**TODO (marco-tranzatto)**

## Use Rovio and GPS
**TODO (marco-tranzatto)
** add rovio branch! **