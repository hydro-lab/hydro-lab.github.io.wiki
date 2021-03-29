This wiki page discusses getting your computer ready for data analysis and modeling
***
# Sharing and Project Coordination
We use GitHub to share computer codes and track project progression.  Register for Github and setup your two-factor authentication (you can use Duo, which is what Duquesne uses for two-factor authentication, so you will not need another app).  
[https://github.com/](https://github.com/)
# Software
## Getting Your Computer Ready
It's not as straight-forward to simply start downloading programs.  Programs must be installed in a logical manner so that you can easily reference them.  This is particularly important for Git and RStudio and the libraries used by QGIS.  Some care should also be used in the installation and folder/directory placement of the USGS programs.  
### XCode (full install, MacOS only)
Apple's XCode includes may tools that will be used for a variety of tasks.  Specifically, the _Command Line Tools_ contain a collection of programs that will assist you in your work; sometimes these are simply called Developer Tools because they are part of that suite of features.  First, go to the App Store and update your XCode.  This may take two attempts and could take a long time.  After you're sure that XCode is up-to-date, install the Command Line Tools.  This can be done through XCode or in the terminal by typing xcode-select --install.  If you have not done so before, you may need to create a developer account linked to your Apple ID.  
### Homebrew
Homebrew is a program that allows you to easily install programs for MacOS or Linux.  It is uniquely important when you want to install or update a small software package that will allow you to do something else.  Most of these other programs you may think, why didn't that just come already installed in the operating system?  The answer, of course, is that most people don't use computers for programming and data analytics.  You can also get the GCC (see below) via Homebrew.  Get Homebrew installation instructions at: [https://brew.sh/](https://brew.sh/).  
### Git
Git comes with the Command Line Tools but you can also install it directly if you are using Windows.  This software is needed to take advantage of all GitHub has to offer.  
Download and install Git from [https://git-scm.com/](https://git-scm.com/)  
A great tutorial has already been written for Git, visit: [https://happygitwithr.com/install-git.html](https://happygitwithr.com/install-git.html).  
## Programming and Data Analytics
### R/RStudio
R is a programming language that was originally developed around statistical analysis.  It has quickly become the preeminent scientific data analysis tool in the world.  ﻿﻿﻿﻿﻿﻿R is a language and, for this class, it is unrealistic to operate purely from the command line.  RStudio is a GUI, or graphical user interface, and it makes R unbelievably powerful.  If you have used Matlab in the past, you will be very comfortable with the RStudio interface.  
* R: [https://www.r-project.org/](https://www.r-project.org/)
* R installation: [http://lib.stat.cmu.edu/R/CRAN/](http://lib.stat.cmu.edu/R/CRAN/) (select a precompiled binary distribution)
* RStudio: [https://rstudio.com/](https://rstudio.com/)
* RStudio installation: [https://rstudio.com/products/rstudio/download/](https://rstudio.com/products/rstudio/download/) (select RStudio Desktop, free)
* R references: https://cran.r-project.org/manuals.html  
Please note that there are many different documentation sites for R.  The most reliable ones include:
* https://www.rdocumentation.org/
* https://www.datacamp.com/
* https://stat.ethz.ch/
* https://www.r-bloggers.com/
These are not links because often the most efficient way to find what you need is to search specific syntax or errors that you get.  It may be sufficient that you review stack overflow and move on.  These sites are meant to be things that you look for to evaluate reliable sources.  For citations:
- R Core Team (2013). R: A language and environment for statistical computing. R Foundation for Statistical Computing, Vienna, Austria. ISBN 3-900051-07-0, URL: http://www.R-project.org/.  
- R Core Team (2014). R: A language and environment for statistical computing. R Foundation for Statistical Computing, Vienna, Austria. URL http://www.R-project.org/  
- More citation information: [https://www.r-bloggers.com/2018/06/its-easy-to-cite-and-reference-r/](https://www.r-bloggers.com/2018/06/its-easy-to-cite-and-reference-r/).  
### Fortran/C++ (GCC)
The Gnu Compiler Collection (GCC) contains compilers for common programming languages such as Fortran, C, and C++.  These compilers have been bundled in Mac's XCode Developer Tools, but they may be out of date.  To update them, visit the Gnu project: [https://gcc.gnu.org/](https://gcc.gnu.org/).
## GIS
### QGIS
The easiest way to get started with GIS is to use the open-source, freely available, QGIS: [https://www.qgis.org/en/site/](https://www.qgis.org/en/site/).  
## Hydrology Models
https://www.hec.usace.army.mil/software/hec-hms/

https://www.usgs.gov/mission-areas/water-resources/science/modflow-and-related-programs?qt-science_center_objects=0#qt-science_center_objects
## Chemical Equilibrium Model: Minteq  
Minteq is a chemical equilibrium software developed by the USEPA; however, it was developed without a graphical user interface (GUI).  Luckily, someone has developed a GUI for Minteq and made it freely available.  It requires Windows.  
[https://vminteq.lwr.kth.se/](https://vminteq.lwr.kth.se/)  
If you would like to learn more about Minteq, visit the EPA website: https://www.epa.gov/ceam/minteqa2-equilibrium-speciation-model.  
