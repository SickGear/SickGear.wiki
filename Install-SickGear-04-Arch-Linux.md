**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_ArchLinux.svg" height="32px"> Base Arch Linux install : SickGear Install Guide

> **Tested on 11 December 2026.** Methods 1, 2 and 3 were run step by step on a fresh Arch Linux with systemd, including start at boot for Methods 1 and 3. Each run ended with SickGear up and running, and after a restart of the system the service started SickGear by itself.

* Method 1: [Install manually into your home folder](#install)
* Method 2: [Install using Snap](#snap)
* Method 3: [Install manually as a system user](#install-system)

SickGear needs Python 3.11 to 3.15. Arch's `python` package is a supported version (Python 3.14 in December 2026).

<hr>
<a name="install"></a>
<h4>Method 1: Install manually into your home folder</h4>

This guide will help you install SickGear into your `/home/username` path.

Use Arch's package manager to install Python and git system-wide. The sudo elevates to root for the install.

```bash
sudo pacman -S --needed python git
```

Download the full SickGear source code repository from GitHub into a new folder called `SickGear` in your current directory.

```bash
git clone https://github.com/SickGear/SickGear.git
```

Move into the newly cloned folder so subsequent commands run in the right context.

```bash
cd SickGear
```

Create an isolated Python virtual environment in a subfolder called `venv`. This is important, it means any installed packages won't pollute your system-wide Python and won't conflict with other projects. The venv comes with its own pip.

```bash
python -m venv venv
```

Activate this virtual environment. After this, python and pip commands use the isolated venv versions, not your system Python. Your terminal prompt usually changes to show `(venv)` as a visual indicator.

```bash
source venv/bin/activate
```

Use SickGear's `requirements.txt` file to install dependent Python libraries into the active venv.

```bash
pip install -r requirements.txt
```

Optional, but recommended: install extra libraries that make SickGear faster.

```bash
pip install -r recommended.txt
```

Launch SickGear by running its main entry point script, then browse to http://localhost:8081 to check it works.

```bash
python sickgear.py
```

Press `Ctrl+C` to stop SickGear before you continue, so the service below can use port 8081.

We will now create a full systemd service so this can be managed by `systemctl`.

Create/edit the following file `/etc/systemd/system/sickgear.service`

Then copy and paste the below, and adjust `username` and `usergroup` throughout the file. On Arch, each user has a group with the same name, so `usergroup` is usually your username. Use `id -gn` to show it. A wrong group is not caught until the service starts, and it then fails with `status=216/GROUP`.

```ini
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

```bash
sudo systemctl daemon-reload
```

Enable SickGear Service and start now

```bash
sudo systemctl enable --now sickgear
```

Check SickGear is running

```bash
sudo systemctl status sickgear
```

To check the logs to see if anything went wrong

```bash
journalctl -u sickgear -f
```

All done, you can access SickGear at http://localhost:8081

Thanks to chopnblok for donating this 2026 guide.

<hr>
<a name="snap"></a>
<h4>Method 2: Install using Snap</h4>

1) Install Snap from the AUR. The build needs git and the base-devel tools, and `makepkg` must run as a normal user, not root.

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/snapd.git
cd snapd
makepkg -si
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap
sudo snap wait system seed.loaded
```

The last command waits until Snap is ready, which can take a minute on a new install. Without it, `snap install` can fail with "too early for operation, device not yet seeded".

Either log out and back in again, or restart your system, to ensure snap's paths are updated.

2) Install and run SickGear (you **_must_** `sudo`)

```bash
sudo snap install sickgear
sudo /snap/bin/sickgear
```

Use `which sickgear` to find the path if it is not `/snap/bin/sickgear`.

SickGear will exit with a data directory write permission fail message if you do not use `sudo`.

All done, you can access SickGear at http://localhost:8081

<hr>
<a name="install-system"></a><a name="install-old"></a>
<h4>Method 3: Install manually as a system user</h4>

This method runs SickGear as its own `sickgear` user, with the program in `/opt/sickgear/app` and its data in `/opt/sickgear/data`.

1) **If using a new installed Arch,** as root user, install sudo. **Otherwise, skip to step 2**

```bash
pacman -S sudo
```

2) Update the system

```bash
sudo pacman -Syu
```

3) Install required dependencies

```bash
sudo pacman -S --needed python python-cheetah3 git
```

4) As root or normal account with sudo rights, create a system user to run SickGear under

```bash
sudo useradd -r -U -s /usr/bin/nologin sickgear
```

5) Create install directories, and clone repository to the install path, in this case **/opt/sickgear/app/**

```bash
sudo mkdir -p /opt/sickgear/app
sudo mkdir -p /opt/sickgear/data
sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
```

6) Set up folder permissions

```bash
sudo chown -R sickgear:sickgear /opt/sickgear
sudo chmod -R 755 /opt/sickgear
```

Finally, start SickGear

```bash
sudo -u sickgear python /opt/sickgear/app/sickgear.py --nolaunch --datadir=/opt/sickgear/data
```

You should be able to access SickGear at http://localhost:8081

Press `Ctrl+C` to stop SickGear before you set up the service below.

**Extra, extra... to make SickGear start at system boot up**

1) Copy the included unit file to the systemd directory. The `-m 644` drops the executable bit the file got in step 6, which systemd warns about.

```bash
sudo install -m 644 /opt/sickgear/app/init-scripts/init.systemd /etc/systemd/system/sickgear.service
```

**[*Optional*]** If not using default *"sickgear"* user and group names, edit the unit file and modify `User=` and `Group=` under the `[Service]` stanza to your personal preference using

```bash
sudo nano /etc/systemd/system/sickgear.service
```

2) Make sure SickGear is not running, use the "Shutdown" item in the top right menu of the ui

3) Install the startup service

```bash
sudo systemctl daemon-reload
sudo systemctl enable sickgear
```

4) Run the service

```bash
sudo systemctl start sickgear
```

All done, you can access SickGear at http://localhost:8081

To stop the service

```bash
sudo systemctl stop sickgear
```

or use the "Shutdown" item in the top right menu of the ui

Thanks to alazare619 for donating this method 3 guide.

***
