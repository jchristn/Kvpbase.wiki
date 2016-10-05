Kvpbase Storage Server Documentation

Welcome to the Kvpbase Storage Server documentation.  Here you will find helpful information on using Kvpbase.  

Initial Setup

In Windows environments, run StorageServer.exe to create the requisite JSON configuration files.

In Linux and Mac environments, first run the Mono AOT prior to running StorageServer.exe in Mono.  It is recommended that you use the ```--server``` flag for both the AOT and while running under Mono.
```
mono --aot=nrgctx-trampolines=8096,nimt-trampolines=8096,ntrampolines=4048 --server StorageServer.exe
mono --server StorageServer.exe
```
