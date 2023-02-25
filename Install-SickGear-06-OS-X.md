**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## <img src="images/Distro_Logo_Apple.svg" height="32px"> OS X: SickGear Install Guide (tested 10.10 or 10.11)

* [Install](#install)
* [Launch Agent (launchd)](#Agent)

<hr>
<a name="install"></a>
<h4>Installation</h4>

1. Install Git

2. Fetch files needed to run SickGear to the current **/path/to/**
    ```
    $ git clone https://github.com/SickGear/SickGear.git/
    ```

3. Install required Cheetah template engine
    ```
    $ sudo pip install CT3
    ```

4. Set a locale with UTF-8, (you may choose to use a different locale than **en_US**)
    ```
    $ echo -e "export LC_ALL=en_US.UTF-8\nexport LANG=en_US.UTF-8" >> ~/.bash_profile && . ~/.bash_profile
    ```


5.  Start SickGear in the **/path/to/** of step 2
    ```
    $ python /path/to/SickGear/sickgear.py
    ```

(Note: python3 users must explicitly specify `<path_to>/python3` binary to run SickGear)
  
All done, you can access SickGear at http://localhost:8081

<hr>
<a name="Agent"></a>
<h4>Launch Agent (launchd)</h4>

1. Open TextEdit, copy and paste the following configuration property list text, replacing "**/Applications/SickGear/sickgear.py**" with the
**/path/to/** your installation, (*typically* "~/SickGear/sickgear.py")

    Sample plist,
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
      <key>Label</key>
      <string>SickGear</string>
      <key>ProgramArguments</key>
      <array>
        <string>/usr/bin/python</string>
        <string>/Applications/SickGear/sickgear.py</string>
      </array>
      <key>RunAtLoad</key>
      <true/>
    </dict>
    </plist>
    ```

2. Save as "**com.sickgear.sickgear.plist**" to "**~/Library/LaunchAgents/**" making sure you change the extension to **plist**

3. To start SickGear now, open Terminal and run
    ```
    $ launchctl load ~/Library/LaunchAgents/com.sickgear.sickgear.plist
    ```
    Don't worry if you are notified that SickGear is already running, it will still work on restart.

On your next restart SickGear should load within a few minutes.
  
Thanks to elgallo for donating this guide.
  
***
