If you would like to run kvpbase as a background process in Linux:

 - If kvpbase is running interactive, terminate it.
 - Modify the System.json and set the 'EnableConsole' parameter to 0.
 - Append the ampersand '&' to the command you issue to run kvpbase.

Example system.config:
```
{
  "ProductName": "kvpbase",
  "ProductVersion": "2.0.1",
  "DocumentationUrl": "http://www.kvpbase.com/docs/",
  "Environment": "linux",
  "LogoUrl": "http://kvpbase.com/Content/Images/cloud-only_25px.png",
  "HomepageUrl": "http://www.kvpbase.com",
  "SupportEmail": "support@maraudersoftware.com",
  "EnableConsole": 1,
  ...
```

Example command to run kvpbase in the background:

```
$ sudo mono --server StorageServer.exe &
```