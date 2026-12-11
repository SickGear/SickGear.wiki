**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_Ubuntu.svg" height="32px"> Ubuntu : SickGear Install Guide

> **Tested on 11 December 2026.** Method 1 was run step by step in fresh Ubuntu 22.04 and 24.04 containers, and Method 2 in Ubuntu 22.04. Start at boot was run with systemd for Method 1 on Ubuntu 24.04 and Method 2 on Ubuntu 22.04, and SickGear came back up after a restart. Method 3 (Snap) was run on Ubuntu 22.04 and 24.04, and its auto start at boot on Ubuntu 24.04. Each run ended with SickGear up and running.

* Method 1: [Install manually](#install)
* Method 2: [Install with pyenv](#install-pyenv)
* Method 3: [Install using Snap](#snap)
* [Start SickGear at boot](#boot) (Method 1 and 2)

From FAQ...
* [Unable to browse folders on Linux (Ubuntu) install](Frequently-Answered-Questions#browse)

SickGear needs Python 3.11.0 to 3.15.3.
Ubuntu 24.04 LTS and newer have a suitable `python3`, so use Method 1.
Ubuntu 22.04 LTS has Python 3.10, which is too old, so use Method 2 or Method 3.

<hr>
<a name="install"></a>
<h4>Method 1: Install manually</h4>

2026.12.11 test successful with a clean Ubuntu 24.04.5 LTS (`ubuntu:24.04` container).

The commands use **user1** as the user to run SickGear as, change it to your own user name.

First, update

```bash
sudo apt update
```

Install required dependencies

```bash
sudo apt install -y git python3-venv unrar
```

`unrar` is in the multiverse component, which Ubuntu enables by default. Do not use `unrar-free` instead, it cannot unpack all archives that SickGear downloads.

Clone the repository to an install location, in this case `/opt/sickgear`, and make **user1** its owner

```bash
sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear
sudo chown -R user1:user1 /opt/sickgear
```

Ubuntu 24.04 and newer refuse `pip install` into the system Python (`error: externally-managed-environment`).
So create a Python virtual environment for SickGear in `/opt/sickgear/.venv`, and install the Python dependencies into it

```bash
cd /opt/sickgear
sudo -u user1 python3 -m venv .venv
sudo -u user1 .venv/bin/pip install -r requirements.txt
sudo -u user1 .venv/bin/pip install -r recommended.txt
```

Don't worry if the `recommended.txt` install partly fails, these are optional libs.

Check that the Cheetah dependency (package name `CT3`) is in the list

```bash
.venv/bin/pip list
```

Start SickGear

```bash
sudo -u user1 .venv/bin/python sickgear.py
```

You should be able to access SickGear at http://localhost:8081

It failed? Run `.venv/bin/python -V` and make sure it shows a Python version from 3.11.0 to 3.15.3.

To start SickGear at boot, see [Start SickGear at boot](#boot).

Thanks to stepjohn for donating this guide.

<hr>
<a name="install-pyenv"></a>
<h4>Method 2: Install with pyenv</h4>

pyenv provides isolated Python versions of your choice for use with SickGear.
Use it when the Ubuntu `python3` is too old (e.g. Ubuntu 22.04), or to choose the Python version.

2026.12.11 test successful with a clean Ubuntu 22.04.5 LTS (`ubuntu:22.04` container) and Python 3.14.11.

The commands use **user1** as the user to run SickGear as, change it to your own user name.

First, update

```bash
sudo apt update
```

Install git and unrar, then clone the repository to where you want to install it, in this case `/opt/sickgear`

```bash
sudo apt install -y git unrar
sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear
sudo chown -R user1:user1 /opt/sickgear
```

<details>
  <summary>Expand (To build Python using pyenv)</summary>
<br>

First, set up the [suggested pyenv build environment](FAQ-Linux#pyenv), for Ubuntu that is

```bash
sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev curl git libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
```

then get pyenv

```bash
sudo -u user1 git clone https://github.com/pyenv/pyenv.git /opt/sickgear/.pyenv
```

Install the desired Python version, here the latest 3.14 (the build takes a few minutes)

```bash
sudo -u user1 env PYENV_ROOT=/opt/sickgear/.pyenv /opt/sickgear/.pyenv/bin/pyenv install 3.14
```

The last line it prints names the installed version, e.g. `Installed Python-3.14.11 to /opt/sickgear/.pyenv/versions/3.14.11`

</details>

Create a Python virtual environment for SickGear from the pyenv Python (`3.14*` matches the version that pyenv installed)

```bash
sudo -u user1 sh -c '/opt/sickgear/.pyenv/versions/3.14*/bin/python -m venv /opt/sickgear/.venv'
```

Install SickGear dependencies

```bash
cd /opt/sickgear
sudo -u user1 .venv/bin/pip install -r requirements.txt
sudo -u user1 .venv/bin/pip install -r recommended.txt
```

Start SickGear

```bash
sudo -u user1 /opt/sickgear/.venv/bin/python /opt/sickgear/sickgear.py
```

You can access SickGear at http://localhost:8081

To start SickGear at boot, see [Start SickGear at boot](#boot).

<hr>
<a name="boot"></a>
<h4>Start SickGear at boot (Method 1 and 2)</h4>

Make sure SickGear isn't running, then create a systemd service file.
Change `user1` on the `User=` and `Group=` lines to the user that runs SickGear.

```bash
sudo tee /etc/systemd/system/sickgear.service > /dev/null << 'EOF'
[Unit]
Description=SickGear Service
Wants=network-online.target
After=network-online.target

[Service]
User=user1
Group=user1
Environment=PYTHONUNBUFFERED=true
ExecStart=/opt/sickgear/.venv/bin/python /opt/sickgear/sickgear.py --systemd
KillMode=process
Restart=on-failure
WorkingDirectory=/opt/sickgear

[Install]
WantedBy=multi-user.target
EOF
```

SickGear keeps its data in `/opt/sickgear`, the same place as when started by hand.
More service options are in the example file `/opt/sickgear/init-scripts/init.systemd`.

Enable and start the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sickgear
```

Check that it runs

```bash
systemctl status sickgear
```

All done, you can access SickGear at http://localhost:8081

<hr>
<a name="snap"></a>

#### Method 3: Install using Snap [![Snap Status](https://snapcraft.io/sickgear/badge.svg)](https://snapcraft.io/sickgear)

Snap is already installed on Ubuntu, skip to step 2 unless it was removed.

1) Install Snap...

```bash
sudo apt update
sudo apt install snapd
sudo snap wait system seed.loaded
```

The last command waits until Snap is ready, which can take a minute on a new install. Without it, `snap install` can fail with "too early for operation, device not yet seeded".

2) Install and run SickGear (you **_must_** `sudo`)...

```bash
sudo snap install sickgear
sudo /snap/bin/sickgear
```

Use `which sickgear` to find the path if it is not `/snap/bin/sickgear`.

SickGear will exit with a data directory write permission fail message if you do not use `sudo`.

All done, you can access SickGear at http://localhost:8081

**To auto start at boot time**... (thanks to @kevin201 - Mar 4 2020)

1. Edit or create `/etc/rc.local`, a new file must start with the line `#!/bin/sh`
2. Add `/snap/bin/sickgear -d` (items in `rc.local` run as root so `sudo` is not needed)
3. Make the file executable with `sudo chmod +x /etc/rc.local`, systemd skips it otherwise
4. Save, exit, then reboot

A `ps aux | grep gear` should output something similar to ...

```
root 1121 7.3 2.6 1284172 102860 ? Sl 21:11 0:10 python /snap/sickgear/703/sickgear/sickgear.py --datadir=/var/snap/sickgear/common/data
```

|SickGear About page via snap installer in an Ubuntu VM on Windows|
|:---------------------:|
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[3]-snap.png" /> |
| System `locale` must have utf-8 to support show names like "Les Misérables" |
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear/images/install-[3]-snap-02.png" /> |

***
