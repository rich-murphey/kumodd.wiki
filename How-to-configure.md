Command line arguments are used for configuration specific to a data set or case, while
a YAML file is used for configuration items not specific to a data set or case.  This is
intended to support reproducibility. The configuration file contains:

## Selecting Columns for Output

Select a set of columns listed under the 'csv_columns' key.  'owners' is a named set of
columns.  These columns may be selected using 'kumodd.py -col owners'.  See the [Default
YAML Configuration File](https://github.com/rich-murphey/kumodd/wiki/Default-configuration) for a complete list of named
column sets.

``` yaml
gdrive:
  csv_columns:
    owners:
    - [status, 7]
    - ['owners[*].emailAddress', 20]
    - [fullpath, 50]
```

Select column values using [jsonpath syntax](https://github.com/h2non/jsonpath-ng),
followed by fixed column width for standard output (CSV export has no limit).

Select individual values, lists or dictionaries. "- ['owners[*].emailAddress', 20]"
specifies a column containing a list of the document owner email addresses, with a fixed
width of 20 characters on standard output.

Select column titles under the csv_title key.  Each item translates a [jsonpath metadata
item](https://github.com/h2non/jsonpath-ng) to a column title.  Names containing spaces
or delimiters must be quoted.

``` yaml
csv_title:
  status:  Status
  'owners[*].emailAddress':  Owners
  fullpath:  Full Path
```

[Example raw metadata](https://github.com/rich-murphey/kumodd/wiki/Example-Metadata) shows a variety of available metadata.
They include:

CSV Columns		| Description 
:------			| :-----------
title			| File name
category		| one of: doc, xls, ppt, text, pdf, image, audio, video or other
modifiedDate		| Last Modified Time (UTC)
lastViewedByMeDate	| Time Last Viewed by Account Holder (UTC)
md5Checksum             | MD5 digest of remote file. None if file is a native Google Apps Document.
md5Match		| 'match' if local and remote MD5s match, else time difference.
fileSize		| Number of bytes in file
sizeMatch		| 'match' if local and remote sizes match, else %local/remote.
revision                | Number of available revisions
ownerNames              | A list of owner user names
createdDate             | Created Time (UTC)
mimeType		| MIME file type
path                    | File path in Google Drive 
id                      | Unique [Google Drive File ID](https://developers.google.com/drive/api/v3/about-files)
shared                  | Is shared in Google Drive to other users (true/false)

## Google Drive Credentials

The configuration file also specifies the location of credentials for Google Drive and Ouath API access.

Name		| Description
:-----		| :-----
gdrive_auth	| file path of Google Drive account authorization. Ignored if provided on command line.
oauth_id	| file path of Google Oauth Client ID credentials. (App's permission to use API).

See the [Default YAML Configuration File](https://github.com/rich-murphey/kumodd/wiki/Default-configuration) for more details.

## HTTP Proxy

To optionally relay kumodd access though an HTTP proxy, specify the proxy in config/config.yml:
``` yaml
proxy:
  host: proxy.host.com
  port: 8888 (optional)
  user: username (optional)
  pass: password (optional)
```

