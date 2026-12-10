**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | > [Frequently Answered Questions](Frequently-Answered-Questions) < | [Install Guides](Installation-Instructions)  
  
Document dated: 19 Oct 2019  (updated Dec 2026)

What to look at when an episode is not found at a provider, or found but not snatched.

**Start at the Snatch Cache page.** Open Manage > Snatch Cache, choose *By show*, and pick the show. It lists the releases that providers gave SickGear. A release that a search would not pick is a reject and is hidden; press *show rejects* to see it greyed, with the reason. Each reason below has its own heading, and the Snatch Cache page links to it. No Snatch Cache in your Manage menu? Your version is older; use *Still stuck?* below.

**Reading the page.** The tabs and each episode line count the candidates, the releases a search would take: *to snatch* when the episode is wanted now, *if wanted* when it is not wanted or the show is paused. Each candidate shows its place, *1st pick*, *2nd pick* and so on, or *would be 1st pick* when it counts as if wanted, and the episode line names its 1st pick.

A snatched release says when it was snatched and its place then, how many better releases came after, and its place now, e.g. *snatched 21 h ago, 1st pick then, 2 better came after, now 3rd pick*. A snatched release whose download failed is a reject instead, *on failed downloads*; see [Failed before](#failed-before). A tab with no candidates shows its rejects with their reasons, without *show rejects*.

**No release on the Snatch Cache page?** Then it never reached SickGear. See [Never reached SickGear](#never-reached-sickgear).

**Still stuck?** At Config > General > Advanced, set "File logging level" to "Debug and the next 3 levels", run a manual search on the episode, and read the end of the log for the reason. Also see [FAQ Why Not Found Example](FAQ-Why-Not-Found-Example).

## Found but not picked

These releases are on the Snatch Cache page. A search reads them, then sets them aside for one of the reasons below, checked in this order.

### Show paused

The show is paused, so no search looks for its episodes, even those set Wanted.

- **Check:** the Snatch Cache page says *paused: unpause the show to search*.
- **Change:** unpause the show on its show page, or at Edit show > Common, "Pause searching releases".

### Episode not wanted

The episode status is Skipped, Archived or Ignored, or the episode is already downloaded at the best quality the show wants.

- **Check:** the Snatch Cache page shows *not wanted:* and the status on the episode line, e.g. *not wanted: downloaded*.
- **Change:** set the episode to Wanted on the show page.

### Anime only provider

The provider only gives anime, and "Show is anime" is off for the show.

- **Check:** the Snatch Cache page says *rejected: provider is anime only*.
- **Change:** if the show is anime, Edit show > Search, "Show is anime".

### Episode number not found

The season or episode number of the release is not in the show's episode list, e.g. the provider numbers a season differently.

- **Check:** the Snatch Cache page says *rejected: episode not listed by* and the TV info source, e.g. TheTVDB.
- **Change:** edit the numbers, see [FAQ Alt Numbers](FAQ-Alt-Numbers).

### Release group blocked

The show is set as anime, and the release group is on its Block list, or is missing from its Allow list.

- **Check:** the Snatch Cache page says *rejected: group on block list* or *rejected: group not on allow list*.
- **Change:** Edit show > Search, the Allow list and Block list under "Show is anime".

### Quality not wanted

The release quality is in neither the show's Wanted nor its Upgrade qualities. An Upgrade quality only counts after a Wanted quality is downloaded, so turning off upgrades can make a test simpler.

- **Check:** the Snatch Cache page says *rejected: quality not wanted* with the quality, e.g. *(1080p WEB-DL)*.
- **Change:** Edit show > Common, "Quality to download".

### Ignore word

The release name has a word from an ignore list. SickGear always ignores a few words, such as subbed, dubbed, sample and extras.

- **Check:** the Snatch Cache page says *rejected: ignore word* with the matching word. The log names it too.
- **Change:** the global list at Config > Search > Search Tasks, "Ignore result with any word", or the show's own list at Edit show > Common, "Ignore any of these words". A show can also leave out words of the global list with "Except global ignore words".

### Required word missing

The release name lacks the words of a require list.

- **Check:** the Snatch Cache page says *rejected: no required word*.
- **Change:** the global list at Config > Search > Search Tasks, "Require all these words", or the show's own list at Edit show > Common, "Require one of these words".

### Failed before

The release was snatched before, and its download failed.

- **Check:** the Snatch Cache page says *rejected: on failed downloads*.
- **Note:** only the copy of that name and size at that provider is a reject. A copy of the same name at another size, e.g. from another indexer, is not, as a search sees it.
- **Change:** remove it at Manage > Failed Downloads. Failed download handling is turned on at Config > Media Process.

## Never reached SickGear

These releases are not on the Snatch Cache page. Look here when a provider has a release but SickGear never lists it.

### Show name mismatch

The release name does not match a name of the show, e.g. "showname (2035)" against "showname".

- **Change:** add an alternative name, see [FAQ Alt Names](FAQ-Alt-Names).

### Air by date

The show is numbered by air date, and "Air by date release names" is off in Edit show > Search.

- **Change:** Edit show > Search, "Air by date release names".

### Anime show not set

The show is anime, and "Show is anime" is off in Edit show > Search.

- **Change:** Edit show > Search, "Show is anime".

### Provider login

The username, password, digest or API key of the provider is wrong, so its searches fail.

- **Change:** the provider settings at Config > Media Providers.

### Provider search settings

The provider settings decide when and what a provider searches.

- **Change:** the provider's "Perform search tasks", "Episode search mode" and "Episode search fallback" settings at Config > Media Providers.

### Only allow releases that are

The provider skips releases that do not meet its "Only allow releases that are" settings.

- **Change:** the provider's "Only allow releases that are" settings at Config > Media Providers.

### Ratio and peers

The provider skips releases under its ratio or number of peers settings.

- **Change:** the provider's ratio and peers settings at Config > Media Providers.

### Usenet retention

A release older than the usenet retention is rejected.

- **Change:** Config > Search > Search Tasks, "Usenet retention".

### Downloader cache

The episode was snatched, then removed from the downloader, so SickGear still takes it as sent.

- **Change:** restart SickGear to clear its cache.
