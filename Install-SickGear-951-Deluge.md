**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Torrent Clients](Install-SickGear-90-Torrent-Clients#win) <

## Setting up a Deluge desktop client to interact with SickGear
  
### Part 2 of 2 (You must also complete Part 1 - To set up SickGear)  
  
To recap...
* Completed downloads are copied from a seeding location to an isolated location
* SickGear will 'Move' processed content from isolation to the final show location  
  
Deluge desktop clients call scripts with fixed params, which prevents passing params, therefore,  
**copy** `onTxComplete.sample.cfg` as `onTxComplete.cfg` and edit parameters in the copied config file.
  
A Deluge label is used to isolate SickGear downloads from everything else...
  
1) Enable the "Label" plugin
  
2) Enable the "Execute" plugin
  
3) In the "Execute" plugin settings `/Add Command/Event/Torrent Complete`
   set command to ... 
   * (Windows) `[script dir]\onTxComplete.bat`
   * (Linux) `[script dir]/onTxComplete.sh`
  
4) Add the label set in [step (e)](Install-SickGear-90-Torrent-Clients#torclient-1) to Deluge desktop client, right click the label and select  
   `Label Options/Location/Move completed to/Other/` .. choose a folder created where 
   its name is identical to this label e.g. `[path]\[label]` (for example; _F:\Files\SG_ or _$HOME/SG_) and set param2 in the config file to match

Reference: http://dev.deluge-torrent.org/wiki/Plugins/Execute

***