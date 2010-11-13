# Working With Attachments

## Introduction
As of Shotgun v2.2.0 the Attachment entity is available via the API. You can access Attachments directly to create and modify uploaded files, url links, and local files. This entity works a lot like other entity types within Shotgun with a few exceptions which are detailed below.

## Requirements
* Python API v3.0.3+
* Shotgun v2.2.0+

## Default structure
The following lists the default fields that Shotgun creates for Attachments. Your instance may look different. Many of these fields are optional, some are automatically filled in. These exceptions are listed below in the descriptions of each field.

* `description` *"string"* (Description)
* `this_file` *{dictionary}* (File) the actual file reference
* `filename` *"string"* (File Name) name of the file
* `file_size` *integer* (File Size) size of the file
* `file_extension` *"string"* (File Type) the file's extension
* `id` *integer* (Id) internal unique Shotgun id
* `attachment_links` *[list]* (Links) multi-entity field for linking the Attachment to multiple entities
* `open_notes` (Open Notes) **not currently available from the API**
* `open_notes_count` (Open Notes Count) **not currently available from the API**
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
* **URLs**
Designated by `link_type: 'url'`, this is represents a url link. Examples include an 'http://' link to another server or a custom protocol used to launch a local application like 'itms://'
```text
  {'content_type': 'image/jpeg',
   'link_type': 'upload',
   'name': 'western1FULL.jpg',
   'url': 'https://superdeathcarracer.shotgunstudio.com/file_serve/attachment/538'}
```
* **Local Files**
Designated by `link_type: 'upload'`, this is represents a file that was uploaded to Shotgun. Uploading files to Shotgun is currently done using the upload() method of the API. You cannot create an Attachment with an uploaded file directly.
```text
  {'content_type': 'image/jpeg',
   'link_type': 'upload',
   'name': 'western1FULL.jpg',
   'url': 'https://superdeathcarracer.shotgunstudio.com/file_serve/attachment/538'}
```

