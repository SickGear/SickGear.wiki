**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

#### Setting up NZBGet and SG

Follow the steps in `\autoProcessTV\SickGear-NG\INSTALL.txt` under the SG folder to get...  
  
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/screenies/nzbget-ext.png" alt="" />
  
---

#### Tips for setting up SAB and SG

The existing well documented installation for SAB and SB still work, however, to recap...
 
This is rough guidance, read between the lines to piece this together...

1) Edit to fit `\autoProcessTV\autoProcessTV.cfg.sample` under the SG folder  

2) In SAB, set config/folders/Post-Processing Scripts Folder to the SG path \autoProcessTV  

3) In SAB config/categories, for tv, click on the script drop down and select sabToSickBeard.py
(you may need to add category tv if it's a new sab config)  
  
4) Enabled Failed Downloads at /config/postProcessing/ and follow the tips there
  
---

#### Unrar 3.0 for Rpi

On Rpi, a user noted issues with unrar where four downloads all seemed to be "corrupt". Turned
out that the version of unrar-free in use was unable to handle the RAR v3.0 format.

1) Ensure that the following line exists in your `/etc/apt/sources.list` (and remove any #):
```
  deb-src http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi
```  
  
2) Run `apt-get update`  
  
3) Install
```
  apt-get build-dep unrar-nonfree
  apt-get source -b unrar-nonfree
  dpkg -i unrar_*_armhf.deb
```
  
---

  