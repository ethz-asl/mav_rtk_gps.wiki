# ROS Driver
**WARNING: install __ONLY ONE__ ROS driver, depending of which Hardware version you are using**:
 * [Piksi Multi](https://github.com/ethz-asl/mav_rtk_gps/tree/master/piksi_multi_rtk_gps#installation-and-configuration)
 * [~~Piksi V2~~](https://github.com/ethz-asl/mav_rtk_gps/blob/master/piksi_rtk_gps/README.md#installation-and-configuration) (NOT supported anymore).

# Piksi Console
Check [installing piksi conole](http://docs.swiftnav.com/wiki/Piksi_User_Getting_Started_Guide#Installing_the_Piksi_Console). Binaries for Linux are available, use them ;)


# Settings (Piksi Multi)
Plug Piksi in your PC and use Piksi Console to set (**only once**) the following settings.
Each parameter name is followed by the name of its section in parenthesis. These settings can be changed in the "Settings" tab of Piksi Console.
The below settings are the only one different from the default ones, used with:
* Firmware Version v1.1.27
* Piksi Console Version v1.1.G

## MAV (Piksi Multi)
The following configuration assumes you are using **UART 1** to plug Piksi to the on-board PC and an Xbee is attached to **UART 0** of Piksi Multi. Remember to adjust baudrate settings in ROS driver!

| Parameter (Section Name)                       | Value       | Description                              |
|----------------------------------------------- |-------------|------------------------------------------|
|`enabled sbp messages (uart0)`                  | 0           |do not send anything over Xbee.           |
|`baudrate (uart0)`                              | 57600       |baudrate Xbee.                            |
|`enabled sbp messages (uart1)`                  |(empty field)|forward everything to on-board PC.        |
|`baudrate (uart1)`                              | 115200      |baudrate connection with on-board PC.     |

## Base Station (Piksi Multi)
The following configuration assumes you are using the **UART 1** to plug Piksi Multi to your PC (or Upboard, or whatever you wish to use) and an Xbee is attached to the **UART 0** of Piksi Multi. Remember to adjust baudrate settings in ROS driver!

| Parameter (Section Name)                       | Value       | Description                              |
|----------------------------------------------- |-------------|------------------------------------------|
|`obs msg max size (sbp)`                        | 254         |do not split serial messages.             |
|`output every n obs (solution)`                 | 1           |use max rate to send corrections.         |
|`surveyed position (broadcast)`                 | True        |send out surveyed position.               |
|`enabled sbp messages (uart0)`                  | 72,74,65535 |send corrections over Xbee.               |
|`baudrate (uart0)`                              | 57600       |baudrate Xbee.                            |
|`enabled sbp messages (uart1)`                  |(empty field)|forward everything to on-board PC.        |
|`baudrate (uart1)`                              | 115200      |baudrate connection with on-board PC.     |

# Settings (Piksi V2)
Plug Piksi in your PC and use Piksi Console to set (**only once**) the following settings.
Each parameter name is followed by the name of its section in parenthesis. These settings can be changed in the "Settings" tab of Piksi Console.
The below settings are the only one different from the default ones, used with:
* STM Firmware Version v0.21
* NAP Firmware Version v0.16
* Piksi Console Version 0.30.9

## MAV (Piksi V2)
The following configuration assumes you are using **UART B** to plug Piksi to the on-board PC and an Xbee is attached to **UART A** of Piksi. Remember to adjust baudrate settings in ROS driver!

| Parameter (Section Name)                       | Value       | Description                              |
|----------------------------------------------- |-------------|------------------------------------------|
|`sbp message mask (uart uarta)`                 | 0           |do not send anything over Xbee.           |
|`configure telemetry radio on boot (uart uarta)`| False       |do not configure radio on uart A.         |
|`baudrate (uart uarta)`                         | 57600       |baudrate Xbee.                            |
|`sbp message mask (uart uartb)`                 | 65535       |send every message to the on-board PC.    |
|`configure telemetry radio on boot (uart uartb)`| False       |do not configure radio on uart B.         |
|`baudrate (uart uartb)`                         | 460800      |baudrate connection with on-board PC.     |

## Base Station (Piksi V2)
The following configuration assumes you are using the **USB port** to plug Piksi to your PC (or Upboard, or whatever you wish to use) and an Xbee is attached to the UART port (either A or B) of Piksi. Remember to adjust baudrate settings in ROS driver!

| Parameter (Section Name)                       | Value       | Description                              |
|----------------------------------------------- |-------------|------------------------------------------|
|`obs msg max size (sbp)`                        | 254         |do not split serial messages.             |
|`output every n obs (solution)`                 | 1           |use max rate to send corrections.         |
|`sbp message mask (uart uarta)`                 | 64          |send only corrections over uart A.        |
|`configure telemetry radio on boot (uart uarta)`| False       |do not configure radio on uart A.         |
|`baudrate (uart uarta)`                         | 57600       |baudrate Xbee.                            |
|`sbp message mask (uart uartb)`                 | 64          |send only corrections over uart B.        |
|`configure telemetry radio on boot (uart uartb)`| False       |do not configure radio on uart B.         |
|`baudrate (uart uartb)`                         | 57600       |baudrate Xbee.                            |

# LEDs Code (Piksi V2)
**Green LED Light**
* Solid: Piksi is in simulation mode.
* Flashing slowly: Piksi has booted up, but has not tracked enough satellites (4) with signal strengths over 33dB-Hz, in order to generate a position solution. 
* Flashing fast a number of times, then pause and repeat: Piksi is generating Single Point Position solutions. The green LED light will flash the number of satellites Piksi has successfully tracked, then pause and repeat.

**Red LED Light**
* Flashing quickly: Piksi is starting up. You normally observe this when you connect Piksi to a power source, such as a computer.
* Flashing intermittently: Piksi will flash when it correctly receives an observation packet from another Piksi.
* Flashing slowly: Piksi has received an unrecoverable error and a watchdog reset is imminent.

**Both Lights**
* Both lights flashing quickly and in synch: Piksi is bootloading.
* Both lights are on and solid briefly: Piksi is erasing flash memory on device during bootloading.

