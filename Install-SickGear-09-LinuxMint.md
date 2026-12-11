**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_LinuxMint.svg" height="32px"> LinuxMint : SickGear Install Guide

> **Tested on 11 December 2026.** Install using Snap was run step by step on Linux Mint 22 and 21.3, with the snapd block of a desktop install in place. Each run ended with SickGear up and running.

Find the version of Linux Mint by opening System Info from the Preferences menu.

* Linux Mint 22.x (based on Ubuntu 24.04): install using Snap below, or follow [Method 1: Install manually](Install-SickGear-03-Ubuntu#install) of the Ubuntu guide
* Linux Mint 21.x (based on Ubuntu 22.04): install using Snap below, or follow [Method 2: Install with pyenv](Install-SickGear-03-Ubuntu#install-pyenv) of the Ubuntu guide, because the Python 3.10 of Mint 21 is too old for SickGear

### Install using Snap

1) Linux Mint 20 and newer block the install of snapd. Open a Terminal from the Applications launcher, remove the block, and install Snap...

```bash
sudo rm -f /etc/apt/preferences.d/nosnap.pref
sudo apt update
sudo apt install snapd
sudo snap wait system seed.loaded
```

The last command waits until Snap is ready, which can take a minute on a new install. Without it, `snap install` can fail with "too early for operation, device not yet seeded".

Either log out and back in again, or restart your system, to ensure snap's paths are updated.

2) Install and run SickGear (you **_must_** `sudo`)...

```bash
sudo snap install sickgear
sudo /snap/bin/sickgear
```

Use `which sickgear` to find the path if it is not `/snap/bin/sickgear`.

SickGear will exit with a data directory write permission fail message if you do not use `sudo`.

All done, you can access SickGear at http://localhost:8081

***
