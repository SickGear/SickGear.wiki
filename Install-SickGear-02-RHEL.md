**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_RHEL.svg" height="32px"> RHEL: SickGear Install Guide

> **Tested on 11 December 2026.** Method 1 was run step by step in fresh Red Hat UBI 9 and 10, Rocky Linux 9 and AlmaLinux 10 containers, then again on Rocky Linux 9 and AlmaLinux 10 with systemd, including start at boot. Method 2 was run on Rocky Linux 9 and AlmaLinux 10 with systemd; Red Hat UBI has no squashfs-tools package, which snapd needs, so Method 2 was not run on UBI. Each run ended with SickGear up and running, and after a restart of the system the service started SickGear by itself. The firewall step was not run, because firewalld does not run on the test system.

This guide is for Red Hat Enterprise Linux (RHEL) 9 and 10, and also fits Rocky Linux and AlmaLinux 9 and 10.

* Method 1: [Install](#install)
* Method 2: [Install using Snap](#snap)

<hr>
<a name="install"></a>
<h4>Method 1: Install</h4>

SickGear needs Python 3.11 to 3.15.

* RHEL 10: the system `python3` is 3.12, use it as is.
* RHEL 9: the system `python3` is 3.9, which SickGear does not accept. Install `python3.12` (below), or build a Python with Pyenv.

Run the commands with the user you wish to run SickGear as.
In this case it's going to be **user1**, a user that can use `sudo`.

Install git

```bash
sudo dnf install git
```

On RHEL 9 only, also install Python 3.12

```bash
sudo dnf install python3.12
```

Clone the repository to where you want to install it, in this case `/opt/sickgear`

```bash
sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear
sudo chown user1 -R /opt/sickgear
```

Create a Python environment for SickGear, on RHEL 9 with `python3.12`

```bash
python3.12 -m venv /opt/sickgear/.venv
```

or on RHEL 10 with `python3`

```bash
python3 -m venv /opt/sickgear/.venv
```

<details>
  <summary>Expand (To build Python using Pyenv instead)</summary>
<br>

First, install the [suggested Pyenv build environment](FAQ-Linux#pyenv)

```bash
sudo dnf install make gcc patch zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel tk-devel libffi-devel xz-devel libuuid-devel gdbm-libs
```

then

```bash
git clone https://github.com/pyenv/pyenv.git /opt/sickgear/.pyenv
```

Install the desired Python version, e.g. 3.14 (the latest 3.14.x is built)

```bash
PYENV_ROOT=/opt/sickgear/.pyenv /opt/sickgear/.pyenv/bin/pyenv install 3.14
```

Create the Python environment for SickGear with the built Python

```bash
/opt/sickgear/.pyenv/versions/3.14.*/bin/python3 -m venv /opt/sickgear/.venv
```

</details>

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

You should be able to access SickGear at http://localhost:8081. Press `Ctrl+C` to stop it.

If you want SickGear to start at boot, set up the systemd service

```bash
sudo install -m 644 /opt/sickgear/init-scripts/init.systemd /etc/systemd/system/sickgear.service
sudo sed -i -e 's|^User=.*|User=user1|' -e 's|^Group=.*|Group=user1|' -e 's|^ExecStart=.*|ExecStart=/opt/sickgear/.venv/bin/python /opt/sickgear/sickgear.py --systemd|' /etc/systemd/system/sickgear.service
sudo systemctl daemon-reload
```

Now make sure SickGear isn't running, then enable and start the service

```bash
sudo systemctl enable --now sickgear
```

Check it is running with `systemctl status sickgear`.

To access SickGear from another computer, open its port in the firewall

```bash
sudo firewall-cmd --permanent --add-port=8081/tcp
sudo firewall-cmd --reload
```

All done, you can access SickGear at http://localhost:8081

Thanks to zanaga for donating this guide.

<hr>
<a name="snap"></a>
<h4>Method 2: Install using Snap</h4>

Snap comes from the EPEL repository, otherwise [Install manually](#install)

1) Add EPEL to your system

```bash
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-$(rpm -E %rhel).noarch.rpm
```

On Rocky Linux or AlmaLinux use `sudo dnf install epel-release` instead.

2) Enable the CodeReady Builder repository (recommended by EPEL, RHEL only)

```bash
sudo subscription-manager repos --enable codeready-builder-for-rhel-$(rpm -E %rhel)-$(arch)-rpms
```

3) Install Snap

```bash
sudo dnf install snapd
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap
sudo snap wait system seed.loaded
```

The last command waits until Snap is ready, which can take a minute on a new install. Without it, `snap install` can fail with "too early for operation, device not yet seeded".

Either log out and back in again, or restart your system, to ensure snap's paths are updated.

4) Install and run SickGear (you **_must_** `sudo`)

```bash
sudo snap install sickgear
sudo /snap/bin/sickgear
```

Use `which sickgear` to find the path, e.g. `/snap/bin/sickgear`

SickGear will exit with a data directory write permission fail message if you do not use `sudo`

All done, you can access SickGear at http://localhost:8081

***
