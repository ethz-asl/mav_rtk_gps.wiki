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
Tip: you can use the application "screen" and its [detach mode](https://www.rackaid.com/blog/linux-screen-tutorial-and-how-to/#detach). See example below.

```
ssh <username>@<base_station_ip>
screen
roslaunch piksi_rtk_gps piksi_base_station.launch
```
You can detach from the window using "Ctrl-a", "d". You can close the ssh session and the ROS driver will still run.

When you want to stop it
```
ssh <username>@<base_station_ip>
screen -r # re-attach to previous session of screen
```
Stop the node and close screen by typing "Ctrl-a", "k", "y".

# MAV
Once you started piksi_base_station.launch you can power Piksi on your MAV.

## Waiting for and RTK Fix
An example of launch procedure is given by:
```
roslaunch piksi_rtk_gps piksi_mav.launch
```

You can use MAV-Piksi-GUI (on your PC, not onboard the MAV!) to check the status of your fix (remember to set `ROS_MASTER_URI` and `ROS_IP` on your PC).

```
roslaunch mav_rtk_gui rtk_info_example.launch
```

## Use Rovio and GPS
Check status of this issue about Rovio [https://github.com/ethz-asl/rovio/issues/112](https://github.com/ethz-asl/rovio/issues/112).
If it has not been solved, then use below section **NPOSE = 0**, otherwise use **NPOSE = 1**

### Rovio NPOSE=0
Requirements:
- use branch [MalfunctioningPoseUpdate](https://github.com/ethz-asl/rovio/tree/fix/MalfunctioningPoseUpdate), compiled with `-DROVIO_NPOSE=0`
- follow [Rovio & GPS NPOSE=0](https://github.com/ethz-asl/mav_rtk_gps/wiki/Rovio-and-GPS#rovio-npose--0)

Reset first Rovio and then MSF by using
```
roslaunch mav_rtk_gui rtk_npose0_example.launch
```

### Rovio NPOSE=1
Requirements:
- use branch [MalfunctioningPoseUpdate](https://github.com/ethz-asl/rovio/tree/fix/MalfunctioningPoseUpdate), compiled with `-DROVIO_NPOSE=1`
- follow [Rovio & GPS NPOSE=1](https://github.com/ethz-asl/mav_rtk_gps/wiki/Rovio-and-GPS#rovio-npose--1)

Reset only MSF by using
```
roslaunch mav_rtk_gui rtk_npose0_example.launch
```