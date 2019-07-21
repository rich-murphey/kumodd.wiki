## Command Line Options

    ./kumodd.py [flags]

    flags:
      -p,--destination: Destination folder location
        (default: './download')
      -d,--download: <all|doc|xls|ppt|text|pdf|office|image|audio|video|other>: Download files and create directories, optionally filtered by category
      -l,--list: <all|doc|xls|ppt|text|pdf|office|image|audio|video|other>: List files and directories, optionally filtered by category
      --log: <DEBUG|INFO|WARNING|ERROR|CRITICAL>: Set the level of logging detail.
        (default: 'ERROR')
      -m,--metadata_destination: Destination folder for metadata information
        (default: './download/metadata')
      -csv,--usecsv: Download files from the service using a previously generated CSV file
        (a comma separated list)
      --[no]browser: open a web browser to authorize access to the google drive account
        (default: 'true')
      -o,--col: column set defined under csv_columns in config.yml that specifies table and CSV format
        (default: 'normal')
      -c,--config: config file
        (default: 'config/config.yml')
      -f,--folder: source folder within Google Drive
      --gdrive_auth: Google Drive account authorization file.  Configured in config/config.yml if not specified on command line.
      --[no]pdf: Convert all native Google Apps files to PDF.
        (default: 'true')
      --[no]revisions: Download every revision of each file.
        (default: 'true')
      -V,--[no]verify: Verify local files and metadata. Do not connect to Google Drive.
        (default: 'false')
    
    Try --helpfull to get a list of all flags.
    
    
The filter option limits output to a selected category of files.  A file's category is
determined its mime type.

Filter	| Description 
:------	| :-----------
all	| All files stored in the account
doc	| Documents: Google Docs, doc, docx, odt
xls	| Spreadsheets: Google Sheets, xls, xlsx, ods
ppt	| Presentations: Google Slides, ppt, pptx, odp
text	| Text/source code files
pdf	| PDF files
office	| Documents, spreadsheets and presentations
image	| Image files
audio	| Audio files
video	| Video files

To relay kumodd access though an HTTP proxy, specify the proxy in config/config.yml:
``` yaml
proxy:
  host: proxy.host.com
  port: 8888 (optional)
  user: username (optional)
  pass: password (optional)
```

