Welcome to the Kvpbase Storage Server documentation.  Here you will find helpful information on using Kvpbase.  

## Initial Setup

The binaries for Kvpbase can be created by compiling from source or using the pre-compiled binaries found in StorageServer\bin\release (I intentionally did not .gitignore these files).

In Windows environments, run StorageServer.exe to create the requisite JSON configuration files.

In Linux and Mac environments, first run the Mono AOT prior to running StorageServer.exe in Mono.  It is recommended that you use the ```--server``` flag for both the AOT and while running under Mono.
```
mono --aot=nrgctx-trampolines=8096,nimt-trampolines=8096,ntrampolines=4048 --server StorageServer.exe
mono --server StorageServer.exe
```

In Linux and Mac environments, the listener (specifically the ```DnsHostname``` defined within each Linux and Mac node within Topology.config) MUST be a hostname or IP address.  Incoming requests must have a HOST header matching this exact value.

## Configuration Files

The following configuration files are created by setup process:

- System.json - the main system configuration file
- UserMaster.json - containing the user objects
- ApiKey.json - containing API keys associated with users
- ApiKeyPermission.json - permissions associated with API keys
- Topology.json - node definitions

## Your First GET Requests

By default, data is stored within ```./storage/<user_guid>```.  The setup process will create a series of sample files within the directory which can be retrieved:

- GET http://localhost:8080/default/hello.html?x-api-key=default
- GET http://localhost:8080/default/hello.txt?x-api-key=default
- GET http://localhost:8080/default/hello.json?x-api-key=default

## Creating Your First Object

To create your first object, call ```PUT /<user_guid>/<filename>```.  A simple cURL example is shown here.
```
$ curl -X PUT -d "My first file!" "http://localhost:8080/default/firstfile.txt?x-api-key=default"
```

The response is simply a text URL with a 200/OK.
```
http://localhost:8080/default/firstfile.txt
```

Then retrieve it:
```
$ curl "http://localhost:8080/default/firstfile.txt?x-api-key=default"
```

The result is a 200/OK with your data:
```
My first file!
```

## Deleting Your First Object

To delete your first object, call ```DELETE /<user_guid>/<filename>```.  A simple cURL example is shown here.
```
$ curl -X DELETE "http://localhost:8080/default/firstfile.txt?x-api-key=default"
```

The response is simply a 200/OK.

## API Documentation

For information about many of the APIs in Kvpbase, please see http://kvpbase.com/docs.
