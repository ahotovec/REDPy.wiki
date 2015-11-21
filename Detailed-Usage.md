(still working on this)

Once dependencies are installed and REDPy is downloaded, REDPy can be run out of the box with the following commands to test if the code is working on your computer:  
`>> python initialize.py`  
`>> python backfill.py -s 2004-09-22 -e 2004-09-24`

This will download two days of data during the beginning of the 2004 eruption of Mount St. Helens, where several repeating earthquakes are sure to be found. `initialize.py` sets up the hdf5 pytable where data are stored, and creates all the necessary folders. `backfill.py` fills the table with data between a given start and end date, if provided. If no dates are provided, it will attempt to fill up to the current date and assumes a starting time based on whether or not data exist in the table. If data exist, it will pick up from the time of the last trigger in the table, if not it will download only the last N seconds (defined in configuration file). The table can also be populated from a CSV catalog using `catfill.py`; an example catalog `mshcat.csv` is included that will work with the default configuration.

REDPy is configured using a .cfg file. The default file is `settings.cfg`, but the `-c` flag can be used to specify a different .cfg file.

Images are output to a folder with the same name as the 'group name' in the configuration file.

Typing `-h` after each script will bring up a help usage with options.