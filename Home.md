##OVERVIEW

Welcome to the Pixis-CCD wiki! This page is to help you build, execute, debug, and use the code which was written to read out data from the Princeton Instruments PIXIS2048F CCD, which is currently installed in the 32" dome at UVic. There are currently four source files in the repo, which have never been tested, as admin access to the CCD control computer at the dome was/is lacking. However, they have been taken to the point, where the next step would be testing & debugging. The most important of these files, called "_cult_pixis.c_" is a standalone piece of code which is intended to setup the Pixis CCD for a single exposure, read it out, and convert the result to a .fits file, using the NASA FITSIO utility. On top of this, the other three files are to be used for testing before the first exposure can be collected: "_cult_pixis_library_test.c"_ checks if the PVCAM library can be initialized, "_cult_pixis_find_cam.c_" looks for a CCD camera, and displays its name, and "_cult_pixis_init_cam.c_" test the CCD initialization. These are intended to be tested individually before the image acqusition program is called, and after they all were exectued successfully, the main program can hopefully be called with more chance for success to test the data collection. Please note that none of these source files were ever compiled and tested, so it is certain that future work is needed before they can serve as a basis for a fully functional, diverse image acqusition program. As well, please also note, that in order for the PVCAM & .fits manipulation routines to work, PVCAM & FITSIO has to be installed on GANYMEDE, and that computer must be equipped with a C compiler (see below), too.

##PVCAM

PVCAM stands for Photometrics Virtual Camera Access method, and it is an application programming interface (API) for high end CCD cameras, including those manufactured by Princeton Instruments. This API is a set of library routines implemented in the C programming language, which provide platform independent, custom programming opporunity to implement the CCDs functionality, including control over features like binning, exposure time, and regions of interest (ROI) on the CCD chip. An overview of the place of this API in the bigger picture of a data/image acqusition sysytem is shown in the image below.

![PVCAM](http://www.photometrics.com/images/downloads/pvcam.gif)

As the figure indicates, PVCAM interact with the hardware of the camera trough device drivers, and camera specific interface boards, thus implementing all of the hardware functionalities of the given device as required by the application, which itself may include additional, PVCAM independent features, such as converting the output data to a standard file format, or doing diagnostics/error reporting.

##NASA FITSIO

Data retrieved from the CCD camera (upon readout) is in the form of a C array of known lenght. This must be converted to a standard file format for astronomy, such as .fits. One way of doing this is employing FITSIO, a set of C library routines made for .fits data manupulation in C, by NASA. As part of the test image acqusition application "_cult_pixis.c_", there was a function included - "_compile_fits()_" - which builds on these FITSIO routines, and intends to convert the output data to a standard file format. However, this have never been tested, and the user may choose to implement some other means of conversion. 

##REGARDING THE APPLICATION/TEST PROGRAMS

The application itself is inteded to first initialize the PVCAM library using the "_pl_pvcam_init()_" function call. Then it is to get the camera name (if there is one attached) by calling the "_pl_cam_get_name(0, cam_name)_" routine, which returns the name of the camera by reference to the array/string "_cam_name_", and assigns the camera a number, 0 in this case, because this is the first camera attached to the system. This is followed by opening the camera, and reserving all the resources needed for its operation for the user - done by "_pl_cam_open(cam_name, &hCam, OPEN_EXCLUSIVE)_" - where "_cam_name_" is the name of the camera found above, and "_hCam_" is a handle for the camera (just like the ones C uses for file manipulation?). Then data is acquired using the camera by calling the "_acquire(hCam)_" function call, which is responsible for setting up the exposure, doing the exposure, and doing the readout. Lastly, the data is to be converted to .fits format, the resources in use are freed, and the camera & library are de-initialized - and hopefully we have an image. Please note that detailed information on each of the PVCAM routines, and their purposes & input and output parameters is available in the PVCAM programming manual referenced below.

##ON C PROGRAMS

C is general purpose, compiled, platform independent programming language. C source files have a .c extensions, while header files can be recognized from a .h file extension. In order for a C program to be executed, first it must be compiled using a C compiler. One commonly used tool to do this is gcc, which is, by default installed on Linux platforms, and may be easily obtained for other workstations. Assuming a Linux workstation, and given that the working directory in the Terminal is chaned to where the source file is located, the line below compiles a C program called "_testfile.c_", creating and executable.

>> gcc testfile.c

This, if the program contain syntax error(s), will fail, and return error massage(s). Those will indicate the line of the error in the source file, as well as (not always) the nature of the error. After these error(s) were fixed (Google is very useful here), the compilation will be succesfull, and a an executable will be created in the working directory, which will enable the user to run the program. 

##USEFUL LINKS

PVCAM software download:<br>
http://www.photometrics.com/support/software/

PVCAM manual:<br> ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/PVCAM%202.7%20Software%20User%20Manual.pdf

NASA FITSIO download & documentation:<br>
http://heasarc.gsfc.nasa.gov/fitsio/

GNU GCC C compiler download & documentation:<br>
https://gcc.gnu.org/
