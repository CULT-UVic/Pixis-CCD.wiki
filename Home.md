##OVERVIEW

Welcome to the Pixis-CCD wiki! This page is to help you build, execute, debug, and use the code which was written to read out data from the Princeton Instruments PIXIS2048F CCD, which is currently installed in the 32" dome at UVic. There are currently four source files in the repo, which have never been tested, as admin access to the CCD control computer at the dome was/is lacking. The most important of them, called "_cult_pixis.c_" is a standalone piece of code which is intended to setup the CCD for a single exposure, read it out, and convert the result to a .fits file. On top of this, the other three files are to be used for testing before the first exposure can be collected: "_cult_pixis_library_test.c"_ checks if the PVCAM library can be initialized, "_cult_pixis_find_cam.c_" looks for a CCD camera, and displays its name, and "_cult_pixis_init_cam.c_" test the CCD initialization. These are intended to be tested individually before the image acqusition program is called, and after they all were exectued successfully, the main program may be called to test the data collection. Please note that none of these source files were ever compiled and tested, so it is certain that future work is needed before they can serve as a basis for a fully functional, diverse image acqusition program. 

##PVCAM

PVCAM stands for Photometrics Virtual Camera Access method, and it is an application programming interface (API) for high end CCD cameras, including those manufactured by Princeton Instruments. This API is a set of library routines implemented in the C programming language, which provide platform independent, custiom programming opporunity to implement the CCDs functionality, including control over features like binning, exposure time, and regions of interest (ROI) on the CCD chip. An overview of the place of this API in the bigger picture of a data/image acqusition sysytem is shown in the image below.

![PVCAM](http://www.photometrics.com/images/downloads/pvcam.gif)

As the figure indicates, PVCAM interact with the hardware of the camera trough device drivers, and camera specific interface boards, thus implementing all of the hardware functionalities of the given device as required by the application, which itself may include additional, PVCAM independent features, such as converting the output data to a standard file format, or doing diagnostics/error reporting.

##NASA FITSIO

##REGARDING THE APPLICATION/TEST PROGRAMS

##ON C PROGRAMS

C is general purpose, compiled, platform independent programming language. C source files have a .c extensions, while header files can be recognized from a .h file extension. In order for a C program to be executed, first it must be compiled using a C compiler. One commonly used tool to do this is gcc, which is, by default installed on Linux platforms, and may be easily obtained for other workstations. Assuming a Linux workstation, and given that the working directory in the Terminal is chaned to where the source file is located, the line below compiles a C program, creating and executable.

gcc testfile.c

This, if the program contain syntax error(s), will fail, and return error massage(s). Those will indicate the line of the error in the source file, as well as (not always) the nature of the error. After these error(s) were fixed, the compilation will be succesfull, and a an executable will be created in the working directory, which will enable the user to run the program. 

##USEFUL LINKS

PVCAM software download:<br>
http://www.photometrics.com/support/software/

PVCAM manual:<br> ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/PVCAM%202.7%20Software%20User%20Manual.pdf

NASA FITSIO download & documentation:<br>
http://heasarc.gsfc.nasa.gov/fitsio/

GNU GCC C compiler download & documentation:<br>
https://gcc.gnu.org/

