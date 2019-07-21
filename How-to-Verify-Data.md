## How to Verify Data
    
This section and the following section, [How to Verify Data Using Other
Tools](#how-to-verify-data-using-other-tools), are intended to provide a foundation
for verifiable procedures that use Kumodd.

There are two ways Kumodd can verify data: with or without retrieving metadata from
Google Drive.  When listing (-list or -l option), Kumodd retrieves metadata from Google
Drive and verifies local data are consistent with Google Drive.  

When verifying (-verify or -V option) Kumodd uses the previously saved YAML metadata on
disk to verify whether files and metadata on disk are correct, including all downloaded
revisions.  -verify does not require any credentials or network access and does not
connect to the cloud.

Either way, Kumodd confirms whether the files' MD5, file size, and Last Modified and
Last Accessed are correct.  In addition, it confirms whether the MD5 of the metadata
matches the recorded MD5.

To retrieve metadata from Google Drive and review accuracy of the data and metadata on
disk, use the "-list" or "-l" option. 
``` shell
kumodd.py --list pdf -col verify
Status File MD5  Size      Mod Time  Acc Time  Metadata  fullpath
valid  match     match     match     match     match     ./My Drive/report_1424.pdf
```

To review accuracy of the data and metadata using previously downloaded metadata, use
the "-verify" or "-V" option. This does not read data from Google Drive, but rather
re-reads the previously saved YAML metadata on disk, and confirms whether the files'
MD5, size, Last Modified, and Last Accessed time are correct.  This also confirms
whether the MD5 of the metadata match the previously recorded MD5.

``` shell
kumodd.py -verify -col verify
Status File MD5  Size      Mod Time  Acc Time  Metadata  fullpath
valid  match     match     match     match     match     ./My Drive/report_1424.pdf
```
To get the above columns plus the MD5s, use:
``` shell
kumodd.py -verify -col md5s
Status File MD5  Size      Mod Time  Acc Time  Metadata  MD5 of File                      MD5 of Metadata                  fullpath
valid  match     match     match     match     match     5d5550259da199ca9d426ad90f87e60e 216843a1258df13bdfe817e2e52d0c70 ./My Drive/report_1424.pdf
```

## How to Verify Data Using Other Tools 

The MD5 of the file contents is recorded in the metadata. 
``` shell
grep md5Checksum 'download/metadata/john.doe@gmail.com/My Drive/report_1424.pdf.yml'
md5Checksum: 5d5550259da199ca9d426ad90f87e60e
```
When Kumodd saves a file, it rereads the file, and computes the MD5 digest of the
contents.  It compares the values and reports either 'matched' or 'MISMATCHED' in the
md5Match property.
``` shell
grep md5Match 'download/metadata/john.doe@gmail.com/My Drive/report_1424.pdf.yml'
md5Match: match
```
Other tools can be used to cross-check MD5 verification of file contents:
``` shell
md5sum 'download/john.doe@gmail.com/My Drive/My Drive/report_1424.yml'
5d5550259da199ca9d426ad90f87e60e  download/john.doe@gmail.com/My Drive/My Drive/report_1424.yml
```

The MD5 of the redacted metadata is saved as yamlMetadataMD5:
``` shell
grep yamlMetadataMD5 'download/metadata/john.doe@gmail.com/My Drive/report_1424.pdf.yml'
yamlMetadataMD5: 216843a1258df13bdfe817e2e52d0c70
```

To verify the MD5 of the metadata, dynamic values are removed first (*see* [Data
Verification Methods](#data-verification-methods)).  To filter and digest, [yq, a command line YAML
query tool](https://yq.readthedocs.io/), and md5sum may be used.

``` shell
yq -y '.|with_entries(select(.key|test("(Link|Match|status|Url|yaml)")|not))' <'download/metadata/john.doe@gmail.com/My Drive/report_1424.pdf.yml'|md5sum
216843a1258df13bdfe817e2e52d0c70  -
```

During listing, if there are changes in the metadata, Kumodd will output diffs that
identify the values that changed between previously saved and Google Drive metadata.

