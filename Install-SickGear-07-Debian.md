**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_Debian.svg" height="32px"> Debian : SickGear Install Guide

> **Tested on 11 December 2026.** Method 1 was run step by step in fresh Debian 12 and 13 systems, including start at boot with systemd: after a restart of the system, SickGear came back up by itself. Method 2 was run in Debian 12 and 13 with systemd. Each run ended with SickGear up and running.

* Method 1: [Install](#install)
* Method 2: [Install using Snap](#snap)

<hr>
<a name="install"></a>

### Method 1: Install

Tested with Debian 13 (Trixie) and Debian 12 (Bookworm).

SickGear needs Python 3.11 to 3.15. Debian 13 comes with Python 3.13 and Debian 12 with Python 3.11, so the system Python is used here.
Older releases such as Debian 11 come with Python 3.9, which is too old; there, build Python with Pyenv (expand the box below).

Run the commands as the user you wish to run SickGear as, in this case **user1** (the user needs `sudo` rights).

Install Git and Python

```sh
sudo apt update
sudo apt install git python3 python3-venv
```

Clone the repository to where you want to install it, in this case `/opt/sickgear/app`

```sh
sudo mkdir -p /opt/sickgear/data
sudo chown user1 -R /opt/sickgear
git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
```

Create a Python virtual environment for SickGear

```sh
python3 -m venv /opt/sickgear/.venv
```

<details>
  <summary>Expand (to build Python using Pyenv instead, e.g. on Debian 11)</summary>
<br>

First, follow [suggested Pyenv build environment](FAQ-Linux#pyenv)

then...

```sh
git clone https://github.com/pyenv/pyenv /opt/sickgear/.pyenv
```

Install the desired Python version, for example `3.13.18` (list the versions with `/opt/sickgear/.pyenv/bin/pyenv install --list`)

```sh
PYENV_ROOT=/opt/sickgear/.pyenv /opt/sickgear/.pyenv/bin/pyenv install 3.13.18
```

Create the virtual environment with that Python, in place of the `python3 -m venv` step above

```sh
/opt/sickgear/.pyenv/versions/3.13.18/bin/python -m venv /opt/sickgear/.venv
```

The rest of this guide is then the same.
</details>

Install SickGear dependencies

```sh
cd /opt/sickgear/app
/opt/sickgear/.venv/bin/pip install --upgrade pip
/opt/sickgear/.venv/bin/pip install -r requirements.txt
/opt/sickgear/.venv/bin/pip install -r recommended.txt
```

To start SickGear at boot, here is the systemd approach...

```sh
sudo install -m 644 /opt/sickgear/app/init-scripts/init.systemd /etc/systemd/system/sickgear@.service
```

Edit the copied `/etc/systemd/system/sickgear@.service` file (e.g. `sudo nano /etc/systemd/system/sickgear@.service`)

* replace `User=sickgear` and `Group=sickgear` to fit your set up (e.g. `user1`)
* replace the entire `ExecStart=` line with the following...

```ini
ExecStart=/opt/sickgear/.venv/bin/python /opt/sickgear/app/sickgear.py --systemd --datadir=/opt/sickgear/data --port=%I
```

(Note: the full path to the venv `python` must be given, and `%I` is replaced with the port number set in the next step)

Enable the unit file and define the port that you want SickGear to run with...

```sh
sudo systemctl daemon-reload
sudo systemctl enable sickgear@8081
```

Expect output similar to...

```text
Created symlink '/etc/systemd/system/multi-user.target.wants/sickgear@8081.service' → '/etc/systemd/system/sickgear@.service'.
```

Let's go...

```sh
sudo systemctl start sickgear@8081
sudo systemctl status sickgear@8081
```

Alternatively, to start SickGear without systemd...

```sh
/opt/sickgear/.venv/bin/python /opt/sickgear/app/sickgear.py --datadir=/opt/sickgear/data
```

(Note: the full path to the venv `python` must be given to run SickGear)

With either approach... you can access SickGear at `http://localhost:8081` (`http://server:8081`)

<hr>
<a name="snap"></a>

### Method 2: Install using Snap

The snap is available for amd64, arm64, armhf, ppc64el, riscv64 and s390x, otherwise [Install manually](#install)

1) Install Snap...

```sh
sudo apt update
sudo apt install snapd
sudo snap wait system seed.loaded
```

The last command waits until Snap is ready, which can take a minute on a new install. Without it, `snap install` can fail with "too early for operation, device not yet seeded".

2) Install and run SickGear (you **_must_** `sudo`)...

```sh
sudo snap install sickgear
sudo /snap/bin/sickgear
```

(use `which sickgear` to find the path, e.g. `/snap/bin/sickgear`)

SickGear will exit with a data directory write permission fail message if you do not use `sudo`

All done, you can access SickGear at `http://localhost:8081`

***
