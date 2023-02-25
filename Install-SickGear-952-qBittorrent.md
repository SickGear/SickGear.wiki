**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Torrent Clients](Install-SickGear-90-Torrent-Clients#win) <

## Setting up a qBittorrent desktop client to interact with SickGear
  
2018.09.19 - qB version 4.1.3 has fixed the issues we found.  
<del>2018.05.24 - qB versions 4.1.x still has "issues" that the 3.x.x series do not.</del>  
<del>2018.02.25 - qB versions 4.0.x have some "issues" that the 3.x.x series do not.</del>  
<del>Therefore, for now, advice is to **use qB 3.3.16** and do not upgrade to v4.x.x series.</del>  
  
<del>If you need to _downgrade from v4_, find and edit the file qBittorrent.ini and remove the entire section "[TransferList]" so that the main window columns are recreated on v3 (new v4 columns appear blank when downgrading). This notice will be updated when issues are cleared up with this client.</del>  
  
### Part 2 of 2 (You must also complete Part 1 - To set up SickGear)  
  
  To recap...
* Completed downloads are copied from a seeding location to an isolated location
* SickGear will 'Move' processed content from isolation to the final show location  
  
All [four parameters](Install-SickGear-90-Torrent-Clients#parameters) are used to configure and run the script.  
  
  
<del>1) Set `Manual` to `Options/Downloads/Saving Management/Default Torrent Management Mode`</del> - no longer reqd.
  
1) Set `Options/Downloads/Run external program` -> `Run on torrent finished`...  (newer qB e.g. v5+)  
or set `Options/Downloads/Run an external program on torrent completion`...  (old qB)  
using one for your OS below, and replacing "[script dir]" with the path to the script  

Windows:  
.. to run in windowless mode (the normal run mode used)  
* `cmd /c start "" /B [script dir]\onTxComplete.bat "F:\sg_pp" "SG" "%L" "%F"`  
  
[param1](Install-SickGear-90-Torrent-Clients#parameters) i.e. `F:\sg_pp` can be any folder you chose, so long as it not used with anything else.  
  
OR  
.. to run in console window mode (test mode to see console output)  
* `cmd /c start "" /min [script dir]\onTxComplete.bat "F:\sg_pp" "SG" "%L" "%F"`
  
Linux:  
* `[script dir]/onTxComplete.sh "$HOME/sg_pp" "SG" "%L" "%F"`
  
`$HOME/sg_pp` can be any folder you chose, as long as it not used with anything else.
  
***