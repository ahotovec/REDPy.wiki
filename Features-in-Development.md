# The To-Do List
(**High priority** and/or _Should be easy_)

#### General
* **Build out the wiki and document how the code works**
* Benchmark tests
* Try to find breaking point (when does it take longer than X minutes to process X minutes of data?)
* Option to output error logs to file (for checking in on progress remotely)
* Clean up print statements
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
* Clustering optimization (IncOPTICS? also cleaning up that code in general)
* Line 139 in `optics.py set_reach_dist(): return sorted(zip(...))` does not scale!

#### Plotting and Output
* Cluster stacks and clearer waveform plots
* Use timing to produce stacks on multiple stations from a single station run
* Build landing page
* Incorporate visualization of saved FFT for frequency content analysis?
* Plot of number of repeaters/clusters vs. time
* Recent timeline (only show what's been active in last N days)

# Known Bugs
* `makeOrderedWaveformPlot()`: some lines look empty sometimes, think this may actually be a triggering issue on data gaps
* `mergeFamilies()`: numexpr complains with large (N?) families, line 319; also buggy for other reasons
* Ian found an edge case with his data that needs better error handling; looking into it...
* GIF rendering not consistently at 100 dpi? Affects GUI rendering!
* GUI doesn't always scroll to end for large number of families?
* Memory limitations in plotting large families (5000+ members)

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
* Timeline/occurrence figure added: colored by (1-reachability), only showing families with 3+ members, ordered by start time (but as result, cluster number on y-axis does not correspond to database)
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
* Leftovers removed immediately prior to plotting
* Edited default settings