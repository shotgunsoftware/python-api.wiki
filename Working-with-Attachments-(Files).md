# Working With Attachments

## Introduction
With Shotgun v2.2.0 the Attachment entity is now available via the API. You can access Attachments directly to create and modify uploaded files, url links, and local files. This entity works a lot like other entity types within Shotgun with a few exceptions which are detailed below.

## Requirements
* Python API v3.0.3+
* Shotgun v2.2.0+

## Default structure
* **`description`** `"string"` (Description) 
optional description for the Attachment
* **`this_file`** `{dictionary}` (File) 
the actual file reference
* **`filename`** `"string"` (File Name)
name of the file
* `file_size` `integer` (File Size)
size of the file
* `file_extension` `"string"` (File Type)
the file's extension
* `id` `integer` (Id)
internal unique Shotgun id
* `attachment_links` `[list]` (Links)
multi-entity field for linking the Attachment to multiple entities
* `open_notes` (Open Notes) **not currently available from the API**
* `open_notes_count` (Open Notes Count) **not currently available from the API**
* `project` `{dictionary}` (Project) 
entity field linking the Attachment to a single Project
* `attachment_reference_links` `{dictionary}` (Reference For) 
multi-entity field for linking Attachment to multiple entities when used as reference
* `sg_status_list` `"string"` (Status) 
status field returned as the short code
* `tag_list` `[list]` (Tags) 
list of Tags linked to the Attachment as strings 
* `image` `"string"` (Thumbnail) 
url of the associated thumbnail
* `sg_type` `"string"` (Type)
used to classify Attachments

### this_file
The internal field name `this_file` is the actual file reference and is represented by a dictionary. Within the dictionary is a new `link_type` key which designates the Attachment as an uploaded file, a url link, or a local file. There are also additional keys returned for local files only. 
