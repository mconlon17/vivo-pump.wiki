Simple VIVO is a command line interface to the Pump.

# Command Line Tests

Function  | Verbose | Def    |  Spreadsheet | Example
----------+---------+--------+--------------+--------
get       |    Yes  |  None  |   None       | sv -v 
get       |    Yes  |  None  |   Good       |
get       |    Yes  |  None  |   Poor       |
get       |    Yes  |  Good  |   None       |
get       |    Yes  |  Good  |   Good       |
get       |    Yes  |  Good  |   Poor       |
get       |    Yes  |  Poor  |   None       |
get       |    Yes  |  Poor  |   Good       |
get       |    Yes  |  Poor  |   Poor       |
get       |    No   |  None  |   None       |
get       |    No   |  None  |   Good       |
get       |    No   |  None  |   Poor       |
get       |    No   |  Good  |   None       |
get       |    No   |  Good  |   Good       |
get       |    No   |  Good  |   Poor       |
get       |    No   |  Poor  |   None       |
get       |    No   |  Poor  |   Good       |
get       |    No   |  Poor  |   Poor       |
update    |    Same |  Same  |   Same       | Same 18 cases
summarize |    Same |  Same  |   Same       | Same 18 cases
serialize |    Same |  Same  |   Same       | Same 18 cases