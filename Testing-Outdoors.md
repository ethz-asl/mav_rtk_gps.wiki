### Rovio NPOSE=0
Requirements:
- use branch [MalfunctioningPoseUpdate](https://github.com/ethz-asl/rovio/tree/fix/MalfunctioningPoseUpdate), compiled with `-DROVIO_NPOSE=0`
- follow [Rovio & GPS NPOSE=0](https://github.com/ethz-asl/mav_rtk_gps/wiki/Rovio-and-GPS#rovio-npose--0)

Reset first Rovio and then MSF by using
```
roslaunch mav_rtk_gui rtk_multi_npose0_example.launch
```

### Rovio NPOSE=1
Requirements:
- use branch [MalfunctioningPoseUpdate](https://github.com/ethz-asl/rovio/tree/fix/MalfunctioningPoseUpdate), compiled with `-DROVIO_NPOSE=1`
- follow [Rovio & GPS NPOSE=1](https://github.com/ethz-asl/mav_rtk_gps/wiki/Rovio-and-GPS#rovio-npose--1)

Reset only MSF by using
```
roslaunch mav_rtk_gui rtk_multi_npose0_example.launch
```