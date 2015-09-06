Dates in VIVO are just like other things in VIVO -- they have URI and they have attributes.  Unlike other things, however, VIVO creates the same dat many time, giving each its own URI.

Using Simple VIVO, we can create a set of dates for VIVO that are available for reuse in managing all other entities.

For example, when entering a publication in VIVO, one is asked to enter the date of the publication.  Rather than create a new date for each publication, we can create a set of dates that are reused for *all* publications.  This have several advantages over creating dates for each publication:

1.  It's semantically correct.  Having two dates that represent the same thing (the same date) but have different URI is not semantically correct.
1.  It is simpler.  There is only one "December 18, 1993."  All things that need to refer to this date need to refer to the same entity in VIVO.
1.  It saves space.  As VIVO grows and adds publications, it adds dates.  But this is unnecessary.  There is a "slow growing" number of dates (one per day!)
1.  It supports look-up by date.  Rather than find all the entities with the same date value and then finding all the things associated with each of those values, we can find all things associated with the single entity that represents the date of interest.

# Date Precision

VIVO Supports the concept of "date precision."  This is a little unusual in the big world of data management, so let's take a look at what VIVO can represent.

| VIVO date precision | Example| Since Jan 1, 1900  until Jan 1, 2035|
----------------------|--------|-------------------|
| <http://vivoweb.org/ontology/core#yearMonthDayPrecision> | "1993-12-18" |49,309 |
| <http://vivoweb.org/ontology/core#yearMonthPrecision>    | "1993-12"    | 1,620 |
| <http://vivoweb.org/ontology/core#yearPrecision>         | "1993"       | 135 |

