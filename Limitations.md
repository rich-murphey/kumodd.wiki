## Limitations and Future Work

Conversion of native Google Apps Docs, Sheets and slides to PDF or LibreOffice makes
their download much slower.  Change detection for native files is limited to the
modifiedDate value because file size and MD5 are not available via the API.  For native
Google Apps files, if the metadata is present, kumodd could use the previously saved
metadata to detect whether the file has changed, using for instance, the revision ID.

Using an HTTP proxy on Windows does not work due to unresolved issues with python 3's
httplib2 on Windows. Although the Created Time is set on Windows, the value may fail to
be preserved due to unresolved issues with the Windows API.

[Google rate limits API
calls](https://console.cloud.google.com/apis/api/drive.googleapis.com/quotas). Kumodd
does not batch requests to the Google Drive API, other than requesting metadata of all
files in a directory. Requests for revisions of a file is an additional query.  The
Google Drive batch limit is 1000.  Even so, Kumodd is unlikely to exceed these limits
when downloading, due to the latency of the API.

Default Google API rate limits:
- 1,000 queries per 100 seconds per user
- 10,000 queries per 100 seconds
- 1,000,000,000 queries per day

Kumodd uses V2 of the [Google API Python
Client](https://github.com/googleapis/google-api-python-client) which is officially
supported by Google, and is feature complete and stable.  However, it is not actively
developed.  It has has been replaced by the [Google Cloud client
libraries](https://googleapis.github.io/google-cloud-python) which are in development,
and recommended for new work. It removes support for Python 2 in 2020.

Kumodd downloads each whole file to memory, then computes the MD5, then saves the file
to disk.  Large files may fail to download if memory is exhausted. Having looked at
this, it may be less effort in the long run to switch to the Google Cloud client
libraries, and then expand usage of the API for chunked downloads and other features.

Photos and videos modified using native Google photos app may fail to update the
md5Checksum key, result in a invalid MD5.  This is intermittent, but should be limited
to those having "spaces: [photos]" in the metadata.  It might be useful to have a
command line option to ignore an invalid md5Checksum when a file has spaces: [photos],
and replace it with a computed MD5.

