**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_ArchLinux.svg" height="32px"> Base Arch Linux install : SickGear Install Guide  
  
* Method 1: [Install manually - 2026](#install)  
* Method 2: [Install using Snap](#snap)  
* Method 3: [Install manually - old](#install-old)  
  
<hr>
<a name="install"></a>
<h4>Method 1: Install manually - 2026</h4>


This guide will help you install SickGear into your `/home/username` path.

Uses Arch's package manager to install Python and pip (Python's package installer) system-wide. The sudo elevates to root for the install.
```
sudo pacman -S python python-pip
```

Download the full SickGear source code repository from GitHub into a new folder called `SickGear` in your current directory.
```
git clone https://github.com/SickGear/SickGear.git
```

Move into the newly cloned folder so subsequent commands run in the right context.
```
cd SickGear
```

Creates an isolated Python virtual environment in a subfolder also called `venv`. This is important, it means any installed packages won't pollute your system-wide Python and won't conflict with other projects.
```
python -m venv venv
```

Activate this virtual environment. After this, python and pip commands use the isolated venv versions, not your system Python. Your terminal prompt usually changes to show (venv) as a visual indicator.
```
source venv/bin/activate
```

Use SickGear's `requirements.txt` file to install dependant Python libraries into the active venv.
```
pip install -r requirements.txt
```

Launch SickGear by running its main entry point script.
```
python sickgear.py
```

We will now create a full systemd service so this can be managed by `systemctl`

Create/edit the following file `/etc/systemd/system/sickgear.service`

Then copy and paste the below, ensure to adjust username and usergroup throughout the file

```
[Unit]
Description=SickGear
After=network.target

[Service]
Type=simple
User=username
Group=usergroup
WorkingDirectory=/home/username/SickGear
ExecStart=/home/username/SickGear/venv/bin/python /home/username/SickGear/sickgear.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Reload system manager
```
sudo systemctl daemon-reload
```

Enable SickGear Service and start now
```
sudo systemctl enable --now sickgear
```

Check SickGear is running
```
sudo systemctl status sickgear
```
To check the logs to see if anything went wrong
```
journalctl -u sickgear -f
````

Thanks to chopnblok for donating this 2026 guide.

<hr>
<a name="snap"></a>
<h4>Method 2: Install using Snap</h4>

  
1) Install Snap...  
    * `git clone https://aur.archlinux.org/snapd.git`
    * `cd snapd`  
    * `makepkg -si`  
    * `sudo systemctl enable --now snapd.socket`  
    * `sudo ln -s /var/lib/snapd/snap /snap`  
  
      Either log out and back in again, or restart your system, to ensure snap's paths are updated.  

2) Install and run SickGear (you **_must_** `sudo`)...  
    * `sudo snap install sickgear`  
    * `sudo /snap/bin/sickgear` (use **`which sickgear`** to find path, e.g. `/snap/bin/sickgear`)  

SickGear will exit with a data directory write permission fail message if you do not use `sudo`
  
  
All done, you can access SickGear at http://localhost:8081  
  
<hr>
<a name="install-old"></a>
<h4>Method 3: Install manually</h4>
  
  
# This guide is outdated (2023), SG is now Py3 only
## Please contact us if you can update this guide
  
  
1) **If using a new installed Arch,** as root user, install sudo. **Otherwise, skip to step 2**
```
$ pacman -S sudo
```
2) Update the system
```
$ sudo pacman -Syu
```
3) Install required dependencies (NOTE: cheetah needs to be CT3, python 2 needs to be python3)
```
$ sudo pacman -S python-cheetah git python2
```
4) As root or normal account with sudo rights, create a system user to run SickGear under
```
$ sudo useradd -r -U -s /usr/bin/nologin sickgear
```
5) Create install directories, and clone repository to the install path, in this case **/opt/sickgear/app/**<br>
```
$ sudo mkdir -p /opt/sickgear/app
$ sudo mkdir -p /opt/sickgear/data
$ sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
```
6) Set up folder permissions
```
$ sudo chown -R sickgear:sickgear /opt/sickgear
$ sudo chmod -R 755 /opt/sickgear
```

Finally, start SickGear (NOTE: python 2 needs to be python3)
```
$ sudo -u sickgear python2 /opt/sickgear/app/sickgear.py -q --daemon --nolaunch --datadir=/opt/sickgear/data  
```
(Note: python3 users must explicitly specify `<path_to>/python3` binary to run SickGear)
    
    
##### You should be able to access SickGear at http://localhost:8081
  
<br>
  
**Extra, extra... to make SickGear start at system boot up**  
1) Copy the included unit file to the systemd directory
```
$ sudo cp /opt/sickgear/app/init-scripts/init.systemd /etc/systemd/system/sickgear.service  
```
**[*Optional*]** If not using default *"sickgear"* user and group names, edit the unit file and modify `User=` and `Group=` under the [Service] stanza to your personal preference using...<br>`$ sudo nano /etc/systemd/system/sickgear.service`  
<br>
2) Make sure SickGear is not running, use the "Shutdown" item in the top right menu of the ui  

3) Install the startup service
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable sickgear
```
4) Run the service
```
$ sudo systemctl start sickgear
```
All done, you can access SickGear at http://localhost:8081

##### To stop the service
```
$ sudo systemctl stop sickgear
```
or use the "Shutdown" item in the top right menu of the ui  
  
Thanks to alazare619 for donating this method 3 guide.
  
***
