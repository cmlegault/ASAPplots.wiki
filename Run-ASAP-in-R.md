# How to run ASAP in R instead of using the GUI

You will first need to copy ASAP3.exe (and optionally ASAPRETRO.exe) to the directory where you will run the program. The executables are available from the location where the ASAP GUI was installed (default is C:\NFT\ASAPV30). You do not need to copy the graphic user interface (GUI) executable (VBASAP.exe).

In R, you need to set the working directory to the location where you will run the program. For example,
```r
work.dir <- "C:\\Users\\chris.legault\\Desktop\\ASAPr demo"  
setwd(work.dir)  
```

For this example, I am using the Simple.dat file distributed with the GUI. You can read the input file using a function from ASAPplots. If it reads in correctly, you will see the message "Hooray!  Test value at end of file is correct".

```r
mystartfile <- "Simple.dat"  
datf <- ASAPplots::ReadASAP3DatFile(datf = mystartfile)
```

This datf object is a list with four levels: dat, comments, fleet.names, survey.names. The dat is where the actual data you want to change is located. It is easy to make simple changes, but advanced changes such as adding a fleet can require multiple changes to the dat and comments and should only be attempted by users familiar with the ASAP input layouts and dependencies. You can look at the datf file using names(datf$dat), names(datf$comments), etc.

To make changes to the input file, I find it easiest to create a new object for the modified input data. As an example of a simple change, the following steps change the natural mortality rate from the original 0.3 to 0.4. 

```r
newf <- datf  
origval <- datf$dat[names(datf$dat) == "M"][[1]] 
newval <- origval + 0.1
newf$dat[names(newf$dat) == "M"][[1]] <- newval
```

This new input file can then be written using another ASAPplots function. This function requires an object similar to one created by reading an input file using the function above, along with header text that will be saved in the input file to help you remember what this case is later.

```r 
newfname <- "testm04.dat"  
myheader <- "Increase M from 0.3 to 0.4 for all years and ages"  
ASAPplots::WriteASAP3DatFile(fname = newfname, dat.object = newf, header.text = myheader)  
```

You are now ready to run your new input file from R directly. This is done in windows using the shell command with the -ind option provided to the ASAP executable. The output does not carry over the input filename. I find it easiest to rename the output to match the input to make it easier to track what I did later.

```r 
shell(paste("ASAP3.exe -ind", newfname), intern=TRUE)  
an <- substr(newfname, 1, nchar(newfname) - 4)  
exts <- c(".rep", ".rdat", ".bar", ".cor", ".par", ".std")  
for (i in 1:length(exts)){  
  file.copy(from = paste0("asap3.", exts[i]), to = paste0(an, exts[i]))  
}  
```

To run a retrospective analysis, a similar approach is followed. The ASAP retrospective executable handles the output filenames automatically.

```r 
retrofname <- paste0(an, "_retro.dat")  
file.copy(from = newfname, to = retrofname)  
npeels <- 5  
terminal.year <- as.numeric(datf$dat[1]) + as.numeric(datf$dat[2]) - 1  
retro.first.year <- terminal.year - npeels  
shell(paste("ASAPRETRO.exe", retrofname, retro.first.year), intern=TRUE)  
```

Have fun!




