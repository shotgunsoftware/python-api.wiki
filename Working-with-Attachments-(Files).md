# Working With Attachments

## Introduction
As of Shotgun v2.2.0 the Attachment entity is available via the API. You can access Attachments directly to create and modify uploaded files, url links, and local files. This entity works a lot like other entity types within Shotgun with a few exceptions which are detailed below.

## Requirements
* Python API v3.0.3+
* Shotgun v2.2.0+

## Default structure
The following lists the default fields that Shotgun creates for Attachments. Your instance may look different. Many of these fields are optional, some are automatically filled in. These exceptions are listed below in the descriptions of each field.

* `description` *"string"* (Description)
* `this_file` *{dictionary}* (File) 
* `filename` *"string"* (File Name) 
* `file_size` *integer* (File Size) 
* `id` *integer* (Id)
* `attachment_links` *[list]* (Links) 
* `open_notes` *[list]* (Open Notes) * Read-only 
* `open_notes_count` *integer* (Open Notes Count) * Read-only
* `project` *{dictionary}* (Project) entity field linking the Attachment to a single Project
* `attachment_reference_links` *{dictionary}* (Reference For) multi-entity field for linking Attachment to multiple entities when used as reference
* `sg_status_list` *"string"* (Status) status field returned as the short code
* `tag_list` *[list]* (Tags) list of Tags linked to the Attachment as strings 
* `image` *"string"* (Thumbnail) url of the associated thumbnail
* `sg_type` *"string"* (Type) used to classify Attachments

### description
Optional field to provide descriptive text about the file.

### this_file
`this_file` is the actual file reference and is represented by a dictionary. Within the dictionary is a new `link_type` key which designates the Attachment as an uploaded file, a url link, or a local file. There are also additional keys returned for local files only. 

* **Uploads**
Designated by `link_type: 'upload'`, this is represents a file that was uploaded to Shotgun. Uploading files to Shotgun is currently done using the upload() method of the API. You cannot create an Attachment with an uploaded file directly.
```text
  {'content_type': 'image/jpeg',
   'link_type': 'upload',
   'name': 'western1FULL.jpg',
   'url': 'https://superdeathcarracer.shotgunstudio.com/file_serve/attachment/538'}
```
* **Web links**
Designated by `link_type: 'web'`, this is represents a url link. Examples include an 'http://' link to another server or a custom protocol used to launch a local application like 'rvlink://' or 'cinesync://'
```text
  {'content_type': None,
   'link_type': 'web',
   'name': 'Join GUN12158',
   'url': 'cinesync://session/GUN12158'}
```
* **Local Files**
Designated by `link_type: 'local'`, this is represents a local file link. Additional keys are provided in order to give access to the relative path information on other platforms. For more information on each of these key values see [[Working With Local Files]].
```text
  { 'content_type': 'video/quicktime',
    'link_type': 'local', 
    'name': 'my_test_movie.mov', 
    'local_path': '/Users/kp/Movies/testing/test_movie_002.mov' 
    'local_path_linux': '/home/users/macusers/kp/Movies/testing/test_movie_002.mov'
    'local_path_mac': '/Users/kp/Movies/testing/test_movie_002.mov'
    'local_path_windows': 'M:\\macusers\kp\Movies\testing\test_movie_002.mov'
    'local_storage': {'id': 1,
                      'name': 'Dailies Directories',
                      'type': 'LocalStorage'},
    'url': 'file:///Users/kp/Movies/testing/test_movie_002.mov'}
```

### filename
For uploaded files only. This is automatically assigned when the file is uploaded and stores the filename of the file.

### file_size
For uploaded files only. This is automatically assigned when the file is uploaded and stores the size of the file in bytes.

### id (read-only)
The internal unique Shotgun id for this Attachment

### attachment_links
A list of entity dictionaries used for linking Attachments to multiple entities. 

### open_notes (read-only)
A List of Note entities linked to the current Attachment that have a status that does not equal 'clsd'. This is a read-only field.

### open_notes_count (read-only)
An integer count of the list of Note entities linked to the current Attachment that have a status that does not equal 'clsd'. This is a read-only field.

### project (required)
Required field. The Project entity that this Attachment belongs to. This must be assigned when creating an Attachment.

### attachment_reference_links
Similar to attachment_links but used specifically for linking files to entities as reference. 

### sg_status_list
Standard status field for tracking statuses.

### tag_list
List of tags that are currently assigned to the Attachment.

### image
The url location of the thumbnail image assigned to this Attachments. For uploads, Shotgun automatically tries to create a thumbnail from the file using ImageMagick. Essentially, the formats that ImageMagick supports are the formats that Shotgun supports. Alternatively, you can assign your own thumbnail to an Attachment using the upload_thumbnail() method.

### sg_type
An optional field for designating different types of Attachments
