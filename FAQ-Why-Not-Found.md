**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | > [Frequently Answered Questions](Frequently-Answered-Questions) < | [Install Guides](Installation-Instructions)  
  
Document dated: 19 Oct 2019  (updated Oct 2021)

  
<h4>What to look at when an episode is not media processed or found at a provider</h4>
  
An episode may be rejected or fail to process by SickGear for many **valid** reasons.<br>
<br>
The following 10-minute checklist will help you to find out why...<br>
<ol> 
<li>Run a manual search (select episode then click button [Go]) on the rejected episode and <b>look for reasons near the end of the logfile</b> (see notes<sup>i, </sup><sup>ii</sup>)</li>
<li>Does a show 'Wanted quality' match an item at the provider website (logs will highlight quality matches). Take care, a '<em>Wanted quality</em>' -must- match before an '<em>Upgrade quality</em>', perhaps disable upgrades to simplify testing</li>
<li>Do any ignore/require words match on the search settings page</li>
<li>Do any custom ignore/require words match (logs will list matches)</li>
<li>Do shownames match, <em>'showname(2035)'</em> <b>does not</b> match <em>'showname'</em>, see <a href="FAQ-Alt-Names">alternative names</a></li>
<li>Do season and episode numbers match, see <a href="FAQ-Alt-Numbers">editable episode numbers</a></li>
<li>An invalid username/password/digest/apikey for a provider will hinder search</li>
<li>Provider settings "Perform search tasks" and "Episode search..." affect when and what to search</li>
<li>Items are skipped based on "Only allow releases that are" provider settings</li>
<li>Items are skipped based on ratio and/or number of peers specified at provider settings</li>
<li>Items older than config/Search/Media Search/"Usenet retention" are rejected</li>
<li>Is the show 'Air by date', and is that option enabled in edit show</li>
<li>Is the show 'Anime', and does the option need to be enabled in edit show</li>
<li>If the show is 'Anime', does the result match the show Allow/Block list settings</li>
<li>Is the episode marked Failed at menu 'Manage'/Failed Downloads (enable@config/Post Process)</li>
<li>If the episode was searched, and then removed from downloader client, restart SG to flush cache</li>
</ol>
<u>Notes</u><br>
<sup>i</sup> See the 'About' page; your /logs files folder is at the same location as the 'Config file'<br>    
<sup>ii</sup> <b>Ensure</b> config/Advanced/"File logging level" is set to 'Debug and the next 3 levels'<br>
<br>
The stability of SickGear has proven that the chance of one of the above being true is extremely likely.<br>
<br>
TL;DR Step 1 is <b>critical</b> for finding out why SickGear does not snatch an item.<br><br>
  
* [Example investigating what is happening during auto search](FAQ-Why-Not-Found-Example)
  
<hr>
