**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_QNAP.svg" height="22px" alt="QNAP"> : Package 516 (version 0.21.3) deprecated
  
## WARNING: This package is not recommended for use (2023 Feb 14)  

## TIP: Uninstall 516 (0.21.3) and use the Official SickGear package  

  
In the end, the unofficial 516 package worked on QNAP 4 and survived QNAP 5 until QTS 5.0.0.2131.  
The 516 package failed to start due to new security permissions on QTS 5.0.1.2145 and newer.  
  
But the 516 (0.21.3) package was _never_ ideal with many additional steps needed to correct what that package failed to include, and sadly, the package maintainer could not be reached.  
  
Thankfully, Clinton-hall helped, contributing a solid [Official SickGear package](Install-SickGear-05-QNAP) to the QNAP community, and deserves **_maximum respect_**!
<br>
<br>
<hr>
  
#### The following is for left here historical purposes.
  
The base QNAP package installation is mostly complete, but is missing available crucial new fixes. 
To enable the ability to update to the latest SickGear releases and get changes, 
then be sure to follow the _Post install steps_ after the following step...  
  
1) install the [SickGear package](https://qnapclub.eu/en/qpkg/516) (0.21.3 from Jan 12, 2020) at QnapClub  --  [Howto Guide](https://qnapclub.eu/en/howto/1)  
  
As of Jun 23, 2022, the latest available SG release is 0.25.36. Critical updates are missing in the base QNAP package; do the following post install steps...  
  
#### Post install steps...

The above QNAP package installation is mostly complete, however, to fully access SickGear repo features available inside the UI, your QNAP SG installation must be cloned in order to link Github.  
  
1) Stop SickGear in the App Centre
2) If you don't have git installed, install [QGit](https://qnapclub.eu/en/qpkg/197) from QnapClub (See [Howto Guide](https://qnapclub.eu/en/howto/1) to add the repo)
3) Under SSH, go to SickGear base folder... `cd /share/CACHEDEV1_DATA/.qpkg/SickGear`
4) Move (rename) the `./SickGear` app install folder to a backup e.g. `mv ./SickGear SickGear.old`
5) Clone SickGear using `git clone https://github.com/SickGear/SickGear.git` (You may need a github account)
6) Restore any manual changes at `SickGear.old/autoProcessTV/autoProcessTV.cfg` to `.qpkg/SickGear/SickGear/autoProcessTV/autoProcessTV.cfg`  
7) Start SickGear in the App Centre
8) Open SickGear webpage using App Centre Icon
  
Important:  
* Expect a new folder `.git` inside `.qpkg/SickGear/SickGear` - this means all SG features are available  
* For the post install speedups make sure to use the Python and `pip` that comes with SickGears virtualenv, that is ... `.qpkg/SickGear/bin/python`  
  
Note about updates:  It has been reported that apps may lose their settings when updating via QNAP, this includes SG. However, SG updates just fine using the internal SG app updater.  QNAP still flags SG as update available even when using the internal SG updater - so be careful - at any time you can use the SG menu item "Check for Updates" to see if an update is **really** available.
  
It is reported that the package update manager (as expected) in QNAP fails for Scandir/Levenstein, these are optional packages not to worry about. If someone works out how to build these on QNAP, then we can add guidance here. 
  
Thanks to Qoolbox, jc and cris for making the QNAP package possible.  
Thanks to IvoPo and Bsunshine18 for help with QNAP Wiki.  
