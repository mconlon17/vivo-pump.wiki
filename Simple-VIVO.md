*a command line tool for managing data in VIVO using spreadsheets*

## The Basic Idea

## An Example

## Data In

Getting data into VIVO is simple using Simple VIVO.  You put the data you would like to add in a spreadsheet and save it as a "CSV File" -- a comma separated value file.  You can also use a tab separated file (TSV) or use any
delimiter of your choosing (specified in the configuration parameters of Simple VIVO.  For now, let's assume your
configuration is using a comma separated file.

You tell Simple VIVO the name of your spreadsheet and the name of your definition file.  That's it.  Simple VIVO
will add the data in your spreadsheet to the data in VIVO.

Let's say you wanted to add some new publications to your VIVO and your publications are stored in a spreadsheet called pubs.csv.  Let's further assume that you have a definition file that defines your spreadsheet -- many such definition files are provided with Simple VIVO -- see [[Provided Data Scenarios|simple-vivo#provided-data-scenarios]] below. You would use:

    python sv.py -a update -defn pubs_def.json -src pubs.csv

The data in `pubs.csv` will now be in VIVO.  Simple.

Let's look at the items on the command line to see what each signifies:

`python sv.py` is the way we tell our system to run the Simple VIVO program.  Your system administrator can confirm that this will work on your system.

`-a update` tells Simple VIVO that you want to update VIVO, using data from a source spreadsheet according to a definition.

`-defn pubs_def.json` tells Simple VIVO that you have a definition file called `pubs_def.json` that you would like to use to define the columns in your spreadsheet for the purpose of updating VIVO.

`-src pubs.csv` tells Simple VIVO that you have a data file called `pubs.csv` that will provide values to be added to VIVO.

## Data Out

Getting data out of VIVO is simple using Simple VIVO.  You specify the name of a definition file and the name of the file you want to store the data in.  Simple VIVO uses the definition file to access your VIVO, retrieve the data,
and return a spreadsheet.

To retrieve a list of the faculty at your institution, you would use:

    python sv.py -a get -defn faculty_def.json -src faculty.csv

The result is a new file called `faculty.csv` that contains the data for the faculty as defined by `faculty_def.json`

Each of the items on the command line are described below:

`python sv.py` is the way in which a python program such as `sv.py` is executed on your system.  Your system administrator can determine if this is how you will start Simple VIVO on your system.

`-a get` indicates to Simple VIVO that you want to get data from VIVO.  `-a` stands for "action".  So you are requesting the `get` action.

`-defn faculty_def.json` indicates to Simple VIVO that you will be using the `faculty_def.json` definition file.  This file must be available on your system.  If Simple VIVO can not find the definition file you specify, it will
provide an error message to that effect.

`-src faculty.csv`  indicates to Simple VIVO that the output spreadsheet will be called `faculty.csv`.  Once Simple VIVO runs, you will have a new file called `faculty.csv`.  You will be able to open the spreadsheet in Excel, Numbers, a text editor or other program.

## Round Tripping

Getting data into VIVO and getting data out look very similar.  The only difference is the action.  The same definition file is used to get the data and to update the data.  This insures that a spreadsheet that was produced by a "get" can be used by an "update".  

It is common to get data from VIVO, improve it in some way, and then provide it back to VIVO.  Suppose we were managing the organizations of our institution.  We may have noticed that several of the institutions in our VIVO were missing URLs to their web pages, or missing phone numbers.  We could use the steps below to improve the organizational data in our VIVO:

1.  Get the organizational data from VIVO:

    `python sv.py -a get -defn org_def.json -src org.csv`

1. Open `orgs.csv` in Excel or your favorite spreadsheet editor and make changes as needed -- provide missing phone numbers, URLs or making other changes such as correcting spelling in names or organizations.
1.  Put the improved data back in VIVO:

    `python sv.py -a update -defn org_def.json -src org.csv`

These steps are very common -- we get data from VIVO, improve it, and put the improved data back in VIVO.

## Provided Data Scenarios

Follow one of the provided scenarios to manage data in your VIVO. The most common scenarios for managing data regarding the scholarship of your institution are provided.

* [Dates](https://github.com/mconlon17/vivo-pump/wiki/dates)
* [Organizations](https://github.com/mconlon17/vivo-pump/wiki/organizations)
* [People](https://github.com/mconlon17/vivo-pump/wiki/people)
* [Positions](https://github.com/mconlon17/vivo-pump/wiki/positions)
* [Educational Background](https://github.com/mconlon17/vivo-pump/wiki/educational-background)
* [Awards and Honors](https://github.com/mconlon17/vivo-pump/wiki/awards-and-honors)
* [Publications](https://github.com/mconlon17/vivo-pump/wiki/publications)
* [Journals](https://github.com/mconlon17/vivo-pump/wiki/journals)
* [Publishers](https://github.com/mconlon17/vivo-pump/wiki/publishers)
* [Authors](https://github.com/mconlon17/vivo-pump/wiki/authors)
* [Grants](https://github.com/mconlon17/vivo-pump/wiki/grants)
* [Sponsors](https://github.com/mconlon17/vivo-pump/wiki/sponsors)
* [Teaching](https://github.com/mconlon17/vivo-pump/wiki/teaching)
* [Mentoring](https://github.com/mconlon17/vivo-pump/wiki/mentoring)
* [Service](https://github.com/mconlon17/vivo-pump/wiki/service)

## Adding Scenarios

Adding new scenarios requires a knowledge of the VIVO ontologies, as well as knowledge of the [[Pump Definition File|the-pump-definition-file]].  Studying the provided scenarios and the descriptions provided in this wiki will get you started.  You will find support on-line on the VIVO email lists and in the [VIVO Wiki](http://wiki.duraspace.org/display/VIVO).