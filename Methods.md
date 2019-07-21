## Data Verification Methods

Kumodd verifies both data and metadata. Files are verified by comparing the MD5, size,
and Last Modified time.  Kumodd can report whether each matches the metadata, as shown
in [How to Verify Data](https://github.com/rich-murphey/kumodd/wiki/How-to-Verify-Data).

Metadata		| Description
:----			| :----
md5Checksum		| MD5 of the data.
md5Match		| match if MD5 on disk = from Google Drive.
fileSize		| Size (bytes) of the data from Google Drive.
sizeMatch		| match if local size = size in google drive, else MISMATCH.
modifiedDate		| Last Modified time (UTC) of the data in Google Drive.
modTimeMatch		| match if Last Modified time on disk = in Google Drive.
lastViewedByMeDate	| Last Viewed By Account User (UTC) on disk = in Google Drive.
accTimeMatch		| match if lastViewedByMeDate and FS Last Access Time are equal.
yamlMetadataMD5		| MD5 of the redacted metadata.
yamlMD5Match		| match if metadata MD5 on disk = data from Google Drive.

Google Drive has several native file formats, including Docs, Sheets, Slides, Forms, and
Drawings. These native formats are always converted by Google Drive during upload or
download, and their available API metadata excludes the size and MD5.  For native files,
Kumodd computes the size and MD5 in memory immediately after download, prior to writing
the file to disk, and Kumodd adds them to the metadata.  As a result, metadata for all
files have a size and MD5 computed prior to writing to disk.

For all file types, data is re-read from disk and verified; this is true for for all
modes of operation: downloading files (-download), downloading metadata (-list), or
verifying files using local metadata (-verify).  When downloading, if a file exists, but
any of the MD5, size or Last Modified time differ between Google Drive's reported values
and the values on disk, then kumodd will re-download the file and save the updated YAML
metadata. Change detection for native files is limited to the Last Modified time because
file size and MD5 are not available via the API.  Next, Kumodd will re-read the saved
file and metadata to ensure
the MD5, size and time stamp on disk are valid.  

Kumodd also verifies bulk metadata. However, certain metadata are dynamic while others
are static.  Dynamic items are valid for a limited time after they are downloaded, after
which a subsequent download retrieves differing values. For example, the value of
'thumbnailLink' changes every time the metadata is retrieved from Google Drive.  Other
'Link' and URL values may change after a few weeks.

Kumodd saves the complete metadata in a YAML file.  Before computing the bunk MD5 of the
metadata, Kumodd removes all dynamic metadata. Dynamic metadata are those having keys
names containing the words: Link, Match, status, Url or yaml.  When these keys are
removed, the metadata is reproducible (identical each time retrieved from Google Drive,
and unique on disk) if the file has not changed.

