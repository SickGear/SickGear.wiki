**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)

## Quality Settings
The quality settings allow targetted snatching of releases and are divided into two groups: Quality Presets and Quality Custom. These settings have a big bearing on **when** episodes are snatched and confusion can result by setting these values too liberally.

### Quality Presets
Are grouped [qualities](#qualities). An episode matching a preset will satisfy a snatch request **once**. Externally added episode files do *not* satisfy a snatch request and will be replaced if the show quality is higher than the episode file. Setting one or more **Custom** -> _Upgrade to_ qualities is the only way to satisfy multiple snatch requests.
* **SD**: SD TV, SD DVD
* **HD**: HD TV, 1080p HD TV, 720p or 1080p WEB-DL, 720p or 1080p BluRay
* **HD720p**: HD TV, 720p WEB-DL, 720p BluRay
* **HD1080p**: 1080p HD TV, 1080p WEB-DL, 1080p BluRay
* **UHD2160p**: 2160p UHD 4K WEB (coming soon to main, currently on develop branch)
* **Any**: Will match any available quality
* **Custom**: presents an _Initial_ and _Upgrade to_ list, outlined below in detail  

The definitions of the above types are listed at the [end of this page](#qualities).

### Quality Custom
The _Initial_ list is used to snatch **the first** release that matches any selected quality. No more episode releases will be considered if there are no items selected on the _Upgrade to_ list.  

The _Upgrade to_ list can be used to snatch **all<sup>1</sup> successively higher** quality episodes that match a selection. Warning: Upgrades will occur for all existing lower quality files, unless a change selected episodes to "Archived with ... downloaded quality" is done.

<sup>1</sup>Instead of snatching all by default, enable _Upgrade once_ to only snatch **the first** matched episode of any selected quality in the _Upgrade to_ list.
  
### Basic examples using Quality Presets

Say you have a popular show that is easily available and you want HD episodes but not with large file sizes.  Your best choice may be the quality preset **HD 720p**.

However, some shows are tough to find with releases that can be mixed and unreliable.  In that situation, the best choice may be the quality preset **Any** to ensure you'll get a copy.

Maybe you're a quality freak and you need to get your 1080p fix.  If it's got to be the best for you, then your best choice may be the quality preset **HD 1080p**.
  
### Advanced examples using Quality Custom

1. _I only require WEB-DLs_  
    Select Quality **Custom** them multi-select **720p WEB-DL** and **1080p WEB-DL** from the _Initial_ quality list, optionally add **regex:web.?rip** to "**Ignore result...**", that's it  

2. _I'm an archivist and want it all!_  
    Select Quality **SD** (important step) then **Custom**, finally multi-select every quality in the _Upgrade to_ quality list.  As a warning: this will download **every** release that comes out for the show in order of increasing quality, as they are released

3. _I want a small HD version for watching now, and one 1080p quality for longer term_  
    a) Select preset **HD 720p** then **Custom** to set the _Initial_ list to HD 720p qualities  
    b) Multiselect _Upgrade to_ qualities **1080p HD TV**, **1080p WEB-DL**, and **1080p BluRay**  
    This will download progressively higher quality 1080p releases until reaching 1080p BluRay, only then will it stop (note that it can take months for this process to complete leaving you puzzled over why something downloaded if you forgot the setting)  

4. _I'd like to watch any version now, and collect only one 720p quality on its release_  
    a) First, select the quality preset **Any** then change the quality to **Custom** and check that all of the **Any** qualities are selected under _Initial_  
    b) Select the _Upgrade to_ qualities of **HD TV**, **720p WEB-DL**, and **720p BluRay**  
    c) Enable the _Upgrade once_ setting before saving  
    This will snatch a match and then follow that up with **a single 720p** quality episode that will also be snatched if required.  This is a maximum single upgrade process.
  
#### Qualities
The available individual qualities are:
<table>
<THEAD>
<tr>
  <th>Quality</th>
  <th>Filename contains</th>
</tr>
</THEAD>
<TBODY>
<tr>
  <td rowspan=3><b>SD TV</b></td><i>or</i>
  <td>pdtv, hdtv, dsr, <i>or</i> tvrip <i>..plus..</i> xvid, (x or h.)264/265, hevc, av1, <i>or</i> vp9<br /><u>but not</u> 720/1080/2160(i or p) and not hr.ws.pdtv.(x or h)264</td>
</tr>
<tr>
  <td>web or web(dl or rip) <i>..plus..</i> xvid, (x or h.)264/265, hevc, av1, <i>or</i> vp9<br /><u>but not</u> 720/1080/2160(i or p)</td>
</tr>
<tr>
  <td>xvid, divx, 480p, hevc, x265<br /><u>but not</u> 720/1080/2160(i or p)</td>
</tr>
<tr>
  <td><b>SD DVD</b></td>
  <td>dvdrip, brrip or bdrip <i>..plus..</i> xvid, divx, (x or h.)264/265, hevc, av1, <i>or</i> vp9<br /><u>but not</u> 720/1080/2160(i or p)</td>
</tr>
<tr>
  <td><b>HD TV</b></td>
  <td>(720p <i>or</i> hr.ws.pdtv) <i>plus</i> (x or h.)264/265, hevc, av1, <i>or</i> vp9<br />
  <u>but not</u> 1080/2160(i or p)</td>
</tr>
<tr>
  <td><b>RawHD TV</b></td>
  <td>720p or 1080i <b>and</b> mpeg-2, <i>or</i> 1080(i or p) <b>and</b> h264<br />
  <i>..plus..</i> hdtv</td>
</tr>
<tr>
  <td><b>1080p HD TV</b></td>
  <td>1080p <b>and</b> hdtv <b>and</b> x264
</tr>
<tr>
  <td rowspan=2><b>720p WEB-DL</b></td>
  <td>720p <i>..plus..</i> web(dl or rip), <i>or</i> itunes <b>and</b> (x or h)264</td>
</tr>
<tr>
  <td>720p <i>..plus..</i> web(dl or rip), <i>or</i> WEB, <b>and</b> (x or h)264 <i>or</i> 265</td>
</tr>
<tr >
  <td rowspan=2><b>1080p WEB-DL</b></td>
  <td>1080p <i>..plus..</i> web(dl or rip), <i>or</i> itunes <b>and</b> (x or h)264</td>
</tr>
<tr>
  <td>1080p <i>..plus..</i> web(dl or rip), <i>or</i> WEB, <b>and</b> (x or h)264 <i>or</i> 265</td>
</tr>
<tr>
  <td><b>720p BluRay</b></td>
  <td>720p <b>and</b> (x or h)264 <i>..plus..</i> bluray, hddvd, brrip <i>or</i> bdrip</td>
</tr>
<tr>
  <td><b>1080p BluRay</b></td>
  <td>1080p <b>and</b> x264 <i>..plus..</i> bluray, hddvd, brrip <i>or</i> bdrip</td>
</tr>
<tr>
  <td><b>2160p UHD 4K WEB</b></td>
  <td>2160p <i>..plus..</i> web(dl or rip) <b>and</b> (x or h)264 <i>or</i> 265</td>
</tr>
</TBODY>
<TFOOT>
<tr>
  <td colspan=2>* These settings discover files with media extensions... avi, mkv, mpg, mpeg, wmv, ogm, mp4, iso, img, divx, m2ts, m4v, ts, flv, f4v, mov, rmvb, vob, dvr-ms, wtv, ogv, 3gp, webm<br />
  * Currently x265 is per default in the global ignore list, to use remove it
  </td>
</tr>
</TFOOT>
</TABLE>
  
***