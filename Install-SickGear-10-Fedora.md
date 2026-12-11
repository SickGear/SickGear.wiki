**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_Fedora.png" height="32px"> Fedora : SickGear Install Guide

> **Tested on 11 December 2026.** Method 1 was run step by step in fresh Fedora 44 and 45 systems, including start at boot with systemd: after a restart of the system, SickGear came back up by itself. Method 2 was run in Fedora 44 and 45 with systemd. Each run ended with SickGear up and running.

* Method 1: [Install](#install)
* Method 2: [Install using Snap](#snap)

<hr>
<a name="install"></a>
<h4>Method 1: Install</h4>

SickGear needs Python 3.11.0 to 3.15.3. Fedora 44 ships Python 3.14 and Fedora 45 ships Python 3.15, so the system Python works as is.
To use a different Python version, see [Build Python using pyenv](#pyenv) below.

Run the commands as the user you wish to run SickGear as, in this case **user1**, a user that can use `sudo`.

Install git and Python

```bash
sudo dnf install git python3
```

Clone the repository to where you want to install it, in this case `/opt/sickgear`

```bash
sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear
sudo chown user1 -R /opt/sickgear
```

Create a Python virtual environment for SickGear

```bash
python3 -m venv /opt/sickgear/.venv
```

Install SickGear dependencies

```bash
cd /opt/sickgear
/opt/sickgear/.venv/bin/pip install -r requirements.txt
/opt/sickgear/.venv/bin/pip install -r recommended.txt
```

Start SickGear

```bash
/opt/sickgear/.venv/bin/python /opt/sickgear/sickgear.py
```

You should be able to access SickGear at http://localhost:8081

<a name="pyenv"></a>
<details>
  <summary>Expand (To build Python using pyenv)</summary>
<br>

Only needed to run SickGear with a Python version other than the system one. Do this before creating the virtual environment above.

First, follow [suggested Pyenv build environment](FAQ-Linux#pyenv). On Fedora that is

```bash
sudo dnf install make gcc patch zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel tk-devel libffi-devel xz-devel libuuid-devel gdbm-libs libnsl2
```

then

```bash
git clone https://github.com/pyenv/pyenv.git /opt/sickgear/.pyenv
```

Install the desired Python version, from 3.11 to 3.15

```bash
PYENV_ROOT=/opt/sickgear/.pyenv /opt/sickgear/.pyenv/bin/pyenv install 3.14
```

pyenv installs into a folder named with the full version, e.g. `/opt/sickgear/.pyenv/versions/3.14.11`. Create the virtual environment with that Python instead of `python3`, and continue with "Install SickGear dependencies" above

```bash
/opt/sickgear/.pyenv/versions/3.14*/bin/python3 -m venv /opt/sickgear/.venv
```

</details>

<h4>Start SickGear at boot</h4>

Make sure SickGear isn't running, then create a systemd service file

```bash
sudo nano /etc/systemd/system/sickgear.service
```

Copy and paste the following into the file, changing `user1` to your user

```ini
[Unit]
Description=SickGear Service
After=network-online.target
Wants=network-online.target

[Service]
User=user1
Group=user1
Type=simple
Environment=PYTHONUNBUFFERED=true
ExecStart=/opt/sickgear/.venv/bin/python /opt/sickgear/sickgear.py --systemd
WorkingDirectory=/opt/sickgear
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sickgear
```

Check it is running with `systemctl status sickgear`

To reach SickGear from other machines, open its port in the firewall

```bash
sudo firewall-cmd --permanent --add-port=8081/tcp
sudo firewall-cmd --reload
```

All done, you can access SickGear at http://localhost:8081

<hr>
<a name="snap"></a>
<h4>Method 2: Install using Snap</h4>

1) Install Snap

```bash
sudo dnf install snapd
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap
sudo snap wait system seed.loaded
```

The last command waits until Snap is ready, which can take a minute on a new install. Without it, `snap install` can fail with "too early for operation, device not yet seeded".

Either log out and back in again, or restart your system, to ensure snap's paths are updated.

2) Install SickGear (you **_must_** use `sudo`)

```bash
sudo snap install sickgear
sudo /snap/bin/sickgear
```

Use `which sickgear` to find the path if it differs from `/snap/bin/sickgear`.

SickGear will exit with a data directory write permission fail message if you do not use `sudo`

All done, you can access SickGear at http://localhost:8081

***
