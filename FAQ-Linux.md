**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | > [Frequently Answered Questions](Frequently-Answered-Questions) < | [Install Guides](Installation-Instructions)

* [Suggested Pyenv build environment](#pyenv)
* [Selecting folder locations in SickGear UI](#permissions)

<hr>
<a name="pyenv"></a>

### Suggested Pyenv build environment

To build a fully standard compatible Python with all dependencies,
set up the following... [build environment](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)

For example, on Debian, Raspberry Pi OS and Ubuntu...

```sh
sudo apt update
sudo apt install make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev curl git libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev libzstd-dev
```

Example reported issue with a bad env:
When trying to run SickGear, a bad Pyenv build environment produced errors like `ModuleNotFoundError: No module named '_ctypes'` (note: `libffi-dev` contains `_ctypes`).

If recompiling Python to fix a run-time issue like this, delete and reinstall the Python version in Pyenv after all dependencies are properly installed.

<hr>
<a name="permissions"></a>

### Selecting folder locations in SickGear UI

A most common Linux issue leads to a post like the following...

```text
Everything works great except.... when I try to specify any folder locations (Download
folder location, post-processing location, current library folder location) the folder
navigation window opens and shows my correct root folder structure on the server.

However every time I try to navigate to a subfolder (click on the folder) it just keeps
showing the root folder list. I even try entering the folder paths manually, but it won't
save the locations when I save them. It will only allow me to specify a folder in
the /root location.
```

This is caused by incorrectly configured Linux permissions to run SG.

Adapt the following methodology for specific Linux distributions/installer types.

Get started with something like...

```sh
sudo chown someuser -R /path/to/sickgear
```

and to run...

```sh
sudo -u someuser /path/to/python3 /path/to/sickgear/sickgear.py
```

where the `someuser` account is permitted to access the folders you want, and `/path/to/python3` is the Python
that SickGear uses (e.g. `/opt/sickgear/.venv/bin/python` in the [Debian guide](Install-SickGear-07-Debian#install)).

It's not in the scope of this wiki to detail how each OS permissions work, so expect to
do some research to tailor the above to your set up.

<hr>
