**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_RPi.png" height="32px"> Raspberry Pi : SickGear Install Guide

* [Install on RPi](#rpi)
* [Unrar for RPi](#unrar)

<hr>
<a name="rpi"></a>

### Install on RPi

1) Install Snap on the latest version of Raspberry Pi OS...

```sh
sudo apt update
sudo apt install snapd
```

Reboot your system...

```sh
sudo reboot
```

2) Install and run SickGear (you **_must_** `sudo`)...

```sh
sudo snap install sickgear
sudo /snap/bin/sickgear
```

(use `which sickgear` to find the path, e.g. `/snap/bin/sickgear`)

SickGear will exit with a data directory write permission fail message if you do not use `sudo`

All done, you can access SickGear at `http://localhost:8081`

Raspberry Pi OS is based on Debian, so instead of Snap you can also follow Method 1 of the [Debian guide](Install-SickGear-07-Debian#install).

<hr>
<a name="unrar"></a>

### Unrar for RPi

On RPi, a user noted issues with unrar where four downloads all seemed to be "corrupt". Turned
out that the version of `unrar-free` in use was unable to handle the RAR v3.0 format.

*IF you discover* that you have this issue, install the `unrar` package...

```sh
sudo apt update
sudo apt install unrar
```

`unrar` is in the `non-free` part of the package archive. If apt can not find it, add `non-free` to the
components in your apt sources, or install `unar` instead (`sudo apt install unar`), which SickGear can also use.

---
