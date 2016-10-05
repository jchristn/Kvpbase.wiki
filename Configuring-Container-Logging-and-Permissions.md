To enable container logging or specific permissions, create a file in the container named ```.container.properties``` with the following content.  You can either place the file in the container manually, or, PUT the file into the container using the API.

```
{
    "Notes": "test notes",
    "Logging": {
        "Enabled": 1,
        "CreateObject": 1,
        "ReadObject": 1,
        "DeleteObject": 1,
        "CreateContainer": 1,
        "ReadContainer": 1,
        "DeleteContainer": 1
    },
    "DefaultPermissionAllow": 0,
    "DefaultPermissionDeny": 0,
    "Permissions": [{
        "UserMasterId": 1,
        "ApiKeyId": 1,
        "Notes": "Test permission",
        "AllowReadContainer": 1,
        "AllowReadObject": 1,
        "AllowWriteContainer": 1,
        "AllowWriteObject": 1,
        "AllowDeleteContainer": 1,
        "AllowDeleteObject": 1
    }]
}
```

When an API call is made against the container, a logfile named ```.container.log.MMddyyyy``` will be updated in the directory which contains CSV-formatted entries of the format:

```
<timestamp>,<src_ip>,<user_id>,<user_guid>,<api_key>,<operation>,<failure_reason>
```

Example:
```
10052016,222817,::1,1,default,1,default,ReadContainer,
10052016,222910,::1,2,baduser,2,baduser,ReadContainer,denied
```

The ```Permissions``` field in the properties file does not need to be populated.  If it is, the API key permissions assigned to the user will be used.

NOTE: it is recommended that container logging and permissions be used sparingly, as it requires several additional filesystem calls to service a single user API call.