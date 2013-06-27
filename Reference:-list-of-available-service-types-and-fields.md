### API Services Available

*   [schema_read()](#schema_read)
*   [schema\_field\_read()](#schema_field_read) 
*   [schema\_entity\_read()](#schema_entity_read)
*   [schema\_field\_delete()](#schema_field_delete) 
*   [schema\_field\_update()](#schema_field_update)
*   [schema\_field\_create()](#schema_field_create) 

<a name="schema_read"></a>
# schema_read() 

### Description 

`list` **schema_read**() 

Returns properties for all fields for all entities. 

### Parameters 

*   **none** 

### Returns 

*   `dict` A (nested) `dict` object containing a key/value pair for all fields of all entity types.  Properties that are 'editable': True, can be updated using the schema\_field\_update method.  

### Usage Example 

```python
# ----------------------------------------------
# Get full Shotgun schema
# ----------------------------------------------
result = sg.schema_read()
pprint(result)

```

example output (edited for brevity): 

```text
 {'ActionMenuItem': {'entity_type': {'data_type': {'editable': False, 'value': 'text'},  
                                      'description': {'editable': True, 'value': ''},  
                                      'editable': {'editable': False, 'value': True},  
                                      'entity_type': {'editable': False, 'value': 'ActionMenuItem'},  
                                      'mandatory': {'editable': False, 'value': False},  
                                      'name': {'editable': True, 'value': 'Entity Type'},  
                                      'properties': {'default_value': {'editable': False, 'value': None},  
                                                     'summary_default': {'editable': False, 'value': 'none'}}},  
                      'id': {'data_type': {'editable': False, 'value': 'number'},  
                             'description': {'editable': True, 'value': ''},  
                             'editable': {'editable': False, 'value': False},  
                             'entity_type': {'editable': False, 'value': 'ActionMenuItem'},  
                             'mandatory': {'editable': False, 'value': False},  
                             'name': {'editable': True, 'value': 'Id'},  
                             'properties': {'default_value': {'editable': False, 'value': None},  
                                            'summary_default': {'editable': False, 'value': 'none'}}},  
  ...  
  ...  
  ...  
  'ApiUser': {'created_at': {'data_type': {'editable': False, 'value': 'date_time'},  
              'description': {'editable': True, 'value': ''},  
              'editable': {'editable': False, 'value': True},  
              'entity_type': {'editable': False, 'value': 'ApiUser'},  
              'mandatory': {'editable': False, 'value': False},  
              'name': {'editable': True, 'value': 'Date Created'},  
              'properties': {'default_value': {'editable': False, 'value': None},  
                             'summary_default': {'editable': True, 'value': 'none'}}},  
 ...  
 ...  
 ...  
 } 
```


<a name="schema_field_read"></a>
# schema\_field\_read() 

### Description 

`list` **schema\_field\_read**(`string` *entity_type*, `string` *field_name*) 

Returns properties for a specified field (or all fields if none is specified) for the specified entity. 

### Parameters 

*   `string` **entity_type** (*required*)  
    The entity type to find (in CamelCase format). Example: HumanUser. 
*   `string` **field_name** (*optional*)  
    Specifies the field you want.  If this parameter is excluded,  data structures of \*all\* fields will be returned. 

### Returns 

*   `dict` a (nested) `dict` object containing a key/value pair for the field\_name specified and its properties, or if no field\_name is specified, for all the fields of the entity\_type.  Properties that are 'editable': True, can be updated using the schema\_field_update method.  

### Usage Example 

```python
# ----------------------------------------------
# Get schema for the 'shots' field on Asset
# ----------------------------------------------
result = sg.schema_field_read('Asset','shots')
pprint(result)

```

example output: 

```text
 {'shots': {'data_type': {'editable': False, 'value': 'multi_entity'},  
            'description': {'editable': True, 'value': ''},  
            'editable': {'editable': False, 'value': True},  
            'entity_type': {'editable': False, 'value': 'Asset'},  
            'mandatory': {'editable': False, 'value': False},  
            'name': {'editable': True, 'value': 'Shots'},  
            'properties': {'default_value': {'editable': False,  
                                             'value': None},  
                           'summary_default': {'editable': True,  
                                               'value': 'none'},  
                           'valid_types': {'editable': True,  
                                           'value': ['Shot']}}}} 
```

### Note 

Unlike how the results of a find() can be pumped into a create() or update(), the results of schema\_field\_read() are not compatible with the format used for schema\_field\_create() or schema\_field\_update(). If you need to pipe the results from schema\_field\_read() into a schema\_field\_create() or schema\_field\_update(), you will need to reformat the data in your script. 



<a name="schema_entity_read"></a>
# schema\_entity\_read() 

### Description 

`list` **schema\_entity\_read()** 

Returns all active entities and their display names. 

### Returns 

*   `dict` a (nested) `dict` object containing key/value containing the names and display names for all active entities. 

### Usage Example 

```python
# ----------------------------------------------
# Get all active entities and their display names
# ----------------------------------------------
result = sg.schema_entity_read()
pprint(result)

```

example output: 

```text
 {'ApiUser': {'name': {'editable': False, 'value': 'Script'}},  
  'Asset': {'name': {'editable': False, 'value': 'Asset'}},  
  'AssetLibrary': {'name': {'editable': False, 'value': 'Asset Library'}},  
  'Camera': {'name': {'editable': False, 'value': 'Camera'}},  
  'Candidate': {'name': {'editable': False, 'value': 'Candidate'}},  
  'CustomEntity01': {'name': {'editable': False, 'value': 'Picture'}},  
  'CustomEntity02': {'name': {'editable': False, 'value': 'Client'}},  
  'CustomEntity05': {'name': {'editable': False, 'value': 'Software'}},  
  'CustomEntity07': {'name': {'editable': False, 'value': 'Hardware'}},  
  'Cut': {'name': {'editable': False, 'value': 'Cut'}},  
  'CutItem': {'name': {'editable': False, 'value': 'Cut Item'}},  
  'DeliveryTarget': {'name': {'editable': False, 'value': 'Delivery Target'}},  
  'Element': {'name': {'editable': False, 'value': 'Element'}},  
  'EventLogEntry': {'name': {'editable': False, 'value': 'Event Log Entry'}},  
  'Group': {'name': {'editable': False, 'value': 'Group'}},  
  'HumanUser': {'name': {'editable': False, 'value': 'Person'}},  
  'Launch': {'name': {'editable': False, 'value': 'Launch'}},  
  'MocapPass': {'name': {'editable': False, 'value': 'Mocap Pass'}},  
  'MocapSetup': {'name': {'editable': False, 'value': 'Mocap Setup'}},  
  'MocapTake': {'name': {'editable': False, 'value': 'Mocap Take'}},  
  'MocapTakeRange': {'name': {'editable': False, 'value': 'Mocap Take Range'}},  
  'Note': {'name': {'editable': False, 'value': 'Note'}},  
  'Performer': {'name': {'editable': False, 'value': 'Performer'}},  
  'PhysicalAsset': {'name': {'editable': False, 'value': 'Physical Asset'}},  
  'Project': {'name': {'editable': False, 'value': 'Project'}},  
  'PublishEvent': {'name': {'editable': False, 'value': 'Publish Event'}},  
  'Release': {'name': {'editable': False, 'value': 'Release'}},  
  'Reply': {'name': {'editable': False, 'value': 'Reply'}},  
  'Review': {'name': {'editable': False, 'value': 'Review'}},  
  'ReviewItem': {'name': {'editable': False, 'value': 'Review Item'}},  
  'Revision': {'name': {'editable': False, 'value': 'Revision'}},  
  'Routine': {'name': {'editable': False, 'value': 'Mocap Routine'}},  
  'Scene': {'name': {'editable': False, 'value': 'Scene'}},  
  'Sequence': {'name': {'editable': False, 'value': 'Sequence'}},  
  'ShootDay': {'name': {'editable': False, 'value': 'Shoot Day'}},  
  'Shot': {'name': {'editable': False, 'value': 'Shot'}},  
  'Slate': {'name': {'editable': False, 'value': 'Slate'}},  
  'Task': {'name': {'editable': False, 'value': 'Task'}},  
  'TaskTemplate': {'name': {'editable': False, 'value': 'Task Template'}},  
  'TemerityNode': {'name': {'editable': False, 'value': 'Temerity Node'}},  
  'Ticket': {'name': {'editable': False, 'value': 'Ticket'}},  
  'TimeLog': {'name': {'editable': False, 'value': 'Time Log'}},  
  'Tool': {'name': {'editable': False, 'value': 'Tool'}},  
  'Version': {'name': {'editable': False, 'value': 'Version'}}}  
```


<a name="schema_field_delete"></a>
# schema\_field\_delete() 

### Description 

`boolean` **schema\_field\_delete**(`string` *entity_type*, `string` *field_name*) 

Will delete the field specified for the entity specified. 

### Parameters 

*   `string` **entity_type** (*required*)  
    The entity type to find (in CamelCase format). Example: HumanUser. 
*   `string` **field_name** (*required*)  
    The specific field to be deleted, must be the system name. 

### Returns 

*   `boolean` True if successful. 

### Usage Example 

```python
# ----------------------------------------------
# Delete sg_temp_field on Asset
# ----------------------------------------------
result = sg.schema_field_delete("Asset", "sg_temp_field")
pprint(result)

```

example output: 

```text
 True 
```


<a name="schema_field_update"></a>
# schema\_field\_update() 

### Description 

`boolean` **schema\_field\_update**(`string` *entity_type*, `string` *field_name*, `dict` *properties*) 

Updates the specified properties for the specified field on the specified entity.   Note that although the property name may be the key in a nested `dict`ionary, like 'summary_default', it is treated no differently than keys that are up one level, like 'description'.  See [example output][18] of schema\_field\_read(). 

 [18]: #schema_field_read_example_output

### Parameters 

*   `string` **entity_type** (*required*)  
    The entity type to find (in CamelCase format). Example: HumanUser. 
*   `string` **field_name** (*required*)  
    Specifies the field you want. 
*   `dict` **properties** (*required*)  
    A dictionary with key:value pairs where the key is the property to be updated and the value is the new value. 

### Returns 

*   `boolean` True if successful. 

### Usage Example 

```python
# ----------------------------------------------------------
#  Update the display name, summary_defalut, and description
# ----------------------------------------------------------
properties = {"name":"Test Number Field Renamed", "summary_default":"sum", "description":"this is only a test"}
result = sg.schema_field_update("Asset", "sg_test_number", properties)
pprint(result)

```

example output: 

```text
 True 
```


<a name="schema_field_create"></a>
# schema\_field\_create() 

### Description 

`string` schema\_field\_create(`string` *entity_type*, `string` *field_type,* `string` *display_name,* `dict` *properties*) 
  
Create a field of specified type on specified Asset.

### Parameters

*     `string` **entity_type** (*required*)
      The entity type (in CamelCase format). Example: HumanUser.
*     `string` **field_type** (*required*)
      The type of field you want to create.  Valid values are:
        *   checkbox
        *   currency
        *   date
        *   date_time
        *   duration
        *   entity
        *   float
        *   list
        *   number
        *   percent
        *   status_list
        *   text
        *   timecode
        *   url
*     `string` **display_name** (*required*)
      Specifies the display name of the field you are creating.  The system name will be created from this display name and returned upon successful creation.
*     `dict` **properties** (*optional*)
      Use this to specify other field properties such as the 'description' or 'summary_default'.

### Returns 

*   `string` the Shotgun system name for the new field. 

### Usage Example 

```python
# ------------------------------------------------------------
#  Create a text field through the api
# ------------------------------------------------------------
properties = {"summary_default":"count", "description":"Complexity breakdown of Asset"}
result = sg.schema_field_create("Asset", "text", "Complexity", properties)
pprint(result)

```