**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

* [How to list shows based on file size](#bulk)
* [How to configure providers](#name)
* [The "maxage" usenet API parameter](#maxage)
* [Recommended view for upcoming shows](#upcoming)
* [Auto update playback devices using Notifications](#notifications)
* [Ideas for shows](#recommendations)
* [Date display on the UI](#date)
* [The log text file](#log)
* [Provider configuration tips](#provider)
  * [Quality setting of a show](#quality)
  * [Server request hit savings](#hit)
  * [Backlog and using the 'Upgrade to' quality setting of a show](#upgrade)
* [Process Media](#process)
  * [Move associated files (only subtitles)](#associated)
  * [Cleanup and delete files](#cleanup)

<hr>
<a name="bulk"></a>

## How to list shows based on file size

The Manage/Bulk Change page displays useful information as well as enabling change if needed.

Shows with folders that no longer exist are arranged, at the bottom. The table can display and/or rearrange shows by show folder location total size, largest and smallest or average media file size. The input text boxes filter items, for example, by showname.
  
<img src="images/screenies/bulkchange-largest.png" width="610px" alt=""> 
  
  
<hr>
<a name="name"></a>

## How to configure providers

1) Navigate to menu config/Search/
2) Select tab `NZB Results` or `Torrent Results` for **type** of results to enable 
3) Click checkbox _enable **type** media providers_ to display **type** on the providers config page
4) Click button [Save Changes]

continue at step 2 to enable both provider types  


<hr>
<a name="maxage"></a>

## The "maxage" usenet API parameter

If a search provider constantly returns no results, check logs for queries with parameter "maxage=". Some indexers return nothing if this value is 0, therefore, you can modify this value in Settings -> Search/"Usenet retention".


<hr>
<a name="process"></a>

## Process Media

<a name="associated"></a>

#### Move associated files (only subtitles)
1) Ensure settings Media Process/"move associated files" is disabled (off).  
2) Ensure settings Subtitles/Search Subtitles is enabled (on).  
3) View target show and click [Edit] -> ensure "Subtitles" is enabled (on).  
  
Both a `release.ext` media file and a `release.sub` subtitle file (where available) will be processed, any other file including `release.nfo` will not be copied/moved.
  
<hr>
<a name="cleanup"></a>

#### Cleanup and delete files
When config/Media-Process/"Scan and post process" is enabled **_and_** the process method is "Move", all container folders and files related to the item being processed, up to the parent level of the "Completed downloads" folder are deleted as part of the cleanup. The same cleanup can be achieved via the manual "Process Media" with the "Move" method by enabling "then delete/trash left over subdirs/files". If cleanup is not desired, don't use "Move" method.
  
  
<hr>
<a name="upcoming"></a>

## Recommended view for upcoming shows

After some shows are added, click the menu item Shows/Daily Schedule then Layout: Day by Day.

You will see a coloured carousel just below the Layout drop down, and each box there allows to view the curent week, upcoming weeks and shows that are overdue, the left/right cursor keys can also be used to quickly navigate these. You can make this view the default in settings General/Interface/Use as default home page/Daily Sch.

<img src="images/screenies/daily-schedule.png" width="800px" alt=""> 

<hr>
<a name="notifications"></a>

## Auto update playback devices using Notifications

SickGear can have playback devices/software update their libraries of new media using the settings in config/notifications, this is more efficient than having those things scan entire paths for new files themselves.


<hr>
<a name="recommendations"></a>

## Ideas for shows

SickGear can recommend trending, popular, and other shows from Trakt, by connecting Trakt account(s) under the config/Notifications/Social tab. You can view the shows under Shows/Add show/Trakt Cards. Any publicly available IMDb list and popular shows can be added for display under Shows/Add show/IMDb Cards. There are also ideas to be found from Metacritic, TV Calendar, and Next Episode.  Clicking on `1/3` will display shows added last, then `2/3` for the new history, see the following image...
  
<img src="images/screenies/shows-menu.png" width="691px" alt=""> 
  
  
<hr>
<a name="date"></a>

## Date display on the UI

Dates displayed on the user interface can be made smarter by enabling "Display fuzzy dates" on the config/general/Interface tab. Further down, a "Date style" of day, dd. month yy (e.g. Mon, 31. Dec 18) looks nice on the UI, and setting Timezone as "local" helps to know the local time of when a show is aired. Docker users should edit and change the TZ environment value from UTC to whatever is the local timezone e.g. Europe/London.
  
<img src="images/screenies/showlist-fuzzydate.png" width="313px" alt=""> 


<hr>
<a name="log"></a>

## The log text file  
Answers to questions about your SickGear and what to change often come from glancing over the log text file. The file can be downloaded into your text editor from the tools menu/View Log File. The log contains search requests and valuable information on all manner of tasks including where API hits can be reduced (for example, if a particular show is using many requests becuase many of its episodes are set 'to update').  

<img src="images/screenies/log-download.png" width="800px" alt=""> 

Your SickGear has many different use cases, therefore, at some point, a little tweaking of the settings (or more likely a show), to gain optimal system performance will prove rewarding!


<hr>
<a name="provider"></a>

## Provider configuration tips  

For users with concerns over usenet indexer API request hits, the following offers insight into how hits are used and how to diagnose to make savings. Torrent users can also find useful tips here (though API request hit savings don't really apply).


#### Passively match recent episodes from latest releases
  
This option enables release listings to be periodicly fetched from this provider.  
  
Known show releases from this provider are cached for a short period.  
  
One API call is used to update the cache, and the downloader client uses one call per matched release.  

#### Allow active searching for individual episode releases
  
Enables manual search to occur at this provider. A manual search is triggered one of two ways, selecting episode(s) and setting status as "Wanted" then clicking [Go], or using the search magnify button.  
  
Each manual/failed search will make at least three API calls at an indexer (one request at a torrent provider), for each known name for a show, plus one call is used for a matching release. More calls/requests are used if the "Episode search fallback" option is enabled.
  
#### Enable scheduled searching for backlogged episodes

Intelligently query this provider for wanted items.  Calculating API hits is complex because each scheduled run cycle searches for less or more show items, however, the same number of requests are generated for each item as described in the previous section for active searching.
  
Multiply the number of api hits by whole seasons, and the logs quickly becomes noisy with search requests. Take care, these options are powerful, but costly.  
  
  
<hr>
<a name="quality"></a>

#### Quality setting of a show
It is recommended to edit and set the 'Wanted quality' of a show so that the best available quality is found first. Some shows may only release SD, others also carry HD. For shows often released as SD with perhaps HD, then a custom quality with both selected while clearing all items from the lower 'Upgrade' section will match on the first highest wanted quality found - this ideal set up can be saved in the last step of the 'Add show...' flow as a default for when adding shows in future.


<hr>
<a name="hit"></a>

#### Server request hit savings
With a small allocation of API hits per day from an indexer, in /config/search;  
* <del>Set 'Check propers every' = 24 hours (option deprecated)</del>  
* Set 'Recent search frequency' = 18  
* Set 'Backlog search spread' to 42 (you can try 21 or lower if you do not run SG 24/7)  
For a system running 24/7 there is no profit in having a small backlog search spread.  In fact, lower values simply waste API hits because backlogged episodes are more than likely found via the recent search process and not the backlog search proocess. However, for a system that is *not* running all the time then lowering this value so that when SG fires up, it is not waiting weeks before attempting to search backlog items, makes much more sense given that a recent search will not have run to gather any backlogged episodes released in the hours since the last time SickGear was running.
  
To go full out savings (nuclear option),  
* Set on 'Disable auto full backlog' (and use manual backlog at /manage/backlogOverview/ when reqd.)  
  
Also, savings can be tailored per provider, in config/Media Providers/Options,
* In 'Configure provider' select those with little API hit allocations and disable "Perform search tasks/enable scheduled searching for backlogged episodes"  

  
With 120 active shows, none set to upgrade quality, a backlog search spread of 42, and recent frequency of 18, SickGear can average approx 74 server request hits per day, set recent frequency to 30 and use as little as 52/day (with propers). Note: external RSS feeds (e.g. for carts in sabnzbd/nzbget) also consume API hits - do not mix those hits with what SG is using per day.

Interval | Propers/Repacks/Reals | Anime | Total
-- | -- | -- | --
24h | 1440/1440m * 3 = 3 | 1440/1440m = 1 | 4/day

A search for PROPERS/REPACKS/REAL uses 3 API requests + 1 if the library contains anime  

Conclusion; It would be great if indexers had an 'OR' operator for search, 4 hits could become 1, plus many other search hits could reap savings too.  Although the "OR" search operator is available for a growing number of torrent providers, it is still not listed as availiable on usenet API capabilities.  


<hr>
<a name="upgrade"></a>

#### Backlog and using the 'Upgrade to' quality setting of a show
In the quality settings of a show, if 'Upgrade' qualities are set to e.g. Bluray, then the backlog system will perform backlog searches for that show at time-scaled intervals.  Set 'Backlog search spread' to 21 or higher (42 if you run SG 24/7) to spread hits over a longer period of time and therefore reduce the number of API hits made per day.  
If past episodes do not need their quality updating, (note: server hits can be saved here);  
then 'Change selected episodes to' > 'Archived with downloaded quality' at view show page.

SickGear searches its cache for releases to update within the timeframe of the setting 'Limited backlog search'.  Once elapsed, episodes not upgraded will be queued to the full backlog search and a separate search request made for each **e**pisode * the number of **alt**ernative names that that show carries (again, the 'OR' operator would reduce this search from **e** * **alt** to 1 hit). 

Use /manage/Episode Overview page (with 'Wanted') to view what's in the current scope to be searched, episodes can be set to status 'Skipped' to reduce requests being made -- or shows can be clicked on and episodes set to archived + quality (recommended method). The /manage/Backlog Overview displays episodes in the backlog process.  
