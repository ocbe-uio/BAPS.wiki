# Mac OS X Snow Leopard computers (may also work on later version than 10.6.7, not yet tested)

BAPS 6.0 is now available [here.](https://web.archive.org/web/20200217212111/http://www.helsinki.fi/bsg/software/BAPS/macSnow/BAPS6Mac.zip) BAPS 6.0 for Mac works with the same MCR version as BAPS v5.4, so to make it functional follow the installation instructions below. If you have already previously installed BAPS 5.4, you only need to unzip the software package for BAPS 6.0 and you are ready to go. NB! To launch BAPS 6.0, you need to change the script command from ./run_baps5.sh to ./run_baps6.sh

NB! A bug was discovered in the data pre-processing function of the tandem package hierBAPS and a corrected version (dated August 15 2013) is now downloadable [here](https://web.archive.org/web/20200217212111/http://www.helsinki.fi/bsg/software/BAPS/macSnow/hierBAPSmac.zip). The bug may have affected the clustering results if the alignment contained plenty of gaps or missing values, so it is recommendable to re-do the analysis with the new version. For usage see readme.txt in the folder and the general BAPS 6.0 manual on BAPS main page. hierBAPS requires the same MCR version as BAPS 6.0.

BAPS 5.4 is now available for 64-bit Mac OS Snow Leopard computers. Installation of BAPS 5.4 for Mac OS X is considerably simpler than for previous versions. Just follow the steps below:

1. Download the[ BAPS zip package](https://web.archive.org/web/20200217212111/http://www.helsinki.fi/bsg/software/BAPS/macSnow/baps5_4.zip) to any location on your system.

2. Unzip the package in Finder application by double-clicking it and install the MCR library by double-clicking the MCRInstaller.dmg file.

3. NB!! Accept the default location for the MCR suggested by the installer program. Also, if you have used any earlier version of BAPS on your computer, remove the earlier installation of MCR by drawing it to Trash BEFORE installing the MCR for BAPS 5.4.

4. When the MCR installation is complete, BAPS softaware can always be launched by simply double-clicking the baps5 icon in the Finder application and the software GUI appears. However, if you launch BAPS by double-clicking the icon, log-window displaying program activity status will not appear but only GUI. To access both GUI and log-window start X11 terminal application (Utilities) and navigate to the folder where you unzipped BAPS package. Issue then the command

5. ./run_baps5.sh /Applications/MATLAB/MATLAB_Compiler_Runtime/v713/

6. NB The above command is case-sensitive and there is a space between 'sh' and '/Applications...'

7. NB!! Due to lack of COM server functionality outside Windows systems, Excel data format is not usable on BAPS for Mac. For details on using the other data formats see manual. In particular, the MLST fasta format will be useful option for 'Clusterring with linked loci'.

8. NB If you launched BAPS without the log-window you can use Activity Monitor (Utilities) to see if BAPS is idle or running an analysis. If data files or other inputs are erroneous, BAPS will remain idle instead of running the requested analysis.

BAPS 5.4 contains some new functionality not explained in the manuals for v5.3. An upgrade of the manuals will appear soon. A general manual for BAPS 5.3 is [here](https://web.archive.org/web/20200217212111/http://www.helsinki.fi/bsg/software/BAPS/macSnow/BAPS5_3manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder: [ExamplesDataFormatting.zip](https://web.archive.org/web/20200217212111/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

# Mac OS X on Intel Mac computers

NBBAPS 5.4 and further upgrades will not be available for Mac OS X Tiger (10.4) or Leopard (10.5), please use the[Snow leopard version ](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macSnow)instead.

BAPS 5.3 is now available [here](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/BAPS5_3) and script for launching the software is [here](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/run_BAPS5_3.sh). Setup of the new version is simpler than for the earlier versions. To make BAPS 5.3 functional do the following:

1.In case you have a previous version of the MCR installed on your computer, that must be removed before installing the version 7.11 needed by BAPS 5.3. Download and run the [MCR installer v7.11](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/MCRInstaller.dmg). Simply download the file to any folder and run the installer by double clicking it. NB Don't let Safari browser to open the file automatically, but download it first to some folder and run it using the Finder application! NB ensure that you get the whole file (~138MB) before attempting to use it! When installing the MCR, itâ€™s easiest to choose the Desktop as location.

2. Download the [BAPS 5.3. executable](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/BAPS5_3) and the [script](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/run_BAPS5_3.sh) for setting MCR paths and put them to the same folder on your computer (folder can be chosen freely).

3. BAPS 5.3 is now ready to use by executing the following two commands in the X11 termÃ­nal, while being located in the folder where you placed the files in the previous step (2):

    chmod a+x baps5

    chmod a+x run_baps5.sh

     ./run_baps5.sh /Users/jukkacorander/Desktop/v711

After step 3 the software GUI appears.

Manual for parallel use of BAPS 5.2 software is [here](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml). A general manual for BAPS 5.2 is [here](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/BAPS5_2manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

BAPS 5.2 is now available [here](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/BAPS5_2IntelMac.zip). This version has the same functions as v5.1, but it contains some minor bug fixes, so it is recommended to replace v5.1 by v5.2. If you have used the version 5.1 previously, you DON'T NEED TO RE-INSTALL MCR for BAPS 5.2. You simply replace the old files in your v5.1 folder by the files in the v5.2 archive and launch the software with the same script file as before (for details see below).

BAPS 5.1 for Intel Macs is available [here](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/BAPS5_1IntelMac.zip). For installation, please refer to the instructions given below for the version 5.1, for which a simpler procedure can be used than for BAPS 4.

NB If you have the earlier MCR component (for BAPS 4.X) installed on your computer, that program must be removed before installation of the new MCR version for BAPS 5.X. This means that different generations of BAPS versions cannot be run on the same Mac OS X computer. However, as BAPS 5.X versions will contain all the functionality of versions 4.X, this restriction is relatively unimportant. Notice though that not all new program features are available in case you use old result files from versions 4.X.

To make BAPS 5.1 functional on Mac OS X for Intel Mac computers you need to do the following:

1. BAPS requires the X11 application to be present on your computer. Notice that BAPS 5.1 requires the most recent upgrade of X11 to be installed from Apple'ss website!

2. Use of BAPS requires that you install first a free Matlab runtime component (MRC) of size ~94MB ([download and save to disk without decompressing the archive yet!](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/MCRInstallerIntelMac.zip)). WARNING! Do not use the Safari browser for the download, because it automatically decompresses the archive and does that job wrongly! For instance, use the [Mozilla Firefox browser](https://web.archive.org/web/20200217211309/http://www.mozilla.com/).

3. Note! When new upgrades of the SAME BAPS GENERATION (5.X) become available, you don't need to re-install the runtime component, only replace the software files.

4. To install the MRC to your system, launch the X11 terminal application, locate the downloaded zip-file and install it by using the unzip filename command. For basic Unix commands (these are used in the terminal) for orientating yourself among folders see e.g.[ here ](https://web.archive.org/web/20200217211309/http://www.med.nyu.edu/rcr/rcr/course/unix4.html)(for instance, cd folder_name changes the current folder to the existing subfolder folder_name, and cd .. puts you in the parent folder of the current folder). The unzip command extracts the MRC package and installs to your system a folder /v76 containing the files needed by BAPS. On my system the MRC root folder will by default be: /Users/jukkacorander/v76

5. Download the [BAPS 5.1 software package](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/BAPS5_1IntelMac.zip), put it to any arbitrary folder and unzip the files in the X11 terminal. Download[ this script file](https://web.archive.org/web/20200217211309/http://www.helsinki.fi/bsg/software/BAPS/macIntel/run_BAPS5_1mac.sh) (run_baps5_imac.sh) and put it to the same folder where you extracted the BAPS 5.1 package files.

6. You can now always launch BAPS by running the script file in the X11 application (orient first to the folder containing the file) using the following command, where you replace /Users/jukkacorander/v76 by the MRC root folder in your system:

    ./run_baps5_imac.sh /Users/jukkacorander/v76

If you don't have execution rights available by default, use first this command

     chmod a+x run_baps5_imac.sh

and then the above command. NB put a space between '.sh' and '/Users' in the command!

# Mac OS X on Linux computers

To make BAPS functional on Linux computers you can in principle follow a similar[ procedure as for the Mac OS X system](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/macIntel). BAPS for the Linux environment has been created on a Ubuntu machine.

BAPS 6.0 executable for 64-bit Linux system is available [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS6.0_Linux_64bit.zip). MCR installer v7.10.0.499 (R2010a) is available [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BEBaC/BEBaC_64bit/MCRInstaller_unix_2010a_64bit.bin). NB! A bug was discovered in the data pre-processing function of the tandem package hierBAPS and a corrected version (dated August 15 2013) is now downloadable [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/hierBAPSLinux64bit.tar.gz). The bug may have affected the clustering results if the alignment contained plenty of gaps or missing values, so it is recommendable to re-do the analysis with the new version. For usage see readme.txt in the folder and the general BAPS 6.0 manual on BAPS main page. hierBAPS requires the same MCR version as BAPS 6.0.
NB!! When analyzing really big alignments, hierBAPS may display a warning message about the missing '-v7.3' flag. If this happens, please use [this re-compiled version with the corresponding MCR installer](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/hierBAPS_linux_64bit.zip).(see readme for details)

BAPS 5.4 executable for 64-bit Linux system is available [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS5.4_linux_64bit.zip). MCR installer v7.10.0.499 (R2010a) is available [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BEBaC/BEBaC_64bit/MCRInstaller_unix_2010a_64bit.bin).

BAPS 5.3 executable for 32-bit Linux systems is available [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS5_3). NB BAPS 5.3 has been compiled with a new compiler version and REQUIRES installation of a new Matlab runtime component version (MCR 7.11), which is downloadable for Linux from [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/MCRInstaller.bin). NB Before launching the MCR installer ensure the following system setting (otherwise installer options may not be visible): System>Prefs>Appearance>Visual Effects -- set to "None"!

After installation of MCR 7.11 on your system, BAPS 5.3 is ready for use. The simplest way to launch the program is to first download [this script for setting system paths](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/run_baps5_3.sh) and place it in the same folder as BAPS 5.3 executable. Thereafter, BAPS 5.3 can always be launched by the command:

    ./run_baps5.sh <path to the folder where MCR 7.11was installed>/v711

Manual for parallel use of BAPS 5.3 software is [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml). A general manual for BAPS 5.3 is [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/macSnow/BAPS5_3manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

BAPS 5.1 for 32-bit Linux systems is [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS5_1Linux32.zip). This version of BAPS requires that you install first a free Matlab runtime component of size ~150MB ( [downloadable here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/MCRInstaller2007Linux.zip)). Note! If you have already used an earlier version (4.X), this version of the runtime component is different and needs to be installed to run BAPS 5.X. To set the paths needed by BAPS 5, use either the same approach as described below for the BAPS 4 installation, or use directly the script run_baps5.sh by the command ./run_baps5 <mcr_root>, which sets up the necessary paths automatically and launches the program.

BAPS 5.1 for 64-bit Linux systems is[ here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS5_1Linux64.zip). The Matlab runtime component (~218MB) for this version is available[ here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/MCRInstaller.bin). The installation procedure is analogous to that of the 32-bit version.

Manual for parallel use of BAPS 5.2 software is [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml). A general manual for BAPS 5.2 is [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/mac%20intel%20computers/BAPS5_2manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

BAPS 4 user manual is[ here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS4manual.rtf).

1. Use of BAPS 4 on Linux requires that you install first a free Matlab runtime component of size ~140MB ([download here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/MCRInstallerLinux.zip)).

2. The BAPS 4 software package itself for Linux is downloadable [here](https://web.archive.org/web/20200217212550/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS4_linux.zip).

3. BAPS is an X11 application, which requires the setup of the following paths, based on tcsh shell commands (in bash one uses export LD_LIBRARY_PATH=<> instead). In the path decription // refers to the complete path for the installed runtime component version.

setenv LD_LIBRARY_PATH
    <mcr_root>/<ver>/runtime/glnx86:
    <mcr_root>/<ver>/sys/os/glnx86:
    <mcr_root>/<ver>/sys/java/jre/glnx86/jre1.5.0/lib/i386/

native_threads:
    <mcr_root>/<ver>/sys/java/jre/glnx86/jre1.5.0/lib/i386/server:
    <mcr_root>/<ver>/sys/java/jre/glnx86/jre1.5.0/lib/i386:
    <mcr_root>/<ver>/bin/glnx86:

setenv XAPPLRESDIR <mcr_root>/<ver>/X11/app-defaults

# Windows 7

BAPS 6.0 for 64-bit Windows 7 systems is now available (latest upgrade on May 12th 2013) [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/win7/baps6.exe). This Windows version requires installation of Matlab runtime component (MCR) v7.17, which is downloadable from [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/win7/MCR2012a/MCRInstaller.exe). Depending on your computer setup, MCR may additionally require installation of [this Windows SDK and .NET framework](https://web.archive.org/web/20200216204119/http://www.microsoft.com/en-us/download/details.aspx?id=8279). NB! A bug was discovered in the data pre-processing function of the tandem package hierBAPS and a corrected version (dated August 15 2013) is now downloadable [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/win7/hierBAPSwin7.zip). The bug may have affected the clustering results if the alignment contained plenty of gaps or missing values, so it is recommendable to re-do the analysis with the new version. For usage see readme.txt in the folder and the general BAPS 6.0 manual on BAPS main page. hierBAPS requires the same MCR version as BAPS 6.0.

BAPS 5.4 for 64-bit Windows 7 systems is now available [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/win7/BAPS5_4_win64.exe). To make BAPS executable functional install first the Matlab runtime component version (MCR 7.13), which is downloadable from [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/win7/MCRInstaller.exe). Note! If your computer does not have a 64-bit C++ compiler installed (Visual Studio 2008 SP 1), it is necessary to download and install the following[update from Microsoft](https://web.archive.org/web/20200216204119/http://www.microsoft.com/download/en/details.aspx?displaylang=en&id=15336) before installing the MCR (if the link doesn't work, [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/win7/vcredist_x64.exe) is a local copy of the installer file). NB boot your computer after installing MCR, otherwise BAPS might not launch correctly!

BAPS 5.4 contains some new functionality not explained in the manuals below. An upgrade of the manuals will appear soon.

Manual for parallel use of BAPS 5.3 software is [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml). A general manual for BAPS 5.3 is [here](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/macSnow/BAPS5_3manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200216204119/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

# Windows Vista

The 32-bit versions of BAPS available for XP/W2K (see [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/winxp).) work in Vista as well.

NB BAPS 5.4 and further upgrades will not be available for 64-bit Vista, please use the [Windows 7 version](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/win7) instead.

BAPS 5.3 for 64-bit Windows systems is now available [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/winvista/BAPS5_3_win64.zip). The upgrade offers minor bug fixes, primarily for graphics, that have been reported by users. NB BAPS 5.3 has been compiled with a new compiler version and REQUIRES installation of a new Matlab runtime component version (MCR 7.11), which is downloadable from [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/winvista/MCRInstaller.exe). NB boot your computer after installing MCR, otherwise BAPS might not launch correctly!

Manual for parallel use of BAPS 5.3 software is [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml). A general manual for BAPS 5.3 is [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/macSnow/BAPS5_3manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

BAPS 5.2 for 64-bit Vista is now available [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/winvista/BAPS5_2_win64.zip). This version has the same functions as v5.1, but it contains some minor bug fixes, so it is recommended to replace v5.1 by v5.2. If you have used the version 5.1 previously, you DON'T NEED TO RE-INSTALL MCR for BAPS 5.2 (for details see below).

BAPS 5.1 for 64-bit systems with Vista is downloadable [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/winvista/BAPS5_1_Vista64.zip). This version of BAPS requires that you install first a free Matlab runtime component (MCR) of size ~196MB ([downloadable here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/winvista/MCRInstallerVista.exe)). Note! If your computer does not have a C++ compiler installed, it may be necessary to download and install the following update from Microsoft (update program for 64-bit computers) before installing the MCR. On some systems the installation of the MCR will otherwise be terminated abruptly. Warning! If you already have Matlab installed on your computer, the runtime component should not be installed under the matlab-path, but can be otherwise put anyw[here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml) in the system.

Manual for parallel use of BAPS 5.2 software is [here](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/mac%20intel%20computers/BAPS5_2manual.pdf). A general manual for BAPS 5.2 is here. The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200217213016/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

# Windows XP

BAPS 6.0 for 32-bit Windows XP systems is now available [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/baps6_x86.exe). This Windows version requires installation of Matlab runtime component (MCR) v7.17, which is downloadable from [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/MCRInstaller_winxp_2012a.exe). Depending on your computer setup, MCR may additionally require installation of [this Windows SDK and .NET framework](https://web.archive.org/web/20200217175814/http://www.microsoft.com/en-us/download/details.aspx?id=8279). The tandem package hierBAPS is downloadable [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/hierBAPSwinXP.zip). For usage see readme.txt in the folder and the general BAPS 6.0 manual on BAPS main page. hierBAPS requires the same MCR version as BAPS 6.0.

BAPS 5.4 for 32-bit Windows systems is now available [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/BAPS5_4_x86.exe). In case you have used version 5.3 earlier, BAPS 5.4 can be used directly without further system configuration. Otherwise you need to install the MCR from the link below (same as for version 5.3).

BAPS 5.4 contains some new functionality not explained in the manuals for v5.3. An upgrade of the manuals will appear soon.

BAPS 5.3 for 32-bit Windows systems is still available [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/BAPS5_3_x86.zip). The upgrade offers minor bug fixes, primarily for graphics, that have been reported by users. NB BAPS 5.3 has been compiled with a new compiler version and REQUIRES installation of a new Matlab runtime component version (MCR 7.11), which is downloadable from [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/MCRInstaller.exe). NB boot your computer after installing MCR, otherwise BAPS might not launch correctly!

Manual for parallel use of BAPS 5.3 software is [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/BAPS5parallel_manual.shtml). A general manual for BAPS 5.3 is [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/macSnow/BAPS5_3manual.pdf). The examples of data formatting referred to in the manual are in this zipped folder:[ ExamplesDataFormatting.zip.](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/macSnow/ExamplesDataFormatting.zip)

BAPS 5.2 is available [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/BAPS5_2_x86.zip). This version has the same functions as v5.1, but it contains some minor bug fixes, so it is recommended to replace v5.1 by v5.2. If you have used the version 5.1 previously, you DON'T NEED TO RE-INSTALL MCR for BAPS 5.2 (for details see below).

BAPS 5.1 is now available for download ([here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/BAPS5_1_x86.zip)). This version of BAPS requires that you install first a free Matlab runtime component (MCR) of size ~150MB (downloadable [here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/MCRInstaller2007.exe)). Note! If your computer does not have a C++ compiler installed, you may need to download and run either this [program](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/vcredist_x86.exe)) (for 32-bit computers) or this [program](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/vcredist_x64.exe) (for 64-bit computers) before installing the MCR. Otherwise the installation of the MCR can be terminated abruptly. Note! If you have already used an earlier version (4.X), this version of MCR is different and needs to be installed to run any version in the series BAPS 5.X. Warning! If you already have Matlab installed on your computer, the runtime component should not be installed under the matlab-path, but can be otherwise put anywhere in the system.

BAPS 4 user manual is here. Manuals for the older versions are included in corresponding software packages.

BAPS Version 4.14 This version of BAPS requires that you install first a free Matlab runtime component of size ~100MB (downloadable[ here](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/linux/BAPS4manual.rtf)). Note! If you have already used an earlier version (4.X), you don't need to re-install the runtime component. Warning! If you already have Matlab installed on your computer, the runtime component should not be installed under the matlab-path, but can be otherwise put anywhere in the system.

[BAPS Version 3.2](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/BAPS3_2_x86.zip) To use this version of BAPS simply download the package and extract to any folder.

[BAPS Version 2.1](https://web.archive.org/web/20200217175814/http://www.helsinki.fi/bsg/software/BAPS/winxp/BAPS2_1_x86.zip) To use this version of BAPS simply download the package and extract to any folder.