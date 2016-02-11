# The To-Do List
(**High priority** and/or _Should be easy_)

#### General
* Benchmark tests
* Try to find breaking point (when does it take longer than X minutes to process X minutes of data?)
* Option to output error logs to file (for checking in on progress remotely)
* Multiple station correlation (Wes has logic in MATLAB)
* Publish! (SRL or JStatSoft)

#### Initial setup
* Eventually make setup interactive, rather than config file? (or make building of config file interactive)

#### Triggering
* Removing outright bad triggers (e.g., spikes, calibration pulses), set aside borderline cases: kurtosis complete in time and frequency domains, lots of bad triggers still getting through
* Try peak matching for faster initial correlation and alignment when trigger is late?

#### Correlation
* Handling of extremely large families (cross-correlation in parallel, smarter clustering?? use stack? subfamilies? kernelized least squares hashing?)

#### Tables

#### OPTICS / Clustering
* **Clustering optimization** (IncOPTICS? also cleaning up that code in general)

#### Plotting and Output
* Cluster stacks and clearer waveform plots
* Use timing to produce stacks on multiple stations from a single station run
* Build landing page
* Incorporate visualization of saved FFT for frequency content analysis?

# Known Bugs
* GIF rendering not consistently at 100 dpi? Affects GUI rendering!
* MPL chokes on plotting very large families (runs out of memory?)

# Recently Implemented
* Support for different sampling rates (was originally hard-coded to 100 Hz)
* Removed some hard coding in plotting, added padding
* Option to designate where waveform data come from: IRIS or waveserver
* Setup of configuration via config file
* Orphan expiration
* Store last ID and trigger time in header to pick up where last run left off
* Write control program that can be run as a cron job
* Error handling when encountering a gap or no data in waveserver/IRIS so script completes instead of just choking
* Correlation between cores to combine similar families
* Option to re-correlate all events (`deepClean()`)
* Realign clusters to core for slightly cleaner plotting and stacking, still a little buggy
* `backfill.py` now can be run as cron job instead of `single.py`
* `rtable.attrs.ptime` is now a time, can be used call `backfill.py` without a start time
* `backfill.py` now automatically creates plots and saves them to an output folder by group name
* Timeline/occurrence figure added: only showing families with X+ members, ordered by start time (but as result, cluster number on y-axis does not correspond to database)
* Option to initially populate with nearby previously cataloged events
* Found issue with numpy 1.10 causing code to run SUPER slow, updated dependencies
* `backfill.py` no longer complains about updating previd
* Check to ensure a duplicate does not already exist
* Fixed `trigger()` amax sometimes throwing ValueError for very small triggers when `on_off[n,0] == on_off[n,1]`
* mpld3 HTML output added for interacting with timeline and cores (removed, using Bokeh instead)
* Improved interactive occurrence timeline with Bokeh
* Build HTML pages to land on when clicking on a cluster in `timelineBokeh.html`
* Script for manual removal of clusters or correlated noise
* Finally fixed alignment issue!
* Streamline making plots for large numbers of families (don't rewrite stuff _every_ time)
* Fixed HUGE performance bottleneck in using get_where_list()
* Added GUI for family removal
* Added coincidence triggering with multiple stations
* Print catalog times by cluster to output file
* Short documentation written in Wiki
* Leftovers removed immediately prior to plotting
* Edited default settings
* Added manual workarounds to GUI not plotting all families (runs out at 255 rows)
* Fixed bottleneck in OPTICS on line 139 (was using python's sorted and zip, can replicate WAY faster with numpy)
* Removed catalog from html files, was super slow for large numbers of events
* Fixed bottleneck in creation of full C matrix
* Fixed bottleneck in finding alternate event to align to in `alignAll()`
* A few more small performance fixes in clustering
* Found source of 'leftovers' and fixed it
* Alignment optimization
* Now checks to make sure cores that correlate well have distances in ctable
* Plot of number of repeaters/clusters vs. time
* Recent timeline (only show what's been active in last N days)
* Cleaned up organization