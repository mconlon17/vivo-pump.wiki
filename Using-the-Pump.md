``The Pump can be used from the command line, using a delivered main program called Simple VIVO (`sv`)

    python sv.py -defn my_definition_file.json -src my_spreadsheet_file.csv -a get

The Pump can also be used from a Python program by importing the pump, creating a pump object and calling
a method on it:

```python
    import pump
    p = Pump(defn='my_definition_file.json')
    p.get('my_spreadsheet.csv')
```