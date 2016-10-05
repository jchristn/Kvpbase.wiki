kvpbase can be configured as a RESTful HTTP gateway when deployed and configured to use a storage repository that is either shared or stored on an external system (such as over a network like a fileshare).  This is also helpful when kvpbase is configured to use a directory where the objects may be accessed directly (without kvpbase) or through some other mechanism aside from kvpbase.  This use case is also excellent for deploying kvpbase to enable RESTful HTTP access to existing servers and storage that may be accessed via file share.  In this mode, kvpbase will write data as it is rather than encapsulating it into a kvpbase object with embedded metadata.

To configure a kvpbase node as a RESTful gateway:
 - Ensure that the node upon which kvpbase is being deployed has full access rights to the storage repository (such as a folder, or a file share using CIFS or NFS)
 - Modify the 'Storage' section of the System.json file and set 'GatewayMode' to 1

```
  "Storage": {
    "Directory": ".\\storage\\",
    "MaxObjectSize": 512000000,
    "GatewayMode": 1,
    "DefaultCompress": 0,
    "DefaultEncrypt": 0
  }
```

NOTE: this change cannot be done on a node that has already been configured with 'GatewayMode' set to 0 where data has been written to the underlying storage using kvpbase.  If you need to migrate existing data to gateway mode, a second node will need to be configured with GatewayMode disabled, and another node with GatewayMode enabled pointing to a temporary directory.  Read from the node where GatewayMode is disabled, and write to the node where GatewayMode is enabled.  When finished, copy the data to the desired location.

Your UserMaster objects should be configured such that the '``Guid``' value is set to the root directory for the user in question.  

Example:
 - kvpbase is connected to a filesystem over the network using CIFS or NFS, or kvpbase is deployed on a machine and the storage directory is defined as C:\\users\\ (or equivalent)
 - The root directory of the storage repository contains three folders: shared, user1, user2
 - Configure UserMaster, ApiKey, and ApiKeyPermission objects for each of those three: shared, user1, user2
 - API requests from 'shared' will access the shared folder, and so on
