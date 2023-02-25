**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | > [Frequently Answered Questions](Frequently-Answered-Questions) < | [Install Guides](Installation-Instructions)  
  
<a name="find"></a>
<h4>Episode item remains "Snatched" and won't change to "Downloaded"</h4>
  
You must **NOT** set a client download folder anywhere near a show root folder as this will fail by design.
  
For example...  
  
a parent folder that contains processed items...  
`/path/to/Media_Volume/SG/TV/`  
  
while downloading directly to somewhere under...  
`/path/to/Media_Volume/SG/TV/`  
  
will be ignored, and those files will not be processed; for file security.  
  
Solution...
  
Change your client downloader path from...  
`/path/to/Media_Volume/SG/TV/`  
  
to something like...  
`/path/to/Media_Volume/Incoming/SG/`  

  
<hr>
