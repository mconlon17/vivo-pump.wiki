The methods and instance variables of the Pump are used by programmers to define and perform the work of the pump.

## Pump Methods

The Pump has four methods.  None of the pump methods have parameters.  Each is called simply by name.  See below.

### summarize

The summarize() method describes the operation that will be performed by the Pump as configured.  It lists the values of the instance variables, the enumerations, the get_query, and the update_def. A single string with newlines is produced.

````python
p = Pump()
print p.summarize()
```

### serialize

The serialize methods produces a string version of the instance variables and update definition.

```python
p = Pump()
print p.serialize() 
```

Future:  Should be suitable for round tripping back into the Pump as a state.  

### get

get() performs the Pump get operation, querying VIVO according to the definition, returning a spreadsheet data structure, and writing that structure to the output file specified by the Pump instance variables.  get() returns the number of rows in the output spreadsheet.

### update

## Instance variables

See [Pump Arguments](https://github.com/mconlon17/vivo-pump/wiki/pump-arguments)