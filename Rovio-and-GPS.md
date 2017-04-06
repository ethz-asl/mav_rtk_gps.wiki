This page will show you how to configure your rovio.info file to accept external pose measurements, given by a GPS receiver. 

An example of rovio.info file is available [here](https://github.com/ethz-asl/rovio/blob/master/cfg/rovio.info), however you should use [kalibr](https://github.com/ethz-asl/kalibr) to generate a rovio.info file based on your system configuration.

Rovio supports different calibration modes for handling additional external pose measurements: see [ROVIO_NPOSE](https://github.com/ethz-asl/rovio/wiki/Configuration) configuration.
Today (06 April 2017) two different modes have been tested: NPOSE = 0 and NPOSE = 1, with different results and initial requirements. Choose the approprite following section based on which mode you wish to use.

## Rovio NPOSE = 0
In this mode no additional calibration is performed. That is, to fuse GPS external pose measurements it is mandatory to align (same orientation) GPS frame and Rovio odometry frame. This is done 
## Rovio NPOSE = 1

  