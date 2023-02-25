**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_Synology.png" height="26px" alt="Synology"> <sup>7, 6, and 5</sup> : SickGear Install Guide
  
* Method 1: [Install using package](#package)  
* Method 2: [Install the old way](#syno-old) (this method will not work for DSM7+) 
  
<hr>
<a name="package"></a>
<h3>Method 1: Install using package</h4>
  
**2023 Feb 25** Summary...
  
These packages fetch the latest SickGear release source from GitHub to install and run with Python.  
  
Updates for SickGear can be tuned using its config/General/Misc/Updates view.  
  
Please open an issue to highlight **any** documentation error.
  
  
### Packages
  
* "[SickGear DSM 7](https://raw.githubusercontent.com/wiki/SickGear/SickGear/install_sickgear_dsm_7.spk)" package 1.10 for DSM 7.0-40000 or higher (sha-1:`eff94fd6e6c0efcfc4af4b7f7c55d3d74f6a2b63`)
* "[SickGear DSM 6](https://raw.githubusercontent.com/wiki/SickGear/SickGear/install_sickgear_dsm_6.spk)" package 1.11 for DSM 6.0 or DSM 5.0 (sha-1:`676684673198c96fe84da93ef1c92069cef8a330`)   
  
### Install DSM 7
  
1. Install [Git](https://synocommunity.com/package/git) from the SynoCommunity repository. Tip: [List of architecture per Synology model](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model)  
2. Install downloaded package for SickGear DSM 7  
    1. Log into Synology NAS  
    2. Open Package Center  
    3. Select "Manual Install"  
    4. Browse for install file and click Next  
    5. Accept the agreement for Third Party Packages  
    6. Verify install settings and click Done  
  
3. Set permissions for the downloads and media folders  
    1. Open Control Panel  
    2. Open Shared Folders  
    3. Click on Download folder  
    4. Click Edit  
    5. Click Permissions  
    6. In drop-down box, select `System internal user`  
    7. Find user `sickgear`  
    8. Tick Read/Write box for `sickgear` user  
    9. `Download` folder complete; repeat steps 3-8 for media content folders  
  
4. If using `sabToSickGear.py` in sabnzbd, change perms of `/autoProcessTV` and `/lib` under the sickgear app folder to 755

Many thanks to earthmonkey419.  
  
#### About DSM 7 permissions  
  
* Permissions must be granted via the `System internal user` -> `sickgear` to the share where your downloader stores files, and/or
if you use the SickGear Media Process feature; then the share where files are to be located must also be granted permissions to the same `sickgear` user
* Finally, if you have existing folders and files on an existing share, do not forget to grant permissions *recursively* to the same _sickgear_ user using FileStation, see; [DSM 7 migration and How to grant permissions for applications](https://github.com/SynoCommunity/spksrc/wiki/Permission-Management#dsm-7-migration)
  
After the package is installed and permissions granted, run and then access SickGear at **`<the-syno-IP>:7081`**  
  
  
### Install DSM 6/DSM 5

1. Install [Git](https://synocommunity.com/package/git) from the SynoCommunity repository. Tip: [List of architecture per Synology model](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model)  
2. Install downloaded package for SickGear DSM 6  

#### About DSM 6/DSM 5 permissions  

* Add the owner of the location where your downloader saves files to the group "sc-download"  
* Add the owner of the location "Completed TV downloads" in SickGear/config/"Media Process" to the group "sc-download"  

After the package is installed and permissions granted, run and then access SickGear at **`<the-syno-IP>:7081`**  
  
  
### Troubleshooting
  
* The Python version shipped with your system should be suitable to run SickGear. However, if SickGear fails to start, do a test in a ssh console by running `python sickgear.py` and if a Python version incompatibility is reported, then install the [Python 3](https://synocommunity.com/package/python311) package found at the SynoCommunity repository  
* Permissions seem a main difference between DSM 6 and 7  
  
  
### Other Notes
 
* DSM allocates HTTP port 7081 to SickGear _during_ installation, and **cannot** be changed afterwards
* Before upgrading to DSM 7, it is recommended to backup SickGear data (see SickGear about page for locations), remove the existing package, upgrade to DSM 7, install the SickGear DSM 7 package, then finally restore your data. If you upgrade and do not backup, the package will try to recover the database and config, but there are no guarantees that this will succeed
  
  
Source BenjV package adapted for SickGear.  
  
  
<hr>
<a name="syno-old"></a>
<h4>Method 2: Install the old way for DSM 6 or lower (deprecated)</h4>
  
  
1. Open the Package Center

2. Go to Settings > General

3. Change the Trust Level to Any Publisher

4. Install Python **3.10.x** or newer

5. Install Git

6. Install using Sickbeard-Custom but with the following options:

    ```
    Fork URL: https://github.com/SickGear/SickGear.git
    Fork branch: main
    ```
  
Thanks to Ztarbox, monkee-ch, & ItsMike.
  
***

Note: A user reported inability to switch branch using the SG config/adv page (they may not have received updates too). If you find this true for you, [follow the steps here](Frequently-Answered-Questions#switch_branch-error) to fix up your local install.
