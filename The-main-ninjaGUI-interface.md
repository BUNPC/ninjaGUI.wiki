The following is a screenshot of a typical ninjaGUI user interface:

![ninjaGUISS2](https://user-images.githubusercontent.com/43629209/97930949-9597e300-1d3a-11eb-95ae-e6d20fbb2b98.png)

As the GUI was designed to be compatible with multiple hardware devices, not all functions might be compatible with all devices (and then they will be greyed out or disabled). Additionally, the number of sources and detectors displayed will be dependent on the number of them present in the device. This page will describe the different elements of the UI.

The probe diagram:

![probediagram](https://user-images.githubusercontent.com/43629209/97932464-11dff580-1d3e-11eb-9178-f79ab1e902e5.png)

This is a schematic of the sources (red crosses) and detectors (blue circles) and their relative locations as specified in the .nsd file. For ninjaNIRS, the sources and detectors come in pairs, and that's the way they are represented in the diagram. However, even if they are present they might not be enabled. The grey lines are channels, and they always connect one source with one detector. The colored lines in the diagram are "active" channels. The currently active channels are plotted in real time during the acquisition. Note: all channels in the diagram are recorded during acquisition, but only the "active" ones are plotted in real time. The active channels can be changed by clicking one of the grey lines, which will change the clicked channel into "active", while "deactivating" the rest. We can also click on a source or a detector, which will make active all channels from that source or detector.

The current acquisition window
![acqwindow](https://user-images.githubusercontent.com/43629209/97932417-f379fa00-1d3d-11eb-8307-275350abab5d.png)