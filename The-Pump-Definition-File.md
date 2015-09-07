Every use of the Pump is defined by a pump definition file, which describes the correspondence between the data
in the spreadsheet and the data in VIVO.  Rows in the spreadsheet correspond to entities in VIVO.  The rows in a 
spreadsheet might represent people, for example.  Columns in the spreadsheet represent "paths" to attributes in VIVO.  
This will become clearer as we see examples of how paths are used to define the way in which the Pump will
get or update values in VIVO.  The cells in the spreadsheet represent attribute values in VIVO.

The pump definition file is always in JSON format.

## Minimum definition

A minimum definition includes the required elements (marked with an asterisk below) in the required structure.

The definition file shown below is for a simple example maintaining cities (VIVO calls these PopulatedPlaces) each with
two columns -- a name and a US state.  For example, Chicago is in Illinois.  

The entity_def defines the rows of the spreadsheet.  The column_defs define the columns of the spreadsheet.  Each
column def is a list of "paths."  Each path is a dictionary.  Each dictionary has two named elements -- "predicate" and
"object".  The predicate element is also a dictionary, as is the object element.  This is the required structure.

The remainder of this document describes the elements, their purpose and whether they are required.

    {
        "entity_def": {
            "entity_sparql": "?uri a vivo:PopulatedPlace .",
            "type": "http://vivoweb.org/ontology/core#PopulatedPlace"
        }, 
        "column_defs": {
            "name": [
                {
                    "predicate": {
                        "single": true,
                        "ref": "http://www.w3.org/2000/01/rdf-schema#label"
                    },
                    "object": {
                        "literal": true
                    }
                }
            ],
            "state": [
                {
                    "predicate": {
                        "single": true,
                        "ref": "http://purl.obolibrary.org/obo/BFO_0000050"
                    },
                    "object": {
                        "literal": false,
                        "enum": "states_enum.txt"
                    }
                }
            ]
        }
    }

## entity_def\*

### order_by

### entity_sparql\*

### type\*

## column_defs\*

### Column name\*

#### The Column path is a list\*

#### predicate\*

##### ref\*

##### single\*

##### include

#### object\*

##### datatype

##### literal\*

##### name

##### enum

##### filter

##### handler

##### type

##### lang

##### qualifier

##### label
