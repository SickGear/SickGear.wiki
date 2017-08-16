**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Ubuntu : SickGear Install Guide


* [Install](#install)


<hr>
<h4>Python version old warning, upgrade?</h4>

Tip: If you find you need to upgrade Python, here are [some packages](https://launchpad.net/~fkrull/+archive/ubuntu/deadsnakes-python2.7/+packages) for Utopic, Trusty, and Precise.
Or, install an independent [Python from official source](https://github.com/SickGear/SickGear/wiki/Install-SickGear-%5B7%5D-Debian)

<hr>
<a name="install"></a>
<h4>Installation</h4>

First, update

```
sudo apt-get update
````
Install the dependencies that are required

```
sudo apt-get install python-cheetah unrar-free git -y
```

Clone the repository to where you want to install it, in this case /opt/SickGear
Please update the commands with the user you wish to run SickGear as.
In this case it's going to be **user1**.

```
sudo git clone https://github.com/SickGear/SickGear.git /opt/SickGear
sudo chown user1 -R /opt/SickGear
```
Start SickGear

```
sudo -u user1 python /opt/SickGear/SickBeard.py
```
You should be able to access SickGear at http://localhost:8081.
  
It failed? Run ```python -V``` and make sure you are NOT trying to use Python version 3.x.x ;)
  
If you want SickGear to start at boot.
  
For systemd, there is a startup script in... SickGear/init-scripts/  
  
Otherwise,
```
sudo nano /etc/init/SickGear.conf
```
Copy and paste the following into the file.
```
description "Upstart jobs for SickGear"

setuid user1

start on runlevel [2345]
stop on runlevel [016]

respawn

exec /opt/SickGear/SickBeard.py
```

Copy the following into a new file created at /etc/default/sickgear  
```
SG_HOME=/opt/SickGear
SG_DATA=/opt/SickGear/data/
SG_USER=user1
```

Now make sure SickGear isn't running and start the service.

Run the service

```
sudo service SickGear start
```

All done, you can access SickGear at http://localhost:8081

***
