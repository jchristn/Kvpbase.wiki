To enable object logging or specific permissions, create a file in the container named .<original_filename>.properties with the following content. You can either place the file in the container manually, or, PUT the file into the container using the API.  For example, if your filename is hello.json, you would create a file called ```.hello.json.properties```.

```
{
    "Notes": "Test notes",
    "Logging": {
        "Enabled": 1,
        "CreateObject": 1,
        "ReadObject": 1,
        "DeleteObject": 1
    },
    "DefaultPermissionAllow": 0,
    "DefaultPermissionDeny": 0,
    "Permissions": [{
        "UserMasterId": 1,
        "ApiKeyId": 1,
        "Notes": "Test permission",
        "AllowReadObject": 1,
        "AllowWriteObject": 0,
        "AllowDeleteObject": 1
    }]
}
```

When an API call is made against the object, a logfile named .<original_filename>.log.MMddyyyy will be updated in the directory which contains CSV-formatted entries of the format:

```
<timestamp>,<src_ip>,<user_id>,<user_guid>,<api_key>,<operation>,<failure_reason>
```

Example:

```
10052016,223634,::1,1,default,1,default,ObjectRead,
10052016,223732,::1,2,baduser,2,baduser,ObjectRead,denied
```

The Permissions field in the properties file does not need to be populated. If it is, the API key permissions assigned to the user will be used.

NOTE: it is recommended that object logging and permissions be used sparingly, as it requires several additional filesystem calls to service a single user API call.