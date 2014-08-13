### TO-DO LIST (in no particular order):

* Build the wiki
* Support for different sampling rates (currently hard-coded to 100 Hz)
* Dealing with 'leftovers' in the clustering
* Removing outright bad triggers (e.g., spikes, calibration pulses), set aside borderline cases?
* Visualization/plotting, interactive is a plus (waveforms, timeline of events, etc.)
* Use timing to produce stacks on multiple stations from a single station run
* Handling of extremely large families (cross-correlation in parallel, smarter clustering??)
* Interactive setup of configuration
* Orphan expiration
* Clustering optimization (IncOPTICS? also cleaning up that code in general)
* Multiple station handling
* Benchmark tests
* Option to initially populate with nearby cataloged events (would also need to know to not count these twice)