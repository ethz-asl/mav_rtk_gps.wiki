This page will show you how to configure your rovio.info file to accept external pose measurements, given by a GPS receiver. 

An example of rovio.info file is available [here](https://github.com/ethz-asl/rovio/blob/master/cfg/rovio.info), however you should use [kalibr](https://github.com/ethz-asl/kalibr) to generate a rovio.info file based on your system configuration.

Rovio supports different calibration modes for handling additional external pose measurements: see [ROVIO_NPOSE](https://github.com/ethz-asl/rovio/wiki/Configuration) configuration.
Today (06 April 2017) two different modes have been tested: NPOSE = 0 and NPOSE = 1, with different results and initial requirements. Choose the appropriate following section based on which mode you wish to use.

## Rovio NPOSE = 0
In this mode no additional calibration is performed. That is, to fuse GPS external pose measurements it is mandatory to align (same orientation) GPS frame and Rovio odometry frame. This is done by [init_rovio_npose0](https://github.com/ethz-asl/mav_rtk_gps/tree/master/init_rovio_npose0) and explained in [Testing Outdoors](https://github.com/ethz-asl/mav_rtk_gps/wiki/Testing-Outdoors) wiki page.

Before proceeding any further you need to run the following script in Matlab: [configure_external_antenna_position.m](https://github.com/ethz-asl/mav_rtk_gps/tree/master/init_rovio_npose0/matlab/configure_external_antenna_position.m) and you **need to change** [user's parameters](https://github.com/ethz-asl/mav_rtk_gps/blob/master/utils/configure_external_antenna_position.m#L22) based on your system.
The following parameters should be modified in the "PoseUpdate" section of your rovio.info file to allow fusing external GPS pose measurements:

| parameter name                   |  value      |    explanation                                   |
|----------------------------------|-------------|--------------------------------------------------|
|pos_0                             | 0.1         |  "right" amount of trust in position measurement |
|pos_1                             | 0.1         |  "right" amount of trust in position measurement |
|pos_2                             | 0.1         |  "right" amount of trust in position measurement |
|MahalanobisTh0                    | 120.6511204 |  threshold to distinguish outliers               |
|enablePosition                    | true        |  use position part of the external pose          |
|enableAttitude                    | false       | do NOT use orientation part of the external pose |
|noFeedbackToRovio                 | false       |  Rovio should benefit from the external pose     |
|doInertialAlignmentAtStart        | false       |  alignment triggered by init_rovio_npose0 node   |
|qVM_x, qVM_y, qVM_z, qVM_q        | output Matlab script  |  -                                     |
|MrMV_x, MrMV_y, MrMV_z            | output Matlab script  |  -                                     |

## Rovio NPOSE = 1
In this mode the transformation between the Rovio inertial frame (W) and the reference inertial frame (I) is co-estimated. This means no "init_rovio_npose0" node is required.

Follow the same procedure shown in [NPOSE=0](https://github.com/ethz-asl/mav_rtk_gps/wiki/Rovio-and-GPS#rovio-npose--0), change all the required parameters and **then** update the following:

| parameter name                   |  value      |    explanation                                   |
|----------------------------------|-------------|--------------------------------------------------|
|doInertialAlignmentAtStart        | true        |  NO init_rovio_npose0 node needed                |

  