**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | > [Frequently Answered Questions](Frequently-Answered-Questions) < | [Install Guides](Installation-Instructions)  
  
<h4>Python 3 <del>+ Python 2</del> compatibility plan</h4>
  
2026 Nov 09: Python 3.15.2 supported. Python 3.10.x support dropped. **Minimum required** 3.11.0  
2026 Aug 08: Python 3.14.7, 3.13.15 supported.  
2026 May 19: Python 3.14.6, 3.13.14 supported.  
2026 May 10: Python 3.14.5 supported.  
2026 Apr 09: Python 3.14.4, 3.13.13 supported.  
2026 Feb 04: Python 3.14.3, 3.13.12 supported.  
2025 Dec 08: Python 3.14.2, 3.13.11 supported.  
2025 Oct 11: Python 3.14.x supported.  
2025 Oct 11: Python 3.9.x support dropped. **Minimum required** 3.10.0  
2024 Dec 19: Python 3.13.x supported.  
2024 Oct 06: Python 3.8.x support dropped.  
2024 Oct 01: Python 3.12.7, 3.11.10, 3.10.15, and 3.9.20 supported.  
2023 Dec 10: Python 3.12.1 and 3.11.7 supported.  
2023 Oct 07: Python 3.12.0 and 3.11.6 supported.  
2023 Aug 25: Python 3.11.5, 3.10.13, 3.9.18, 3.8.18 supported.  
2023 Jun 07: Python 3.10.12, 3.9.17, 3.8.17 supported.  
2023 May 31: Python 3.11.4 supported.  
2023 May 27: Deleted legacy branches `master` and `develop`.  
2023 May 22: Python 3.7.x support dropped.  
2023 Apr 12: Python 3.11.3, and 3.10.11 supported.  
2023 Feb 08: Python 3.11.2, and 3.10.10 supported.  
  
2023 Jan 12: Python 2.7 development ends.  
Nearly four years have passed since the SickGear pledge to support Python 2 for "_a long time_" after its EOL date. Much has improved with Python 3 like execution speed and library support. Therefore, feature development is now stopped on the `develop/master` branches, and continues on new `dev` and `main` branches but **only** with Python 3. Sorry for the disruption, but there isn't a platform that fails to have an available Python 3 in 2023.  
  
* The new 'main' branch resumes releases at version 3.26.0 (continuing from 0.26.0 legacy)
* The new 'dev' branch resumes development at version 3.27.0
* The legacy branch 'master' is code frozen at release 0.26.0
* The legacy branch 'develop' is code frozen at release 0.26.0
  
q: Python 2.x is End-of-Line in 2020. Are you guys working on moving to Python 3.x?  
a: From 2019  
SG supported 2.7+ and 3.7+  
  
2022 Dec 17: Python 3.11.1, 3.10.9, 3.9.16, 3.8.16, and 3.7.16 supported.  
2022 Oct 18: Python 3.11.0 supported.  
2022 Oct 12: Python 3.10.8, 3.9.15, 3.8.15, and 3.7.15 supported.  
2022 Sep 09: Python 3.10.7, 3.9.14, 3.8.14, and 3.7.14 supported.  
2022 Aug 23: Python 3.10.6 supported.  
2022 Jun 06: Python 3.10.5 supported.  
2022 May 19: Python 3.9.13 supported.  
2022 Mar 28: Python 3.10.4, 3.9.12, 3.8.13, and 3.7.13 supported.  
2022 Jan 18: Python 3.10.2 and 3.9.10 supported.  
2021 Dec 07: Python 3.10.1 supported.  
2021 Nov 15: Python 3.9.9 supported.  
2021 Nov 06: Python 3.9.8 supported.  
2021 Aug 31: Python 3.8.12, 3.9.7 and 3.10.0 supported.  
2021 Jun 28: Python 3.7.11, 3.8.11 and 3.9.6 supported.  
2021 May 03: Python 3.8.10 and 3.9.5 supported.  
2021 Apr 05: Python 3.9.4 supported. **If upgrading** from 3.9.3 flush pip with `python -m pip cache purge`.  
2021 Apr 05: Do not use Python version 3.9.3 (recalled).  
<del>2021 Apr 03: Python 3.9.3 supported.</del>  
2021 Apr 03: Python 3.8.9 supported.  
2021 Feb 19: Python 3.9.2 supported.  
2021 Feb 19: Python 3.8.8 supported.  
2020 Dec 02: Python 3.9.1 supported.  
2020 Nov 21: Python 3.8.7 supported.  
2020 Oct 05: Python 3.9.0 supported.  
2020 Sep 24: Python 3.8.6 supported.  
2020 Jul 20: Python 3.8.5 supported.  
2020 Jul 14: Python 3.8.4 supported.  
2020 May 15: Python 3.8.3 supported.  
2020 Mar 15: Do not use Python version 3.7.6 or 3.8.1 - they both contain a bug flagged as critical.  
2020 Jan 10: SickGear is now operational with py3.7.1-3.9.x and py2.7.9-2.7.18 inclusive versions.  
<del>2019 Dec 27: **only** on the develop branch.</del>  
  
Given that the minimum supported 2.7.9 version is already years old without a major security issue, and also that 2.7.18 was released Apr 2020, the 2.7 "_EOL_" date is nothing to worry over, it simply means no new development for Python 2.x.  
  
[Python Maintenance releases](https://www.python.org/dev/peps/pep-0373/#id4)
  
> Being the last of the 2.x series, 2.7 will receive bugfix support until 2020. Support officially stops January 1 2020, but the final release will occur after that date.

Python 2 releases:
* **2.7.18 final was released 20 April, 2020**
* <del>2.7.18 release candidate early April, 2020</del>
* <del>2.7.18 code freeze January, 2020</del>
* <del>2.7.17 full release 2019 Oct 19</del>
* <del>2.7.17 release candidate 2019 Oct 05</del>
  
Bottom line, anyone that knows Python is not even slightly concerned over its EOL date. SG will support 3.7.1+ because it has the performance of 2.7 and will continue to support 2.7.9 to 2.7.18 inclusive. To be clear, effort put into the codebase means both Python 2 and 3 are supported, SickGear will NOT abandon Python 2.7 for a long time.

Finally, there is no need to risk issues for some users by changing `#!/usr/bin/env python2` in core files. It has always been documented to explicitly specify a Python binary when running SickGear e.g. `python sickgear.py` rather than just `sickgear.py` so those lines are ignored anyway.

<hr>
