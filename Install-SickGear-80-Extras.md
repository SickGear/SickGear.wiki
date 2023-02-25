**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <
  
  
Setting up...  
* [NZBGet and SG](#nzbget) for instant processing, and failed download handling  
* [SABnzbd and SG](#sabnzbd) for instant processing, and failed download handling 


<hr>
<a name="nzbget"></a>
  
#### Setting up NZBGet and SG

Follow the steps in `\autoProcessTV\SickGear-NG\INSTALL.txt` under the SG folder to get...  
  
Python 3 is fully supported.  
  
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/screenies/nzbget-ext.png" alt="">
  
  
What to expect with Failed Download Handling...  
  
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/screenies/nzbget-fdh.png" alt="">
  
  
<hr>
<a name="sabnzbd"></a>
  
#### Tips for setting up SABnzbd and SG

The existing well documented installation for SABnzbd and SB still work, however, to recap...
 
This is rough guidance, read between the lines to piece this together...

1) Copy `\autoProcessTV\autoProcessTV.cfg.sample` as `\autoProcessTV\autoProcessTV.cfg` under SG install dir, and edit the copied config file with a text editor as required for your set up

2) In SABnzbd, set _config/folders/Scripts Folder_ to `\autoProcessTV` under the SG install dir  

3) In SABnzbd config/categories, for _tv_, click on the script drop down and select sabToSickGear.py
(add category `tv` if none exists)  
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/screenies/sabnzbd-cats.png" alt="">
  
4) In SG, enable Failed Downloads at _/config/Media Process_ - then follow the tips there (old SG = _/config/postProcessing/_)  
  
  
If you cannot do the above best practice and must use a location other than the SG install dir then copy files, `sabToSickGear.py`, `autoProcessTV.py`, `autoProcessTV.cfg` to SABnzbd PP Scripts Folder, however, understand that you will forfeit automatic updates to these file. If you are using a `venv`, or a SABnzbd Docker that cannot see SG, then you must install package `Requests` with `pip` into that env to run the scripts local to SABnzbd. Finally, continue above at step 3.  
  
  
2020.Oct.19

It is recommended to switch to `sabToSickGear.py` for any system using `sabToSickBeard.py`. The difference is that `sabToSickGear.py` will use Python3 via `python` on a system that has both py2 and py3, the old will remain hardcoded `python2`.
  
2020.Aug.12

Due to a couple of reports, the `Failed Download Handling` feature was retested today with <del>both the master release of SABnzbd 2.3.9 (8f21533) under Python 2.7.18, and</del> the master 3.0.0 (0087940) under Python 3.9.x. 
It was confirmed that the setting "Post-Process Only Verified Jobs" listed in the SG help text for failed download handling was removed in SAB3+, it is hoped that SABnzbd runs scripts for all outcomes whether a task fails or succeeds. 
A test to verify that a failure in SABnzbd is reported back to SG so that it can search for another, proved a success. However, reports suggest that a specific type of error in SABnzbd is not passing a failure message back to SG, and if this is spotted, then please raise that as an issue over at the SABnzbd issue tracker.
  
What to expect with Failed Download Handling...  
  
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/screenies/sabnzbd3-fdh.png" alt="">
  
  
---

  