Configuring SSL support on Windows requires several steps, each of which are documented here.

## Install the SSL Certificate

Once you have your .CER file, open the MMC and add the Certificate Manager snap-in for both the Computer account and for the My User Account.  Under each, right-click 'Certificates' under 'Personal', then click Import.  Import the certificate into both locations.

## Gather the Certificate Thumbprint

Once the certificate is installed and visible in Certificate Manager, double-click the certificate and go to the Details tab.  Scroll down to 'Thumbprint' and left-click it.  Copy the text from the detail window and paste it into Notepad.  Remove all of the spaces between the characters.  Because of some hidden characters that are copied, it is best to overwrite the first character of the thumbprint by backspacing over it to the beginning of the document and re-typing it.  If you don't do this, you will likely get errors in the ```netsh http add sslcert``` statement below.

## Verify Certificate Installation

From the Command Prompt, type ```netsh http show sslcert``` to verify that your certificate is installed.  THe output will appear as follows:
```
C:\Users\Administrator>netsh http show sslcert

SSL Certificate bindings:
-------------------------

    IP:port                      : 0.0.0.0:443
    Certificate Hash             : d0013e91aab93f437a4443b13e6d18bd60f0279c
    Application ID               : {00112233-4455-6677-8899-aabbccddeeff}
    Certificate Store Name       : (null)
    Verify Client Certificate Revocation : Enabled
    Verify Revocation Using Cached Client Certificate Only : Disabled
    Usage Check                  : Enabled
    Revocation Freshness Time    : 0
    URL Retrieval Timeout        : 0
    Ctl Identifier               : (null)
    Ctl Store Name               : (null)
    DS Mapper Usage              : Disabled
    Negotiate Client Certificate : Disabled
```

## Check for Existing Bindings

If a binding exists for the port which you wish to use, you must first delete it.  Check your existing bindings using:

```
C:\Users\Administrator>netsh http show urlacl

URL Reservations:
-----------------
    Reserved URL            : https://host.domain.com:443/
        User: \Everyone
            Listen: Yes
            Delegate: No
            SDDL: D:(A;;GX;;;WD)
```

To delete a pre-existing binding, use:

```
C:\Users\Administrator> netsh http delete urlacl url=https://host.domain.com:443/
```

## Add the Binding

Now add the binding.  It is generally best to use a specific hostname in the URL rather than ```+``` or ```*```.  

```
C:\Users\Administrator> netsh http add urlacl url=https://host.domain.com:443/ user=everyone listen=yes
```

## Configure the Topology

Modify the ```Topology.json``` file to enable SSL and setup the correct port.  The HTTP server will rely on certificates as installed in the operating system.  The TCP server and client will rely on the specified .PFX certificate file as specified in ```PfxCertificateFile``` and ```PfxCertificatePass```.  The password can be null.

```
{
  "NodeId": 1,
  "Nodes": [
    {
      "NodeId": 1,
      "Name": "localhost",
      "Http": {
        "DnsHostname": "localhost",
        "Port": 8001,
        "Ssl": true
      },
      "Tcp": {
        "IpAddress": "127.0.0.1",
        "Port": 10001,
        "Ssl": true,
        "PfxCertificateFile": "[filename]",
        "PfxCertificatePass": "[password]"
        "Timeout": {
          "MinTimeoutSec": 10,
          "MaxTimeoutSec": 30,
          "ExpectedXferRateBytesPerSec": 10485760
        }
      } 
    }, ...
  ],
  "Replicas": [
    2,
    3
  ]
}

```

## Verification

Now, start Kvpbase.  In your browser, access the loopback API using ```https://[hostname]:[port]/```, and verify the topology using the ```topology``` command from the Kvpbase console.
