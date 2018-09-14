Welcome to the ASAPplots wiki!

ASAPplots uses the following packages (make sure you have installed them):  
  dplyr  
  Hmisc  
  plotMCMC  
  plotrix  
  readr  
  reshape2  
  tseries  

To install the ASAPplots package from this site make sure you have devtools installed then use
`  devtools::install_github("cmlegault/ASAPplots")`

In your R code, be sure to call both ASAPplots and dplyr using the library function:  
`library(ASAPplots)  `    
`library(dplyr)  `


To create the standard plots use PlotASAP(wd,asap.name) where wd=the directory where you ran ASAP and have results and asap.name=the filename of your run without any extension. Note, do not include "\\" or "/" at the end of wd.

For example,  
`asap.name <- "simple"  `  
`wd <- "C:\\Users\\chris.legault\\Desktop\\testingASAPplots"`  
`PlotASAP(wd, asap.name)  `

For details about the plots, csv, and pdf files created, see the [User's Guide](files/ASAP3_Plots_FYI_April_2014_FINAL.pdf "User's Guide PDF").
