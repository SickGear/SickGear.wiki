**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | **Install Guides**

[[images/showlist-cartoon-1.jpg]]

## SickGear Installation

**Python 3.11 to 3.15 is supported**, that is any version from 3.11.0 to 3.15.3.

Use one of the following guides to get SickGear, then check the "Post installation" sections below.

Tip for users migrating from SickBeard: do not migrate the `cache.db` file.

<table>
<tr>
  <th colspan="4">Installation guidance</th>
</tr>
<tr>
  <td width="25%"><img src="images/Distro_Logo_Windows.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-01-Windows">Windows 11, 10</a></td>
  <td width="25%"><img src="images/Distro_Logo_CentOS.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-02-CentOS">CentOS</a></td>
  <td width="25%"><img src="images/Distro_Logo_Ubuntu.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-03-Ubuntu">Ubuntu</a></td>
  <td width="25%"><img src="images/Distro_Logo_LinuxMint.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-09-LinuxMint">LinuxMint</a></td>
</tr>
<tr>
  <td><img src="images/Distro_Logo_Elementary.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-08-Elementary">Elementary</a></td>
  <td><img src="images/Distro_Logo_Zorin.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-12-Zorin">Zorin</a></td>
  <td><img src="images/Distro_Logo_Debian.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-07-Debian">Debian</a></td>
  <td><img src="images/Distro_Logo_Fedora.png" height="35px" align="middle" alt=""> <a href="Install-SickGear-10-Fedora">Fedora</a></td>
</tr>
<tr>
  <td><img src="images/Distro_Logo_GentooFreeBSD.png" height="35px" align="middle" alt=""> <a href="Install-SickGear-05-FreeNAS">FreeNAS/FreeBSD</a></td>
  <td><img src="images/Distro_Logo_ArchLinux.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-04-Arch-Linux">Arch Linux</a></td>
  <td><img src="images/Distro_Logo_RHEL.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-02-RHEL">RHEL</a></td>
  <td><img src="images/Distro_Logo_OpenIndiana.png" height="35px" align="middle" alt=""> <a href="Install-SickGear-13-Solaris-OpenIndiana">OpenIndiana</a></td>
</tr>
<tr>
  <td><img src="images/Distro_Logo_RPi.png" height="35px" align="middle" alt=""> <a href="Install-SickGear-11-RaspberryPi">RaspberryPi</a></td>
  <td><img src="images/Distro_Logo_Apple.svg" height="35px" align="middle" alt=""> <a href="Install-SickGear-06-macOS">macOS</a></td>
  <td></td>
  <td></td>
</tr>
<tr>
  <th colspan="4">NAS packages</th>
</tr>
<tr>
  <td align="center"><a href="Install-SickGear-05-Synology"><img src="images/Distro_Logo_Synology.png" height="24px" align="middle" alt="Synology"></a> <a href="Install-SickGear-05-Synology">DSM <sup>7, 6 and 5</sup></a></td>
  <td align="center"><a href="Install-SickGear-05-QNAP"><img src="images/Distro_Logo_QNAP.svg" height="16px" alt="QNAP"></a></td>
  <td align="center"><a href="Install-SickGear-05-Asustor"><img src="images/Distro_Logo_Asustor.png" height="18px" alt="Asustor"></a></td>
  <td></td>
</tr>
<tr>
  <th colspan="4">Docker, Snap and seedbox installers</th>
</tr>
<tr>
  <td align="center"><a href="https://hub.docker.com/r/sickgear/sickgear"><img src="images/Distro_Logo_Docker.svg" height="24px" alt="Docker"></a></td>
  <td align="center"><a href="https://snapcraft.io/sickgear"><img src="images/Distro_Logo_Snap.svg" height="35px" align="middle" alt=""></a> <a href="https://snapcraft.io/sickgear">Snap</a></td>
  <td align="center"><a href="https://github.com/swizzin/swizzin"><img src="images/Distro_Logo_Swizzin.png" height="24px" alt="Swizzin"></a></td>
  <td></td>
</tr>
<tr>
  <td colspan="4" align="center">Snap install: <code>sudo snap install sickgear</code></td>
</tr>
</table>

Guides and packages donated by kind souls: clinton-hall (Asustor, QNAP), ItsMike (Synology), elgallo (OS X), chopnblok and alazare619 (Arch Linux), stepjohn (Ubuntu), zanaga (CentOS), thanks guys. Further thanks for pointing out improvements: sund00bie (Arch Linux), kaotix (Windows).

**Text based browsers:** SickGear is made for graphical browsers such as Firefox, Chrome and Edge. A text based browser (e.g. `w3m`) as the system default browser stops SickGear from starting unless its console output is redirected, for example to a file so the start up messages are kept.

## Post installation

After installing SickGear, you may want to set up a client to work directly with it.

**Important**: SickGear will **_not_** process files if the completed downloads path in the `Media process` settings is anywhere inside a show root folder set in `General` settings. Those episodes stay at status "Snatched" to keep your files safe.

Integrate...

* [Usenet clients](Install-SickGear-80-Extras) NZBGet/SABnzbd. The advantages of setting this up are that the client
  1. tells SickGear exactly _what_ files to process and _when_, instead of SickGear scanning at intervals
  2. tells SickGear when a download fails, and SickGear sends a replacement
* [Torrent clients](Install-SickGear-90-Torrent-Clients) Windows/Linux, for better system performance
* [FlareSolverr](Install-SickGear-82-CF-Solve) for connecting to providers behind Cloudflare
* [Secure connections from Kodi](Install-SickGear-81-Media-Apps) using a self-signed SickGear certificate

Other stuff...

* About [settings and use tips](SettingsAndUse) from questions asked in support
* Advanced use, [NGiNX reverse proxy](Install-SickGear-801-NGiNX)

To scan a folder containing already processed media and meta files, use `Import (existing shows)` in the last menu (the tools image). For files not yet processed, use the `Manage` > `Process Media` menu.

## Post install speedups

Some Python libraries have native binaries that give better performance. Install them with the Python that runs SickGear (in its virtual environment, if you use one):

```sh
cd <SickGear install folder>
python3 -m pip install -r requirements.txt
python3 -m pip install -r recommended.txt
```

`requirements.txt` updates Cheetah, `recommended.txt` adds modules for performance and other uses. On Windows, use `python` in place of `python3`.

If `lxml` fails to build on a Debian based Linux, install the system package instead, or build it from source the Linux way:

```sh
sudo apt-get install python3-lxml
```

## Post install pretty and useful UI (Calendar Style)

Years later, some people still don't know the neat looking SickGear UI.

Yes, you sure can have your cake and eat it...

<img src="images/cake.png" width="400px" alt="">

There's more...

1. Browse to Config menu, General, Interface tab
2. Set 'Use as default home page' = Daily Sch. (aka 'Episodes')
3. Set 'Maximum fanart image files' = 10
4. Save
5. Browse to the Shows menu, select 'Daily Schedule' (aka 'Episode View')
6. Select the drop down Layout = Day by Day

After the "Daily show update" runs (3am by default, unless changed or started from the menu Manage, Show Processes), the Calendar style layout shows matching fanart behind each show. The display show page will be pretty, and the button in the lower right of the bottom panel cycles view types, try "ProView II".

#### The Fanart feature on display show page

https://github.com/SickGear/SickGear/assets/1459670/a20e7fb3-4e4c-4ed7-acaa-f10babeac2a9

<hr>
