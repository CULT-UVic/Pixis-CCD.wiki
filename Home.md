##OVERVIEW

Welcome to the Pixis-CCD wiki! This page is to help you build, execute, debug, and use the code which was written to read out data from the Princeton Instruments PIXIS2048F CCD, which is currently installed in the 32" dome at UVic. 
There are currently four source files in the repo, which have never been tested, as admin access to the CCD control computer at the dome was/is lacking. The most important of them, called "cult_pixis.c" is a standalone piece of code which is intended to setup the CCD for a single exposure, read it out, and convert the result to a .fits file. On top of this, the other three files are to be used for testing before the first exposure can be collected: "cult_pixis_library_test.c" checks if the PVCAM library can be initialized, "cult_pixis_find_cam.c" looks for a CCD camera, and displays its name, and "cult_pixis_init_cam.c" test the CCD initialization. These are intended to be tested individually before the image acqusition program is called, and after they all were exectued successfully, the main program may be called to test the data collection. Please note that none of these source files were ever compiled and tested, so it is certain that future work is needed before they can serve as a basis for a fully functional, diverse image acqusition program. 

##PVCAM

PVCAM stands for Photometrics Virtual Camera Access method, and it is an application programming interface (API) for high end CCD cameras, including those manufactured by Princeton Instruments. This API is a set of library routines implemented in the CCD cameras, which provide platform independent, custiom programming opporunity to implement the cameras functionality, including control over features like binning, exposure time, and regions of interest (ROI's) on the CCD chip. An overview of the place of this API in the bigger picture of a data/image acqusition sysytem is shown in Figure 1 below.

![PVCAM](http://www.photometrics.com/images/downloads/pvcam.gif)

As the figure indicates, PVCAM interact with the hardware of the camera trough device drivers, and camera specific interface boards, thus implementing all of the hardware functionalities of the given device as required by the application, which itself may include additional, PVCAM independent features, such as converting the output data to a standard file format, or doing diagnostics/error reporting.

##ON C PROGRAMS

##USEFUL LINKS
