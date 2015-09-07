*a command line tool for managing data in VIVO using spreadsheets*

## The Basic Idea

## An Example

## Data In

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