**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_GentooFreeBSD.svg" height="32px"> FreeNAS/FreeBSD : SickGear Install Guide

<hr>
<a name="install"></a>
<h4>Installation</h4>
  
Requirement... ensure `git` is installed into your system via package manager.

1) First to check if Python `pip` is installed...
```
python -m pip --version
```
if the output is a version number and some detail then skip to step 3, otherwise 
pip is not installed so expect a result like `no module named pip` and continue...

2) To install pip,  
IMPORTANT: after upgrading to **Freebsd-12.1 or newer**  
```
pkg install py37-sqlite3
pkg install py37-pip
```
  
3) The following will clone the repository to the target system...
```
cd /usr/local && git clone https://github.com/SickGear/SickGear.git sickgear
```

4) Set perms, update the following commands with the user you wish to run SickGear as,
in this use case, the commands below set user:group perms as **media**
```
chown -R media:media sickgear
```

5) Install SickGear basic dependencies...
```
cd sickgear
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

6) Optional modules for improved performance...
```
pkg install py37-lxml 
```

 
```
pkg install libxslt  
python -m pip install lxml
python -m pip install regex
```

7) Setting up systemd for running...
```
cp /usr/local/sickgear/init-scripts/init.freebsd /usr/local/etc/rc.d/sickgear
```

8) Update the following commands with the user from step 4,
in this use case, the commands below set user/group as **media**...
```
sysrc sickgear_enable=YES
sysrc sickgear_user=media
sysrc sickgear_group=media
```

9) To run SickGear...
```
service sickgear start
```

You can now access SickGear at `http://localhost:8081` (`http://server:8081`)


#### FreeNAS 2019.Dec
  
An issue was raised by a user running SickGear in iocage jail on FreeNAS.  
  
The commit hash number on the about page was "**UNKNOWN**" and therefore, he couldn't update.  

Instead, he was recieving the following error while trying to update.  
  
```
TORNADO :: Error while trying to update: ascii : /usr/local/sickgear/sg-update/SickGear-SickGear-d0ad7b6/gui/slick/images/network/???.png : error 81 : error 84 : ordinal not in range(128)
```
  
The following advised steps solved the problem...  

1) `git` binary is used by SG to display the version number (should never be "unknown") so check access to run `git` in the shell or add the full path to the binary in SG config general/advanced  
2) Make sure the OS locale is set up for unicode or UTF8 (using `setenv`)  
3) (Possibly) install SG from scratch given the installation can't find its own version number  
  
after those steps.. everything worked and the commit number displayed as expected.  
  
***