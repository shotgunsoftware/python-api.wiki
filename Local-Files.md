# Working With Local Files

## Introduction
We added support for [[linking to local files|https://support.shotgunsoftware.com/entries/235640-linking-to-local-files]] in the UI in v2.1. This doc covers how to work with these local file links using the API.

## Requirements
* Python API v3.0.3+
* Shotgun v2.1.10+

## Structure of file/link field values
There is a new key to the dictionary that represents file/link fields called `link_type` which can be one of `['local', 'upload', 'url']`. This is to help determine what type of link value of the field is. For those values that are local file links, there are additional keys that are also available:

* `file_storage`: a dictionary representing which LocalStorage entity is applied for this local file link
* `local_path_mac`: full path to file on a Mac as defined by the LocalStorage (or None if no Mac path is set)
* `local_path_linux`: full path to file on a Mac as defined by the LocalStorage (or None if no Linux path is set)
* `local_path_windows`: full path to file on a Mac as defined by the LocalStorage (or None if no Windows path is set)
* `local_path`: the full path to the file on the current platform. The Python API tries to determine the platform it is currently running on and then copies the value from the corresponding key above to this field for convenience.
* `url`: a `file://` link provided for convenience pointing to the value in the `local_path`

## Reading local file fields

```python
fields = ['sg_uploaded_movie']
result = sg.find('Version', [['id', 'is', 123]], fields)
```

Returns:

```text
{'id':123,
 'sg_uploaded_movie': { 'content_type': None,
                        'link_type': 'local', 
                        'name': 'my_test_movie.mov', 
                        'local_path': '/Users/kp/Movies/testing/my_test_movie.mov' 
                        'local_path_linux': '/home/users/macusers/kp/Movies/testing/my_test_movie.mov'
                        'local_path_mac': '/Users/kp/Movies/testing/my_test_movie.mov'
                        'local_path_windows': 'M:\\macusers\kp\Movies\testing\my_test_movie.mov'
                        'local_storage': {'id': 1,
                                          'name': 'Dailies Directories',
                                          'type': 'LocalStorage'},
                        'url': 'file:///Users/kp/Movies/testing/escalator_action.mov'}, 
 'type': 'Version'}
```
**Note:** When viewing results that include file/link fields with local file link values, all of the keys will be returned regardless of whether there are values in them. So in the above example, if there was no windows path set for the local storage, `local_path_windows` would be `None`.


## Modifying local file fields



