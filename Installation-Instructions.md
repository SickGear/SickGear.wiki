**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | **Install Guides**
  
[[images/showlist-cartoon-1.jpg]]  
  
## SickGear Installation
  
**Python 3 supported.** That is, any version 3.10.x to 3.14.x, all work.  
  
  
Use one of the following guides to get your SickGear, then check the following "post install" sections...  
  
Tip for new migrating SickBeard users... don't migrate the `cache.db` file.
  
<table>
<tr>
  <th colspan="4">Installation guidance</th>
</tr>
<tr>
  <td><img src="images/Distro_Logo_Windows.svg" height="35px" alt=""> <a href="Install-SickGear-01-Windows">Windows 11, 10</a></td>
  <td><img src="images/Distro_Logo_CentOS.svg" height="35px" alt=""> <a href="Install-SickGear-02-CentOS">CentOS</a></td>
  <td><img src="images/Distro_Logo_Ubuntu.svg" height="35px" alt=""> <a href="Install-SickGear-03-Ubuntu">Ubuntu</a></td>
  <td><img src="images/Distro_Logo_LinuxMint.svg" height="35px" alt=""> <a href="Install-SickGear-09-LinuxMint">LinuxMint</a></td>
</tr>
<tr>
  <td><img src="images/Distro_Logo_Elementary.svg" height="35px" alt=""> <a href="Install-SickGear-08-Elementary">Elementary</a></td>
  <td><img src="images/Distro_Logo_Zorin.svg" height="35px" alt=""> <a href="Install-SickGear-12-Zorin">Zorin</a></td>
  <td><img src="images/Distro_Logo_Debian.svg" height="35px" alt=""> <a href="Install-SickGear-07-Debian">Debian</a></td>
  <td><img src="images/Distro_Logo_Fedora.png" height="35px" alt=""> <a href="Install-SickGear-10-Fedora">Fedora</a></td>
</tr>
<tr>
  <td><img src="images/Distro_Logo_GentooFreeBSD.png" height="35px" alt=""> <a href="Install-SickGear-05-FreeNAS">FreeNAS/FreeBSD</a></td>
  <td><img src="images/Distro_Logo_ArchLinux.svg" height="35px" alt=""> <a href="Install-SickGear-04-Arch-Linux">Arch Linux</a></td>
  <td><img src="images/Distro_Logo_RHEL.svg" height="35px" alt=""> <a href="Install-SickGear-02-RHEL">RHEL</a></td>
  <td><img src="images/Distro_Logo_OpenIndiana.png" height="35px" alt=""> <a href="Install-SickGear-13-Solaris-OpenIndiana">OpenIndiana</a></td>
</tr>
<tr>
  <td><img src="images/Distro_Logo_RPi.png" height="35px" alt=""> <a href="Install-SickGear-11-RaspberryPi">RaspberryPi</a></td>
  <td></td>
  <td></td>
  <td></td>
</tr>

<tr>
  <td><img src="images/Distro_Logo_Synology.png" height="24px" alt="Synology"><a href="Install-SickGear-05-Synology">DSM <sup>7, 6, and 5</sup></a></td>
  <td><a href="Install-SickGear-05-QNAP"><img src="images/Distro_Logo_QNAP.svg" height="14px" alt="QNAP"></a></td>
  <td><a href="Install-SickGear-05-Asustor"><img src="images/Distro_Logo_Asustor.png" height="16px" alt="Asustor"></a></td>
  <td><img src="images/Distro_Logo_Apple.svg" height="35px" alt=""> <a href="Install-SickGear-06-macOS">macOS</a></td>
</tr>
<tr>
  <th colspan="4">Docker/Seedbox installers</th>
</tr>
<tr>
  <td colspan="2" align="center"><a href="https://hub.docker.com/r/sickgear/sickgear"><img src="images/Distro_Logo_Docker.svg" height="22px" alt="Docker"></a></td>
  <td colspan="2" align="center"><a href="https://github.com/liaralabs/swizzin"><img src="images/Distro_Logo_Swizzin.png" height="23px" alt="Swizzin"></a></td>
</tr>

</table>
  
Guides and packages donated by kind souls; clinton-hall (Asustor, QNAP), ItsMike (Synology), elgallo (OS X), chopnblok and alazare619 (Arch Linux), stepjohn (Ubuntu), zanaga (CentOS), thanks guys. Further thanks for pointing out improvements; sund00bie (Arch Linux), kaotix (Windows).

  
  
Warning about text based browsers: SickGear is designed to run with modern graphical browsers like Firefox, Chrome, Edge and IE. It is known that text based browsers (i.e. `w3m`) prevents SG from starting unless its console output is redirected (tip: to a file in order not to forfeit startup messages).
  
  
## Post installation
  
After installing SickGear, you may want to set up a client to interact directly with it.  
   
**Important**: SickGear will **_not_** process files if the completed downloads path in the `Media process` settings is set to be anywhere inside a show root directory set in `General` settings. Those episodes will remain as status "Snatched" for the safekeeping of your files.

Integrate...  
* [Usenet clients](Install-SickGear-80-Extras) NZBGet/SABnzbd  
  The advantages of setting this up are that; the client ...  
  1) notifies SG exactly _what_ files to process and _when_, instead of SG scanning at intervals    
  2) can notify SG when a transfer fails and SG will automatically send a replacement  

* [Torrent clients](Install-SickGear-90-Torrent-Clients) Windows/Linux  
  The advantages of setting this up bring system performance gains  
  
* [Flare Solverr](Install-SickGear-82-CF-Solve) for connecting to providers behind Cloud Flare
  
* [Secure connections from Kodi](Install-SickGear-81-Media-Apps) using a self-signed SickGear certificate  
  Simple guidance for more established use  
  
Other stuff...  
  
* About [settings and use tips](SettingsAndUse) from questions asked in IRC support
* Advanced use [NGiNX reverse proxy](Install-SickGear-801-NGiNX)
  
To scan a folder containing already processed media and meta files...  

* Use `"Import (existing shows)"` in the last menu with the tools image  

for non pre-processed files, use the `Manage/"Process Media"` menu function.
  
  
## Post install speedups  
Some Python libraries have OS native binaries that give improved performance, install with...  
* `cd <SG installdir>`
* `python -m pip install -r requirements.txt` (updates Cheetah)  
* `python -m pip install -r recommended.txt` (adds various modules including some for performance)  
  
Debian based Linux users may need to use the follow if the above fails...   
* `sudo apt-get install python-lxml python3-lxml`  
... Or build from source, the Linux way.  
  
  
## Post install pretty and useful UI (Calendar Style)
Years later, some people still don't know the neat looking SG ui..
  
Yes, you sure can have your cake and eat it...  
  
<img src="images/cake.png" width="400px" alt="">  
  
there's more...
  
1. Browse Config menu /General/interface tab
2. Set 'Use as default home page' = Daily Sch. (aka 'Episodes')  
3. Set 'Maximum fanart image files' = 10
4. Do Save
5. Browse to menu Shows... select 'Daily Schedule' (aka 'Episode View')
6. Select Drop down Layout = Day by Day  

After the "Daily show update" runs (default 3am unless changed or forced via menu /Manage/Show Processes), the Calendar style layout will backdrop contextual dynamic fanarts. The display show page will be pretty, and the bottom panel button on the lower right side, cycles view types, try "ProView II".

#### The Fanart feature on display show page

https://github.com/SickGear/SickGear/assets/1459670/a20e7fb3-4e4c-4ed7-acaa-f10babeac2a9

<hr>
