#### The Basics

Additional Filter Presets are represented as a list of filte names (and optional parameters) that will be ANDed togheter. Each preset is of the form:

`[ <preset name>, <optional preset parameters> ]`

#### Example Use of Filter Presets

The following filters will return the latest Version of each Shot found by the 'filter' argument.

```python
filters = [ ["entity", "type_is", "Shot"] ]

additional_presets =  [ [ "LATEST", { "condition": "BY_ENTITIES_CREATED_AT" } ] ]

result = sg.find("Versions", filters=filters, additional_filter_presets=additional_presets)
```

Here's another example that further reduces the set of Versions that are associated to a specific Cut.

```python
filters = [ ["entity", "type_is", "Shot"] ]

additional_presets =  [
		[ "LATEST", { "condition": "BY_ENTITIES_CREATED_AT" } ],
		[ "CUT_SHOT_VERSIONS", { "cut_id": 1 } ],
	]

result = sg.find("Versions", filters=filters, additional_filter_presets=additional_presets)
```


#### Supported Presets:

##### 'LATEST'

Parameters:

*   `string` **condition** (*required*)
    The name of the condition to apply to the LATEST filter. Example: 'BY_ENTITIES_CREATED_AT'.

Supported conditions by entity type:

    Entity Type  Condition                                          Description
    -----------  ---------                                          -----------
	Version      'BY_ENTITIES_CREATED_AT'                           Group together Versions that are
	                                                                linked to the same entity.

                 'BY_PIPELINE_STEP_NUMBER_AND_ENTITIES_CREATED_AT'  Find Versions that are linked to
                                                                    tasks and sort them by decreasing step
                                                                    number so the Versions associated to
                                                                    the highest step_number will be kept
                                                                    when selecting the latest Version.

    Cut          'BY_REVISION_NUMBER'                               For all cuts that have the same code,
                                                                    sort the CUts in decreasing revision_number
                                                                    so the cut that has the highest revision_number
                                                                    will be kept when selecting the latest Cut.

Description:

Using the 'condition' parameter to group and sort items in the result set,
return the entity with the latest "created_at" date.

Note: Only a single 'LATEST' preset can be used in any request.

##### 'CUT_SHOT_VERSIONS'

Parameters:

*   `int` **cut_id** (*required*)
    The id of the cut we are interested in.

Supported entity type:

*	Version

Description:

Returns all Versions indirectly associated to the Cut with the given cut_id, via the Shots
that are associated to the CutItems of the Cut.

This allows to quickly select a reduced set of Versions that we are related to a given Cut.

