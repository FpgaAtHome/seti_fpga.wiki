## **_Quick Start_**

##### First, make sure you have the following installed:
* LabVIEW 2014 (32-bit) - English
 * http://ftp.ni.com/evaluation/labview/ekit/other/downloader/2014LV-WinEng_downloader.exe
* LabVIEW 2014 FPGA Module
 * http://ftp.ni.com/evaluation/labview/ekit/other/downloader/2014FPGA-Eng_downloader.exe
* LabVIEW 2014 FPGA Module Xilinx Tools 14.7
 * http://www.ni.com/download/labview-fpga-module-2014/4845/en/
* LabView Unit Test Framework Toolkit
 * http://ftp.ni.com/evaluation/labview/ekit/other/downloader/2014UTF_downloader.exe

##### Then, open this project:
* seti_labview/src/seti_labview.lvproj

##### Open these 2 VIs:
* FpgaExercisor\Do-Fft-Fpga-Top-Level.vi
* 7953\Fft-16.vi

##### Run it in "Simulation Mode"

## **_Road Map_**

* Make LabView Fpga code support multiple FFT lengths
* Determine how many FFT lengths can be supported by each selected target Fpga
** Right now we are targeting:
*** PXI-7953R (only because I have one laying around)
*** PXIe-6592 (looks like the best Fpga currently supported by LabView)
* Send the data on which the FFT is performed to the Fpga only once.
** (Right now it is sent before each calculation)
* Expand the project to do the FFT and the GetPowerSpectrum function.
* Expand the project to do the ChirpData before the FFT operation, which will also include the GetPowerSpectrum function.

## **_Current State of Things_**

The C++ application located at the following location:
* seti_boinc\client\win_build\seti_boinc.sln

Open this project using Visual Studio 2005.  This project has dependencies which are located in the following top-level directories:
* boinc-old
* boinc_depends_win_vs2005

This C++ application has been configured to use the LabView dll called 'Seti_LabView.dll' which is located here:
* seti_labview\builds\seti_labview\Seti_LabView

You can re-build this LabView DLL by opening the LabView project located here:
* seti_labview/src/seti_labview.lvproj

Make sure you open the Build specification called "Seti_LabView" and note that this is not an Fpga Build Specification.

The C++ code will currently only call the LabView Fpga code - via the Seti_LabView.dll - in the case where the FFT Length is 16.  This can be seen at around line 611 of the file 'seti_boinc/client/analyzeFuncs.cpp'
* https://github.com/FpgaAtHome/seti_fpga/blob/master/seti_boinc/client/analyzeFuncs.cpp#L610

The goal is to have this C++ code call the LabView Fpga for as many FFT lengths as is feasible to improve the performance of the entire calculation.

## **_LabView Code_**

Open the LabView project, and you will see 3 files which serve as the "interface" between the C++ code and the LabView code in the "FpgaInterface" folder:
* InitializeFpga.vi
* CalcData.vi
* CloseFpga.vi

If you open the 'CalcData.vi' vi, you will see a vi which does the following:
1. Converts an input array of complex single-precision floating point numbers into an array of packed-U64 that is suitable for transfer to the Fpga.
2. A FIFO transfer of the array generated in step one to inside the Fpga
3. A FIFO transfer reading the results of the Fft from the Fpga.
4. Converts the output array from a packed-U64 into an array of complex single-precision floating point numbers suitable for the C++ code to use.

## **_Repository Map_**

LabView Fpga Code is located here:
* seti_labview/src/seti_labview.lvproj

FpgaExercisor\Do-Fft-Fpga-Top-Level.vi

[[Analysis of Code]]