The VIVO Pump is deceptively simple.  A spreadsheet is used to update elements in VIVO.  What could go wrong?  Here we provide an overview of tests cases of various kinds.

# Entity Level Tests

1. No-op.  Round trip the entities by doing a get and an an update from the resulting spreadsheet.  Nothing should be added or subtracted.  NOTE: If filters are used, the get will "improve" the data and the first round trip will make
filter improvements to the data.  Subsequent round trips will be operating on the improved data and should then be a no-op.
1. Add entity.  Create new entities as per the definition.
1. Change entities.  See below.  Changes are at the element level.
1. Delete entities.  This is done using the "remove" column in the spreadsheet.

## Element level Tests

Individual elements in the spreadsheet are identified by row (entity) and column (path definition).  Path definitions lead to objects in VIVO triples.  

Unique|	Length|  ADC  | Examples
------|-------|-------|------------
 Yes  |    1  |   Add | Org Overview
 Yes  |    1  | Change| Org Overview
 Yes  |    1  | Delete| Org Overview
 Yes  |    2  |   Add | Org Mailing Address AddressLine2
 Yes  |    2  | Change| Org Mailing Address AddressLine2
 Yes  |    2  | Delete| Org Mailing Address AddressLine2
 Yes  |    3  |   Add | Grant Start Date
 Yes  |    3  | Change| Grant Start Date
 Yes  |    3  | Delete| Grant Start Date
 No   |    1  |   Add | Grant Concepts
 No   |    1  | Change| Grant Concepts
 No   |    1  | Delete| Grant Concepts
 No   |    2  |   Add | Grant Investigators; Org URL
 No   |    2  | Change| Grant Investigators; Org URL
 No   |    2  | Delete| Grant Investigators; Org URL
 No   |    3  |   Add | Grant Start Date
 No   |    3  | Change| Grant End Date
 No   |    3  | Delete| Grant End Date

# Functional and component tests

The definitions support various functions through components of the software.  Examples include enumeration and filtering.  Each must be tested.

 1. Component tests.  Each software component needs unit tests.
 1. Filter test.  Unit tests of filters.  Round trip testing of filters.
 1. Enumeration tests.  Unit tests of enumerations.  Round trip testing of enumerations.
 1. Handler tests.  Each handler (photo, TBA) will need unit and integration tests.

---
[Home](https://github.com/mconlon17/vivo-pump/wiki/)