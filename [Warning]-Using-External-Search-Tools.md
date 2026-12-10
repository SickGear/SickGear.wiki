**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)  
  
Document Dated: 4 Jan 2018, updated 11 Dec 2026  
  
<h4>Prowlarr/Jackett and SickGear</h4>
  
NZBHydra 2 is supported from SickGear 3.38.0. In its newznab provider settings, tick the Hydra indexers to search. An indexer that is also a provider here is searched here only, so a search never runs twice. One search by name and episode goes to the ticked indexers, results follow Hydra's indexer priority, and the Snatch Cache and the log name the indexer of each release. NZBHydra 1 is not supported in this way.  
  
Prowlarr and Jackett are meta search/proxy software where every performed search collects results from _all_ of its enabled providers; this is useful in many cases, however, this blanket search all method degrades SickGear, but more critically, using these with SickGear _will_ cause search failures and increase support issues that cannot be easily addressed.  
  
This is because SickGear has evolved routines that specifically target direct communication with individual servers and external search tools cannot know or act on the decisions that SickGear makes.  
  
Case; a user reported items listed at a provider not being found in SickGear and thought it was at fault. Things worked correctly when NzbHydra was removed (this was before SickGear supported NZBHydra 2).  So this article was created to save others time from the same bad outcome given that these type of tools break the resiliance of SickGears automation and, well, we can't have that, nope!  
  
SickGear has smart logic that...  
  
1) makes data requests individually tailored to every one of its providers  
2) makes search requests based on specific provider categories  
3) makes choices based from results  
4) makes choices depending on the server it is communicating with  
  
These things make a big difference and cannot happen with Prowlarr or Jackett as middleware.  
  
Furthermore, the decisions that SickGear makes provide a robust search where additional requests _may not_ be required across its configured providers, therefore, most importantly...  
  
5) a successful outcome is ensured - _every time_  
  
but also, the SickGear search...  
  
6) ensures minimal API/server hits  
7) ensures minimal used mem/io resources  
8) also ensures maximum speed and performance  
  
**all of the above plus** provider specific settings and **much more is forfeit** when external search tools are placed in between SickGear and server.  
  
tl;dr: There's no doubt that Prowlarr/Jackett etc. have purpose, just not one for SickGear, and worse, they degrade SG.  
  
> [!NOTE]  
Related: [Can you add a provider](https://github.com/SickGear/SickGear/wiki/Frequently-Answered-Questions#add-provider)  
  
<hr>
