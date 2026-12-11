**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <
<a name="install-windows">
  
## <img src="images/Distro_Logo_Windows.svg" height="32px"> Windows 11, 10

> **Tested on 11 December 2026.** Steps 2 and 3 were run on Windows 11 with Python 3.15.2 in a new virtual environment, standing in for a fresh python.org install, in an ordinary (not Administrator) Command Prompt. SickGear started with `python.exe` and with `pythonw.exe`, and answered on its web port. Not run: the Git and Python installers, `takeown` (needs Administrator), and the startup folder shortcut.

<img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[2]-win.png">  
  
The following 3 step installation guide should take no longer than 10 mins to complete.<img src="images/networkblank.png" width="64px" height="1px" alt="">
#### Requirements..  
* [Git for Windows](https://gitforwindows.org/), click 'Download', scroll down, then choose a 64 or 32 bit exe  
* Official Python 3.14.11 [64 bit](https://www.python.org/ftp/python/3.14.11/python-3.14.11-amd64.exe) / [32 bit](https://www.python.org/ftp/python/3.14.11/python-3.14.11.exe) (SickGear runs on Python 3.11.0 to 3.15.3), save on install host, not a network drive  
  
For newer Python 3 security releases and for Windows 7 compatible releases...  
  
* Unofficial [Python releases](https://github.com/SickGear/SickGear/wiki/FAQ-Windows)  
  
  
<img src="images/networkblank.png" width="64px" height="1px" alt="" />
  
1) Install Git for Windows, note the installation location for the [post 
installation](https://github.com/SickGear/SickGear/wiki/Install-SickGear-01-Windows#post-installation) stage  
Use the default install options **except** the highlighted changes in the following screenshots...  

|Git options to change during installation|
|:---------------------:|
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[1]-git-01.png" /> |
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[1]-git-02.png" /> |
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[1]-git-03.png" /> |  
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[1]-git-04.png" /> |  
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[1]-git-05.png" /> |  
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[1]-git-06.png" /> |  
  
<a title="top" href="#install-windows"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>
  
2) **Skip** to *fresh installation<sup>*</sup>* if Python is not installed.  

	Otherwise, the following steps save existing Python modules to reinstall later and backoff the existing Python install.  
	You must exit everything that uses the existing Python installation, then at a command prompt, copy/paste/enter...  
	The commands on this page are for Command Prompt (cmd.exe). Lines with `&&` do not work in Windows PowerShell 5.1.
  * `md c:\pyold && cd c:\pyold && c:`
  * `py -0p` ...*to list each installed Python version and its folder, e.g.* `-V:3.13  C:\Python313\python.exe`
  * `py -3.13 -m pip list >piplist.txt && type piplist.txt` ... replace "_3.13_" with the version listed. *to save list of existing modules<sup>a1</sup>*
  * `move C:\Python313 C:\Python313_orig` ... replace "_C:\Python313_" with the folder listed. *this creates space for the new install*

    **fresh installation<sup>*</sup>**
  * Install the downloaded Python: tick "Add python.exe to PATH", choose "Customize installation", and on Advanced Options set the install location to `C:\Python314`  

|Python options to change during installation|
|:---------------------:|
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[2]-python.png" /> |
  
* If offered, select "Disable path length limit"
* Select "Close"
* Verify the Python installation, open a new command prompt (**as Administrator**) and copy/paste/enter...
  * `python -V`  ... (Capital V) *and make sure that* the installed Python version is output
  * `python -m pip list` ...*to view current installed modules* 
  
  A fresh install will list python modules (ignore any notice that the pip version is old)...
```
Package Version
------- -------
pip     26.3.1
```
  
* Update the base modules, copy/paste/enter...  
  You **will** get errors and fail if you do not open the command prompt **as Administrator**  
  * `python -m pip install --upgrade pip`
  * `python -m pip install --upgrade setuptools`
  * `python -m pip list` ... *to view current installed modules* 
  
```
Package    Version
---------- -------
pip        26.3.1
setuptools 84.2.1
```  

* Create folders for SickGear application and its data, copy/paste/enter......
  * `md c:\SickGear`
  * `cd c:\SickGear`
  * `md data`
  
* Fetch the application files, copy/paste/enter (**tip**: reboot Windows if the git command is not found)...
  * `git clone https://github.com/SickGear/SickGear`
  
* The next step is required for Windows 10 (perhaps Windows 8+ too),  
otherwise, the "Updates" section in the SickGear config/General page will report "Built-in updates disabled"
  * `takeown /R /F SickGear > nul 2>&1`  
  Note: you will need to do this to your data folder if at a different location
  * `takeown /R /F data > nul 2>&1`  
  
* Install the modules SickGear needs, copy/paste/enter...  
  Without this, SickGear stops at start with "The Python module CT3 (Cheetah) is required"
  * `python -m pip install -r SickGear\requirements.txt`
  * `python -m pip install -r SickGear\recommended.txt` ... *optional, for speed and more features*
  
3) **Note: Do NOT use vbs scripts to start SG**, they're a 100% nonsense, instead simply...  
(Running Python as a Windows service (SCM) is not recommended or supported)  
    
* Create a SickGear shortcut... right click on the desktop, select 'New'/'Shortcut', in 'Location' enter  
  * `<path_to_python_exe>\pythonw.exe C:\SickGear\SickGear\sickgear.py --datadir "C:\SickGear\data"`
    
  Click Next and Finish.   (Tip: You can enter the above in a console window to test - it is that simple).  
    
* Alternatively; if you want to see a SickGear console output window, enter 'Location' above as...  
  * `<path_to_python_exe>\python.exe C:\SickGear\SickGear\sickgear.py --datadir "C:\SickGear\data"` (no 'w')  
  
You replace the above `<path_to_python_exe>` with whatever is relevant to the system.  

Copy the shortcut to your startup folder to auto run each bootup, double click it to run now.
  
Note: 

Nearly done, you can now access SickGear at http://localhost:8081  
  
The status of modules is shown at **config/General/Misc/Updates/Package updates** like in the following image (2025 Dec 8)...  
<img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[0]-updates.png">
  
Once done, you may reference any piplist.txt<sup>a1</sup> for reinstalls.  
  
If SG fails to run, run the above alternate method from a console, the output should guide you to the issue.
  
  
##### Post installation
In SickGear, at page /config/general/advanced set 'Git executable path' to that noted in step 1...  
 E.g. ```C:\Program Files\Git\bin\git.exe``` (i.e. `\Program Files (x86)\` on 32-bit systems
  
  
All Done - now go play  
  
  
  
<a title="top" href="#install-windows"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>
<hr>
  
  
<a name="upgrades-deps">
  
#### Updating packages
  
Note: if the old `python-Levenshtein` is listed, uninstall it as `Levenshtein` is used now...
* `python -m pip uninstall python-Levenshtein`
  
To have SickGear maintain the modules that it uses,   
* **"display message..."** should be enabled at **config/General/Misc/Updates/Package updates**  
<br>  
Otherwise,  
<details>
  <summary>Expand the manual update methods</summary>
<br>  
Every so often, open an Administrator cmd prompt...
  
To see what modules are outdated, copy/paste/enter...  
  * `python -m pip list --outdated`  
  
to update modules, copy/paste/enter...  
  * `python -m pip install -U pip`
  * `python -m pip install -U cryptography`
  
cryptography may also upgrade other modules  
  
Therefore, only the following may need individual upgrades, copy/paste/enter...  
  * `python -m pip install -U CT3`
  * `python -m pip list`
  
And to upgrade any [post install](https://github.com/SickGear/SickGear/wiki/Installation-Instructions#post-install-speedups) speedups that you may be taking advantage of, copy/paste/enter...
  * `python -m pip install -U lxml`
  * `python -m pip install -U Levenshtein`
  * `python -m pip install -U regex`
  
and so on for all modules used by SickGear.  

</details>
    
***