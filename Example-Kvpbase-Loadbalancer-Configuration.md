Below is a simple Kvpbase loadbalancer configuration for a two node kvpbase storage server deployment.  This is stored in the System.json file for the Kvpbase loadbalancer.  Kvpbase storage server has an API (```GET /loopback```) that will return 200/OK when the node is online.

The Kvpbase loadbalancer can be found here: https://github.com/kvpbase/loadbalancer

```
{
  "EnableConsole": 1,
  "RedirectStatusCode": 302,
  "RedirectStatusString": "Moved Temporarily",
  "Hosts": [
    {
      "Name": "Kvpbase",
      "HttpHostNames": [
        "kvpbase.mydomain.com",
        "www.kvpbase.mydomain.com"
      ],
      "Nodes": [
        {
          "Hostname": "10.1.1.1",
          "Port": 80,
          "Ssl": 0,
          "HeartbeatUrl": "http://10.1.1.1:80/loopback",
          "PollingIntervalMsec": 2500,
          "MaxFailures": 4,
          "Failed": false
        },
        {
          "Hostname": "10.1.1.2",
          "Port": 80,
          "Ssl": 0,
          "HeartbeatUrl": "http://10.1.1.2:80/loopback",
          "PollingIntervalMsec": 2500,
          "MaxFailures": 4,
          "Failed": false
        }
      ],
      "LastIndex": 0,
      "LoadBalancingSchema": "roundrobin",
      "HandlingMode": "redirect",
      "AcceptInvalidCerts": 1
    }
  ],
  "Server": {
    "DnsHostname": "+",
    "Port": 9000,
    "Ssl": 0
  },
  "Syslog": {
    "SyslogServerIp": "127.0.0.1",
    "SyslogServerPort": 514,
    "MinimumSeverityLevel": 1,
    "LogRequests": 0,
    "LogResponses": 0,
    "ConsoleLogging": 1
  },
  "Rest": {
    "UseWebProxy": 0,
    "WebProxyUrl": "",
    "AcceptInvalidCerts": 1
  }
}
```