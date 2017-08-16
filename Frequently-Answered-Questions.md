**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | **Frequently Answered Questions** | [Install Guides](Installation-Instructions)

<a name="frequently-answered-questions-faq"></a>
## Frequently Answered Questions (FAQ)

* [How to update develop when "Local branch is ahead of develop. Automatic update not possible."](#update-develop)
* [How to investigate what is happening during auto search](#self-diagnose)
* [A release with a different show name than listed in SickGear won't process/snatch](#not-process)
* [How to use Cookies (e.g. TD, IPT, SceneTime, etc.)](#cauth)
* [How to quickly set multiple snatches episodes as downloaded](#multiclick)
* [How to exclude files from the SHOWQUEUE-REFRESH process](#extras)
* [What does "Scene numbering" do?](#scene)
* [Cannot update SickGear, Git gives FETCH_HEAD error](#fetch_head-error)
* [Cannot switch branch](#switch_branch-error)
* [Reverse Proxy is not working](#reverse-proxy)
* [Error: Rar Not Supported: No suitable RAR unpacker installed](#error-rar)
* [Drop down selector is unreadable due to colours on G-Chrome](#g-css-bug)
* [rTorrent](#rtorrent)
* [Can you please add a provider?](#can-you-please-add-a-provider)
* [Can other languages be supported?](#other-langs)

<hr>
<a name="not-process"></a><a name="not-snatched"></a>
<h4>A release with a different show name than listed in SickGear won't process/snatch</h4>

If you encounter a release with a different show name than the one SickGear uses for display, you can add it as an alternative show name.

A common use case is a show name without a year (i.e. _Revolution_), where some releases add the premiered year of the show (i.e. _Revolution (2012)_), another is an acronym filename (i.e. TBBT).

Alternative titles are easy to spot, look in the logs for "_Must add show to SickGear..._". To add an alt, display the show details, click "Edit", then "Add" an "Alternative.Showname" as required.

SickGear will process releases named in the original and all alternative ways that you provide.
<img src="images/screenies/editshow-alt-name.gif">
Note: This image shows the original listed name in the title, in white text after "_Edit_", that is "**3%**"

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="self-diagnose"></a>
<h4>Example how to investigate what is happening during auto search</h4>

* The following text helps as a guide on how to self diagnose
* The user expects a show episode to be found, this leads him to doubt SG when it isn't
* This case is Synology NAS, that doesn't matter greatly apart from showing SG working on Syno

```
<User> I'm just trying to workout how to get Sickgear working.
<User> I've tried several things but aren't having much luck actually downloading
       anything.
<SG> what download client are you using
<SG> and what do the logs tell you
<User> I'm using a Synology NAS, but I don't think that's the problem.
<User> The issue is that no matter what shows I search for I can't seem to find any
       results.
<User> I'm trying to download the first episode of [some.show.name] as a test but it
       keeps saying: "Unable to find a download for: [some.show.name]"
<SG> ok, add a show like [very.popular.show.name] as a test
<User> Okay, I'm adding [very.popular.show.name] now.
<SG> when it is added, go into it select the most recent ep, then click on [Go]
<User> In "Media Providers" I have all the "(PA)" providers ticked.
<User> It that correct?
<SG> that will do
<User> [very.popular.show.name] is "searching..."
<User> Oow, snatched!
<SG> therefore, there is no issue, [some.show.name] was simply not found
<User> And yup, it has appeared in "Download Station" on my NAS.
<SG> now you have trust that the system works
<SG> you can look at the logs to see the decisions and outcomes that SG makes to help
     you see what has occured
<User> So are there just no copies of [some.show.name]: episode 1 on those providers?
<SG> exactly
<User> That seems very surprising.
```

Note: Here the user is still doubting the evidence...

```
<User> I wasn't actually after [some.show.name], I was just using them as an example
       as they are now in the public domain and I figured they would be easy to find.
<SG> i got you to add [very.popular.show.name] so that you would know there is no
     issue in SG
<SG> like i said, go look at the logs, search for [some.show.name], and you will see
     what SG has done to try find the show
<SG> it will show the urls that were attempted, you can paste those into your 
     browser, and see for yourself
<User> Arrr.
<SG> also, if you have set things like minimum seeders, or ignore words,  
<SG> that too has an effect, of course, but I am assuming you know this  
<User> Just changed the quality of the [some.show.name] to "SD TV" and now it's
       "queued" (what ever that means ;)
<User> Nope, still couldn't find anything :s
```

Note: The user is still doubting, however, an undesired result is not an incorrect one.

```
<SG> i have said enough now, you can take what ive said and go look
<User> I did look at the log before.
<User> It says 1 response from (pa.1) and (pa.2)
<User> If you're interested here's the log: [link to log file output]
<User> That is actually what it said before I lowered the quality as well.
```

Note: So now to get the user to believe that what they are looking at can be trusted is accurate...

```
<SG> yes and? there is nothing wrong there, when i copy/paste any of the urls in that
     log into a browser (as i suggested you do)
<SG> i see there is no results, so there is no issue here
<User> Okay, so [some.show.name] is just far less common that I thought it would be.
<User> Thanks.
<User> (:
<SG> would probably have better luck at non (pa) providers for that [some.show.name]
<User> Okay.
<User> I just assumed it would be everywhere on account of it being in the public
       domain now.
<User> Obviously that is just not the case.
```

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="scene"></a>
<h4>What does "Scene numbering" do?</h4>

Scene numbering addresses the issue where released episodes are numbered differently to what the broadcast network lists them as. The [tvdb (network)](http://anonymz.com/?http://goo.gl/cJMSD) listing of American Dad highlight scene number differences.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="fetch_head-error"></a>
<h4>Cannot update SickGear, Git gives FETCH_HEAD error</h4>

Example error text... **'Your local changes to the following files would be overwritten by merge'**

Reason; at least one SickGear source file has been modified, use the following commands...

##### _On Windows or OS X_
```
git stash
git stash drop
git pull
```

##### _On Synology_
* Stop SG using Syno package tool
* Remove current sourcecode
* Fresh clone
* Start SG using Syno package tool
```
cd /volume1/@appstore/sickbeard-custom/var
rm -Rf SickBeard
/volume1/@appstore/git/bin/git clone https://github.com/SickGear/SickGear.git SickGear
```


##### _Other Systems or if the above fails_
* From commandline, in the SickGear folder run:
```
git reset --hard origin/master
```


<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="switch_branch-error"></a>
<h4>Cannot switch branch</h4>

A failure to switch to the develop branch may be because there is *'not a git repository'* - or  - logs may produce the following output...
```
git checkout -f develop returned : error: pathspec 'develop' did not match any file(s) known to git
```
Possible reason: A local git repo was not yet properly set up for SickGear

<a name="switch_branch-fix"></a>
**Run the following commands to switch to use the SickGear repo...**
```
cd to_base_path_of_sickgear_files
```
If the path above does **not** contain a .git directory (check with `dir` or `ls -la`), initialize a repo...
```
git init
```
Otherwise, continue here... 
(if the line below ```git remote rm origin``` reports "fatal: No such remote: origin", that's fine, just continue)  
```
git remote rm origin
git remote add origin http://github.com/SickGear/SickGear.git
git pull -f origin
git checkout -f --track -B master remotes/origin/master
git checkout -f --track -B develop remotes/origin/develop
```

Roughly, what to expect in the display when running the above commands...
<img src="images/screenies/setuprepo.png">

When you start SickGear, your files are the latest `develop` branch files - check the About/help page.

If the above fails, best that you follow [steps to properly install SickGear](https://github.com/SickGear/SickGear/wiki/Installation-Instructions).

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="reverse-proxy"></a>
<h4>Reverse Proxy is not working</h4>

Make the following changes to your config.ini file:
* _web_host=0.0.0.0_
* _localhost_ip=[your LAN IP]_

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="error-rar"></a>
<h4>Error: Rar Not Supported: No suitable RAR unpacker installed</h4>

SickGear has ability to unpack RAR archived releases but is distributed only with Windows UNRAR binary. If you get this error, download a RAR binary and place it in _SickGear/lib/rarfile/_

UnRAR Binary for...
* Windows: [UNRAR for Windows](http://www.rarlab.com/rar/wrar550.exe) - extract Trial package, then copy freeware UnRar.exe
* Linux x32: [UNRAR for Linux x32](http://www.rarlab.com/rar/rarlinux-5.5.0.tar.gz)
* Linux x64: [UNRAR for Linux x64](http://www.rarlab.com/rar/rarlinux-x64-5.5.0.tar.gz)
* Mac OS X: [UNRAR for OS X](http://www.rarlab.com/rar/rarosx-5.5.0.tar.gz) - then _chmod +x unrar_ in Terminal.
* For other platforms: http://www.rarlab.com/rar_add.htm

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="g-css-bug"></a>
<h4>Drop down selector is unreadable due to colours on G-Chrome?</h4>


Edit: 25 Oct 2015 ... confirmed Google Chrome version 46.0.2490.80 was the first release to contain the fixed CSS code.

The drop down selectors in some place are incorrectly coloured on version 45 of the Chromium browser, the issue has been
confirmed by the G developers and fixed for version 47. We suggest you use another browser until released (Sep 2015).

Further reading... <a title="Issue 526077" href="https://code.google.com/p/chromium/issues/detail?id=526077">Issue 526077</a>

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>


<hr>
<a name="rtorrent"></a>
<h4>Connect to rTorrent</h4>

* rTorrent must be compiled with `xmlrpcenabled`
* In `.rtorrent.rc` make sure to set `scgi_port = 127.0.0.1:5000`
* rTorrent can run local to an SG install using `scgi://localhost:5000/`
* SG has been verified to work on a remote box to the rtorrent/rutorrent setup, 
  the result of clicking [Test connection] was "Success: Connected and Authenticated"
  
(with thanks to Dominian and tehspede in IRC)

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>


<hr>
<a name="can-you-please-add-a-provider"></a>
<h4>Can you please add a provider?</h4>

Before raising a request, please check the following

1) The provider must be an English written site providing English releases  
2) We require login access to maintain availability of private sites  

Note: A provider may be rejected, or removed if considered dead or fails to uphold access for SG dev  

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="other-langs"></a>
<h4>Can other languages be supported?</h4>


Stability and new ideas is central to SickGear, any text addition or change would need work in every language *known* to SickGear, even for error messages. We cannot maintain
even a fraction of what is required for other languages, and this also applies to finding content from other languages, English is the only language supported.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="cauth"></a>
<h4>How to use Cookies (e.g. TorrentDay, SceneTime, etc.)</h4>


A simple method to get cookies for a logged into provider (like TorrentDay, SceneTime)...
<video autoplay="" muted="" loop="">
  <source src="images/screenies/cookies.mp4">
  <source src="images/screenies/cookies.mp4" type="video/mp4">
  <img src="images/screenies/cookies.gif">
</video>
(tip: hard refresh your browser to replay the above video)

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="multiclick"></a>
<h4>How to quickly set multiple snatches episodes as downloaded</h4>


This linked video shows how to,<br>
  1) Target shows with status snatched episodes  
  2) Quickly select multiple episodes and change status  

<a title="how-to video" href="[How-to]-Quickly-change-multiple-status">Click for video guide</a>

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="extras"></a>
<h4>How to exclude files from the SHOWQUEUE-REFRESH process</h4>


If you have DVD extras or videos that are reported as "No episode number found" or some error that doesn't really apply to your situation, then you may want to exclude them from the SHOWQUEUE-REFRESH process to prevent spamming the logs.

Simply, create a folder in the show folder called "Extras", e.g. \MyShow\Extras and move the files into there.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="update-develop"></a>
<h4>How to update develop when "Local branch is ahead of develop. Automatic update not possible."</h4>

1. Shutdown SickGear
2. Open a command prompt/shell and change directory to the SickGear app folder...
3. Enter `git reset --hard origin/develop`
4. Start SickGear and click menu item "Check for Updates"

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
