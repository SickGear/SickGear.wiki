**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_QNAP.svg" height="22px" alt="QNAP"> : SickGear Install Guide
  
* Method 1: [Install using the Official package](#package)  
* Method 2: [<del>Install the old way</del>](Install-SickGear-05-QNAP-old) (this package is deprecated)  
  
<hr>
<a name="package"></a>
<h3>Method 1: Install using the Official package</h4>
  
**2023 Sep 21** Summary...
  
This is the official SickGear package for QNAP.  
  
It fetches the latest SickGear release source from GitHub to install and run with Python.  
  
SickGear can notify of available updates if enabled at config/General/Misc/Updates  
  
  
### Install
  
1. Install required Entware-std from [QNAP Club Store](https://qnapclub.eu/en/qpkg/556) or [MyQNAP](https://www.myqnap.org/product/entware-std/)  
2. Install this [SickGear package 3.29.10 for QNAP](https://raw.githubusercontent.com/wiki/SickGear/SickGear/install_sickgear_qnap_3.29.10.qpkg) (sha-1:`016b7886a59f4efc5aef2935e2647a4acecf88c0`)  
3. Start SickGear in the App Centre  
4. Open SickGear webpage using App Centre Icon  
  
Many thanks to Clinton Hall for making this 3.29.10 package for the QNAP community.  

This 3.29.10 package has been tested on QNAP 5 (on 5.1.1.2491, 5.0.1.2425, and 5.0.0.2131).  
  <br>  
<hr>  
  
**2023 Feb 14**  
  
For older systems (the following is reported **not** working on 5.0.1.2425+):  
[SickGear package 3.0.2 for QNAP](https://raw.githubusercontent.com/wiki/SickGear/SickGear/install_sickgear_qnap_3.0.2.qpkg) (sha-1:`0b08f97966f298fa8c7e1f43595c13ffa664ac61`)  

This 3.0.2 package has been tested on QNAP 4 and 5 (on 5.0.1.2277, and 5.0.0.2055).  
<hr>
  
Note about updates:  It has been reported that apps may lose their settings when updating via QNAP, this includes SG. However, SG updates just fine using its own internal updater feature.  QNAP may still flag SG as _update available_ even when using the internal SG updater - so be careful - at any time you can use the SG menu item "_Check for Updates_" to see if an update is **really** available.
  
