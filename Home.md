Welcome to the ASAPplots wiki!

ASAPplots uses the following packages (make sure you have installed them):  
  dplyr  
  Hmisc  
  officer   
  plotMCMC  
  plotrix  
  readr  
  reshape2  
  tseries  

To install the ASAPplots package from this site make sure you have devtools installed then use
`  devtools::install_github("cmlegault/ASAPplots", build_vignettes = TRUE)`
Some folks using federal laptops have encountered problems using this approach to install the package. An alternative is to use
`  pak::pkg_install("cmlegault/ASAPplots")`

In your R code, be sure to call both ASAPplots and dplyr using the library function:  
```r
library(ASAPplots)      
library(dplyr)  
```

To create the standard plots use PlotASAP(wd,asap.name) where wd=the directory where you ran ASAP and have results and asap.name=the filename of your run without any extension. Note, do not include "\\" or "/" at the end of wd.

For example,
```r  
asap.name <- "simple"    
wd <- "C:\\Users\\chris.legault\\Desktop\\testingASAPplots"  
PlotASAP(wd, asap.name)  
```
To create a Word document of figures with captions use createDefaultdocxASAPcontrolfile() to create a default docxASAP.csv. This file can be modified to select different figures to include in the Word document. To create the Word Document use docxASAP(). There are a number of options to customize which figures are included and how the captions are created. 

For example, 
```r 
asap.name <- "simple"    
wd <- "C:\\Users\\chris.legault\\Desktop\\testingASAPplots"  
createDefaultdocxASAPcontrolfile(wd)   
docxASAP(wd, asap.name)   
```

For details about the plots, csv, and pdf files created, see the [User's Guide](files/ASAP3_Plots_FYI_April_2014_FINAL.pdf "User's Guide PDF").

Note: version 0.2.17 added an option for the age composition residual bubble plots. The original plots used red for negative and white for positive residuals. The new default plots use red for negative and blue for positive residuals. To see the original bubble colors, set the variable orig.bubble.colors to TRUE in the PlotASAP call:
`PlotASAP(wd, asap.name, orig.bubble.colors=TRUE)`

For more details, use the following line in RSudio:
`vignette("docx-vignette")`  
or the following line in R:
`browseVignettes("ASAPplots")`
