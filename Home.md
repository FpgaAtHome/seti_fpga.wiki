Welcome to the seti_fpga wiki!

Current Issues:
 * When running seti_boinc with a live Fpga, something is wrong with the LabView Dll (Seti_Labview.dll) and it hangs on a second call to the Fpga.

[[Analysis of Code]]

LabVIEW

open the project located here:

seti_labview/src/seti_labview.lvproj

Then open the vi:

FpgaExercisor\Do-Fft-Fpga-Top-Level.vi

That vi will call the Fpga version to calculate the Fft