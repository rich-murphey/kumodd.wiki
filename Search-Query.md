Use search query to limit results by the file's metadata.

## Examples

Download all files names that match \*2014\*:

	./kumodd -d all -q "title contains '2014'"

Download all files except files names that match \*hello\*:

	./kumodd -d all -q "not name contains 'hello'"

Download all files that contain the word 'thorax'. This is a full text search of file contents.

	./kumodd -d all -q "fullText contains 'thorax'"

Download all files edited by a given user:

	./kumodd -d all -q "'john.doe@gmail.com' in writers"

Download all files modified on or after 1/1/2012 00:00:00 UTC:

	./kumodd -d all -q "modifiedTime > '2012-01-01T00:00:00'"

Download all files created in 2010 and 2011:

	./kumodd -d all -q "( createdTime >= '2010-001-01T00:00:00' ) and ( createdTime < '2012-001-01T00:00:00' )" 

Dates are in RFC3339 format, and the default timezone is UTC.

For more details on the query syntax, see the [Google Drive API Referencce](https://developers.google.com/drive/api/v3/search-shareddrives).

Results include files in the trash. Files from the trash have the metadata attribute,
labels.trashed == true.

Results will include malware or other abusive files if present. Kumodd does this by
setting acknowledgeAbuse=true when downloading files from Google Drive.

## Equivalent Filters

Filters are predefined queries for classes of documents, such as doc or image.  Filters
can be combined with queries.  [How to Use
Kumodd](https://github.com/rich-murphey/kumodd/wiki/How-to-Use-Kumodd) shows examples of
using filiters. Each filter has an equivalent query, as follows.


Filter | Equivalent Query
:----- | :-----
all | "" (All files)
doc | mimetype contains 'application/msword' or <br/>  mimetype contains 'application/vnd.openxmlformats-officedocument.wordprocessingml' or <br/> mimetype contains 'application/vnd.ms-word' or <br/> mimetype contains 'application/vnd.google-apps.document'
 xls |  mimetype contains 'application/vnd.ms-excel' or <br/> mimetype contains 'application/vnd.openxmlformats-officedocument.spreadsheetml' or <br/> mimetype contains 'application/vnd.google-apps.spreadsheet'
 ppt | mimetype contains 'application/vnd.ms-powerpoint' or <br/> mimetype contains 'application/vnd.openxmlformats-officedocument.presentationml' or <br/> mimetype contains 'application/vnd.google-apps.presentation'
 text |  mimetype contains 'text/'
 pdf |  mimetype contains 'pdf'
 image |  mimetype contains 'image/' or <br/> mimetype contains 'photo' or <br/> mimetype contains 'drawing'
 audio |  mimetype contains 'audio/'
 video |  mimetype contains 'video/'
