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

The entity_def includes elements used to describe the rows of the spreadsheet.

### entity_sparql\*

### type\*
Indicates the rdf:type of each row of the spreadsheet.  In an update, each new entity will have this type.  The VIVO
inferencer will supply "parent" types from the ontology.  So, for example, indicating that the rows are type
PopulatedPlace, the inferencer will supply the parents: Continuant (obo), Entity (obo), Geographic Location (vivo), 
Geographic Region (vivo), Geopolitical Entity (vivo), Immaterial Entity (obo), Independent Continuant (obo), 
Location (vivo), Populated Place (vivo), Spatial Region (obo), Thing.

### order_by

Indicates the name of a column or columns that will be used to order the resulting spreadsheet.  If no order by is
given, the resulting data will be provided in URI order.

## column_defs\*

The column_defs specify the columns of the spreadsheet.  There is one column name for each column in the spreadsheet.

Two column names are reserved words, used by the Pump:

Name   | Purpose
-------|--------
uri    | will contain the URI of the entity.
remove | The remove column is optional.  

If present, it can be used to remove entities from VIVO during an update by
putting the word "remove" on a row in the spreadsheet in the remove column.

For a get, the column_defs define the output spreadsheet.  The resulting spreadsheet will contain one column for each
column_def, plus a URI column.  The columns in the spreadsheet will appear in the order of the column_defs in the
definition file.

For an update, the the source spreadsheet may contain columns not defined in the definition file.  These columns are 
ignored.  The definition file may contain column_defs not found in the source file.  These column_defs are ignored.
RDF is generated only for columns found in *both* the column_defs and the columns of the source spreadsheet.

### Column name\*

Column names are specified in the definition file as shown in the example ("name" and "state").  Column names can
be any length, upper and or lower case, with or without punctuation and spaces.  

Whatever appears as a column name
in the definition file will appear as a column name in the output spreadsheet produced by get.
  
In an update, the column name in the source must match the column name in the definition file *exactly*.  Simple
column names are preferred as a consequence.

#### The column_def is a list\*

Each column_def is a list, as indicated by the brackets \[ \].  These lists describe the "path" from the entity to 
the attribute represented by the column value.  Paths may be of length 0, 1, 2 or 3.  Lists of length zero are used
to specify desired columns that will not be processed.  For example:

    notes: [
    ]
    
is valid and indicates that the spreadsheet has (update) or will have (get) a column called "notes".  Nothing will be
done with this column.

A length one list indicates that the entity has a predicate which has an object. Many VIVO attributes can be specified
using length one paths.  A common example is label.  The label of an entity is specified using a triple of the form

    <entity_uri>  rdfs:label  "label_literal_value"
    
See the cities example above.  It specified that the first column of the spreasheet will be called "name".  This 
column is then defined to be a length 1 path (the list has one element).  The element is a dictionary as indicated by 
the brackets.  The dictionary has two key values, "predicate" and "object".  This is *required*.  Every column
definition is a list, every list element is a dictionary, every dictionary has two key values, "predicate" and object".

So for a length one path, this looks like:

    "name": [
        {
            "predicate": {
            },
            "object": {
            }
        }
    ]
    
So for a length two path, this looks like:

    "name": [
        {
            "predicate": {
            },
            "object": {
            }
        },
        {
            "predicate": {
            },
            "object": {
            }
        }
    ]
    
There are two dictionaries in the list.  Each dictionary has exactly two elements.  One element must have the 
key "predicate," the other has the key "object."  The length two path definition indicates that the entity
has a predicate that refers to an intermediary object, and that object in turn has a predicate and that the object 
of the second predicate is the attribute that appears in the spreadsheet.  While this appears to be complex
at first, it becomes clearer as examples are studied, and figures showing these relationships are examined.

Length three paths are similar.  The length three column_def looks like:

    "name": [
        {
            "predicate": {
            },
            "object": {
            }
        },
        {
            "predicate": {
            },
            "object": {
            }
        },
        {
            "predicate": {
            },
            "object": {
            }
        }
    ]
    
And the meaning is analogous to the length two path.  The entity has a predicate the refers to an intermediate
object that in turn has a predicate referring to a second intermediate object that in turns refers to an object that
is the attribute that appears in the spreadsheet.  VIVO has a number of three length paths attributes as you will see
in the examples. 

There are no four length paths in VIVO and length four paths are not supported by the Pump.  Definition files with
length four paths will be flagged as invalid.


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
