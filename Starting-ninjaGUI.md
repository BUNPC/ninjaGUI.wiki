If ninjaGUI is being run on Matlab, then it can be run by simply typing the command "ninjaGUI" in the root folder for the ninjaGUI code. It can also be run with one input (i.e. "ninjaGUI('file.cfg')"), where the input is the name of a .cfg file. If no argument is passed to the command, or if the .cfg file does not exist, a browse window will appear asking the user to select a .cfg in their hard drive.

The .cfg files are used to define the hardware specifications of the device. As ninjaGUI is compatible with different hardware devices, and as some of those devices might have multiple configurations (for example, ninjaNIRS is modular so each system might have a different number of optodes, or a different set of auxiliaries), the .cfg file tells the GUI details of the hardware so it can define how the GUI will interact with the hardware.

If no .cfg file was specified/found and the file selection window for the .cfg file is canceled, the app will automatically call the hardware configuration GUI (see next figure):

![ninjahwsel2](https://user-images.githubusercontent.com/43629209/97358338-83690100-1871-11eb-929e-90a953c1a8ef.png)

(The hardware configuration GUI can also be run independently with the app designer, it is called "hardwareselect.mlapp"). The purpose of this GUI is creating a valid .cfg file so we can provide it to the GUI in the next run. The parameters we can actually modify will depend on the Device type we select (ninjaNIRS, NIRS1k, etc).

The selection of the serial port to use will be specific to the computer. When we click on the drop-down list for the serial port, the configuration app will show all currently active serial ports in the computer (see next screenshot).

![ninjahwsel1](https://user-images.githubusercontent.com/43629209/97359102-9fb96d80-1872-11eb-8664-c7b31ae3c746.png)

Assuming ninjaNIRS is correctly connected to the computer via the USB cable, it will appear in the dropdown list as two separate COM ports numbered consecutively (in this example, COM7 and COM8 are the ones corresponding to ninjaNIRS). We need to select the first of these two consecutive serial ports (in the example, COM7). If we are not sure which 