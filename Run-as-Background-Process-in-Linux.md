If you would like to run Kvpbase as a background process in Linux:

 - If kvpbase is running interactive, terminate it.
 - Modify the ```System.json``` and set the ```EnableConsole``` parameter to ```false```.
 - Append the ampersand '&' to the command you issue to run Kvpbase.
 
Example command to run Kvpbase in the background:

```
$ sudo mono --server StorageServer.exe &
```