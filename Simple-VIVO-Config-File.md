The Simple VIVO configuration (config) file tells Simple VIVO about your VIVO, what you would like to have done, and 
how you would like to do it.  Simple VIVO command line parameters override the values in the config file.  In this way, the config file can say what you usually do, and the command line can say what you would like done in this 
particular run.

For example, if you have a config file that tells Simple VIVO everything it needs to know to update the people in
your VIVO, you can run Simple VIVO using

```
python sv.py
```

No parameters are needed.  But if you would like to see all the internal messages that Simple VIVO generates while it is working, you can use:

```
python sv.py -v
```

You can get a complete list of all the command line parameters by using

```
python sv.py -h
```

By default, Simple VIVO expects your config file to be named `sv.cfg`.  But you can call it whatever you would like and tell Simple VIVO the name of your config file on the command line.  

For example, suppose you name your config file 'uf_production_sv.cfg`, which might be a good name if you are at the University of Florid and your config file is describing the production environment.  You would run Simple VIVO using:

```
python sv.py -c uf_production_sv.cfg
```

# Config file parameters