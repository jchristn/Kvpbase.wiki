When a user is configured to use gateway mode, kvpbase makes the assumption that its primary function is to provide a RESTful proxy to a backend storage platform that can also be accessed directly by users.  Thus, kvpbase does not serve as the owner of information, but rather, an intermediary that allows information to be accessed through a different mechanism.  Fundamentally this means that kvpbase will not manipulate the data through means such as compression, encryption, or encapsulation into a kvpbase object file.  Data written to kvpbase in gateway mode will appear on the terminal storage repository exactly as it was written to kvpbase.  The primary use case for such a mode is to allow users to have RESTful access to a series of objects and containers while also allowing another set of users to have the same access to those same objects and containers through a mechanism native to the underlying storage - for instance, NFS or CIFS network protocols for accessing file servers over a network.

The following are best practices for using kvpbase in gateway mode:

 - Disable encryption in the System.json file (Encryption.EncryptionMode = none)
 - Disable replication in the System.json file (Replication.ReplicationMode = none)
 - Enable gateway mode in the System.json file (Storage.GatewayMode = 1)
 - Enable gateway mode for each UserMaster object configured
 - Set each UserMaster HomeDirectory accordingly

Compression and encryption will be ignored on any incoming request for users configured in gateway mode, however, it is best to disable it altogether.  If kvpbase were to compress or encrypt the data, the data would be useless to another user accessing that data through another means.

Replication is of little value in gateway mode since kvpbase can only replicate data written to the storage repository through kvpbase.  Any changes to the data made outside of kvpbase wouldn't trigger kvpbase replication, so it's best to use replication on the storage platform.
