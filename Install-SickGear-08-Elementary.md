**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_Elementary.svg" height="32px"> elementary OS : SickGear Install Guide

Install using Snap below, or follow the Ubuntu guide for a manual install:
* elementary OS 8 (based on Ubuntu 24.04): [Method 1: Install manually](Install-SickGear-03-Ubuntu#install)
* elementary OS 7 (based on Ubuntu 22.04): [Method 2: Install with pyenv](Install-SickGear-03-Ubuntu#install-pyenv), because its Python 3.10 is too old for SickGear

### Install using Snap

1) Install Snap, open Terminal from the Applications launcher...

```bash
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
