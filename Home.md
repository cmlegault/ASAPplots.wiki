Welcome to the ASAPplots wiki!

ASAPplots uses the following packages:  
  Hmisc  
  tseries  
  plotrix  
  reshape2  
  plotMCMC  
  dplyr  
  tidyr  
  readr  

To install the package from this site make sure you have devtools installed then use
  devtools::install_github("cmlegault/ASAPplots")

To create the standard plots use PlotASAP(wd,asap.name) where wd=the directory where you ran ASAP and have results and asap.name=the filename of your run without any extension. Note, do not include "\\" or "/" at the end of wd.

For details about the plots, csv, and pdf files created, see the [User's Guide](files/ASAP3_Plots_FYI_April_2014_FINAL.pdf "User's Guide PDF").