### To-do List (in no particular order):
* Build the wiki / document
* Test (incorporate?) peak matching for faster initial correlation
* Dealing with 'leftovers' in the clustering
* Visualization/plotting, interactive is a plus (waveforms, timeline of events, etc.)
* Handling of extremely large families (cross-correlation in parallel, smarter clustering?? use stack? subfamilies?)
* Interactive setup of configuration
* Orphan expiration
* Clustering optimization (IncOPTICS? also cleaning up that code in general)
* Multiple station handling
* Benchmark tests
* Option to initially populate with nearby previously cataloged events (would also need to know to not count these twice)
* Publish! (SRL or JStatSoft)

### In progress (not fully implemented)
* Removing outright bad triggers (e.g., spikes, calibration pulses), set aside borderline cases: kurtosis complete in time and frequency domains, lots of bad triggers still getting through
* Use timing to produce stacks on multiple stations from a single station run

### Completed
* Support for different sampling rates (currently hard-coded to 100 Hz)