## Basic Logic ##
1. Data are downloaded and run through an STA/LTA triggering algorithm, filtered for obviously bad triggers (moved to [jtable](#deleted-and-junk-tables) for testing if considered 'junk')
2. Each trigger is cross-correlated with any manually deleted events in [dtable](#deleted-and-junk-tables).
3. If it correlates, it's thrown out. If it doesn't, is cross-correlated with any events in [otable](#orphan-table).
4. If it correlates, it grabs any orphans it correlated with. If it doesn't, is cross-correlated with 'core' events in [rtable](#repeater-table). The 'core' is a representative waveform for each family.
5. If it correlates with any cores (at just below the threshold), it is further cross-correlated with the rest of the events in the family for each core matched/nearly matched. Any cross-correlations above the threshold are written to [ctable](#correlation-table), and the trigger and any orphans it brought with are written to [rtable](#repeater-table) as long as it correlates above the threshold for at least one other event. If it did not correlate with any events in [rtable](#repeater-table) but brought orphans with it, they are all appended to [rtable](#repeater-table) as a new family. New families initiate [clustering with OPTICS](#clustering-with-optics).
6. If it does not correlate with any cores or orphans, the trigger is appended to [otable](#orphan-table) as an orphan and assigned an expiration date.
7. Repeat for all triggers.
8. Remove 'expired' orphans from [otable](#orphan-table).
9. Update plots.
10. Repeat for next data chunk.
11. (Optional) Manual removal of families moves 'cores' to [dtable](#deleted-and-junk-tables).

## Saving to File: PyTables ##
[PyTables](http://www.pytables.org/) is a framework for handling and storing large amounts of hierarchical data. Think of it like a database where all the information for REDPy is stored on the disk. Each `*.h5` file contains tables with different information. For example, each row in the [otable](#orphan-table) or [rtable](#repeater-table) corresponds to an individual event, and each column describes that event. One of the nice things about PyTables is the ability to store numpy arrays into cells, allowing us to easily store waveforms and Fourier transforms to save computation time.

### Orphan Table ###
The [otable](#orphan-table) contains rows corresponding to triggers that do not currently have any matches. Each orphan has a unique time where it will 'expire' and be removed from the system permanently, based on its signal to noise ratio. This allows REDPy to have a limited memory of the past, with a shorter memory for small events and longer memory for large events.

The columns contained in the orphan table are as follows (with type):
* `id`: unique ID number for the event (integer)
* `startTime`: UTC time of start of the waveform (string)
* `startTimeMPL`: matplotlib number associated with time (float)
* `waveform`: Waveform data (ndarray)
* `windowStart`: "trigger" time, in samples from start (integer)
* `windowCoeff`: amplitude scaling for cross-correlation (float)
* `windowFFT`: Fourier transform of window (complex ndarray)
* `windowAmp`: amplitude in first half of window (float)
* `expires`: UTC time of when orphan should no longer be considered (string)

### Repeater Table ###
(Layout of rtable)

### Correlation Table ###
(Layout of ctable)

### Deleted and Junk Tables ###
(Other miscellaneous tables for testing/deletion)

## Clustering with OPTICS ##
(What OPTICS is, why we're using it)
