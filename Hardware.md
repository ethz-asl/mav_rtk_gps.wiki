## System Configuration
1. **GPS antenna & Ground Plane**: place them as high as possible and far away from any other electronic device
2. **Piksi receiver**: put it anywhere you like but try to place it as far as possible from the GPS antenna
3. **Xbee**: put it anywhere you like but try to place it as far as possible from the GPS antenna

TODO: image

## Known Issues
### Interference
GPS antenna is quite sensible to interference, especially to the one "close" to 1.5 GHz frequency (which is the GPS carrier frequency).

**Possible Solutions**: 
 * Place the GPS antenna as far as possible from any other device, such as on-board computer, cameras, Piksi receiver, etc. This is probably the best thing you can do. Increasing the distance of the antenna from everything else really helps you a lot!
 * Avoid using USB 3.0 if possible. See [USB 3.0 Radio Frequency Interference](http://www.intel.com/content/www/us/en/io/universal-serial-bus/usb3-frequency-interference-paper.html). When it is not possible, the Placement of the GPS antenna should also be carefully considered on the platform and be located as far away as possible from a USB 3.0 connector and/or device. 
