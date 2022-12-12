ninjaGUI is an fNIRS acquisition GUI based on the old GUI used with our CW systems. So far it is compatible with our ninjaNIRS and NIRS1k hardware. We based it on the old CW GUI to minimize the learning curve for the users of the previous systems migrating to the new ones.

As with the old CW GUI, it is necessary to specify a probe file in order to perform measurements. The probe file determines the spatial location of the optodes on the head, as well as what are the channels of interest to be recorded. As with the old GUI, ninjaGUI handles all the hardware details in the background (modulation frequencies assignment for example) so the user performing the measurements does not have to worry about those details (as long as the probe file is well specified). As the specification for the probe file is slightly different than for the old system, the probe files for ninjaGUI use a different extension (.nsd) than the probe files used for the old systems (.sd).

* [Starting ninjaGUI](https://github.com/BUNPC/ninjaGUI/wiki/Starting-ninjaGUI)
* [Choosing a probe file](https://github.com/BUNPC/ninjaGUI/wiki/Choosing-a-probe-file)
* [The main ninjaGUI interface](https://github.com/BUNPC/ninjaGUI/wiki/The-main-ninjaGUI-interface)
* [Saving data](https://github.com/BUNPC/ninjaGUI/wiki/Saving-data)
* [Real-time data streaming with LSL](https://github.com/BUNPC/ninjaGUI/wiki/Real-time-streaming-with-LSL)

