If you only want to download and use the PADME software, you can obtain the lastest release from the [main repository](https://github.com/PADME-Experiment/padme-fw) hosted on [GitHub](https://github.com/).

From any machine where git is installed give the following command:

    git clone https://github.com/PADME-Experiment/padme-fw <localdir>

If \<localdir\> is omitted, a directory named "padme-fw" is created inside the current directory.

If you want to be able to commit your changes to the software, you must first register to 
[GitHub](https://github.com/), create and register a ssh key (see HowTo guide below for details),
and then apply to join the PADME-Experiment developers team by sending a "request for access" e-mail to emanuele.leonardi@roma1.infn.it specifying the GitHub user name you created.

After the registration is completed, you can get a copy of the PADME software with the command:

    git clone ssh://git@github.com/PADME-Experiment/padme-fw.git <localdir>

A lot of useful information about git can be found in the [NA62 Git HowTo Guide](https://na62-sw.web.cern.ch/sites/na62-sw.web.cern.ch/files/doxygen/githowto.html), which also explains most standard use cases and procedures also adopted by the PADME collaboration.

As stated in the HowTo guide, please make sure to create a new branch based on "develop" and switch to it before making any change to the code.

N.B. In order to run the PadmeDAQ software you need a [CAEN A3818 optical controller](http://www.caen.it/csite/CaenProd.jsp?parent=51&idmod=627) and the [CAENDigitizer](http://www.caen.it/csite/CaenProd.jsp?parent=38&idmod=717) and [CAENComm](http://www.caen.it/csite/CaenProd.jsp?parent=38&idmod=684) libraries installed on your computer.