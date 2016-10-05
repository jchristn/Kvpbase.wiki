# Configuring a Multi-Node Network

Each node in a network should have a virtually identical Topology.json file with the exceptions being the toplevel ```CurrNodeId``` and the ```Neighbors``` list defined for each node.

## Two Node Network Example

Configuration for node1:
```
{
  "CurrNodeId": 1,
  "Nodes": [
    {
      "NodeId": 1,
      "Name": "localhost",
      "DnsHostname": "localhost",
      "Port": 8001,
      "Ssl": 0,
      "NumFailures": 0,
      "Neighbors": [ 2 ]
    },
    {
      "NodeId": 2,
      "Name": "localhost",
      "DnsHostname": "localhost",
      "Port": 8002,
      "Ssl": 0,
      "NumFailures": 0,
      "Neighbors": [ 1 ]
    }    
  ]
}
```

Configuration for node2:
```
{
  "CurrNodeId": 2,
  "Nodes": [
    {
      "NodeId": 1,
      "Name": "localhost",
      "DnsHostname": "localhost",
      "Port": 8001,
      "Ssl": 0,
      "NumFailures": 0,
      "Neighbors": [ 2 ]
    },
    {
      "NodeId": 2,
      "Name": "localhost",
      "DnsHostname": "localhost",
      "Port": 8002,
      "Ssl": 0,
      "NumFailures": 0,
      "Neighbors": [ 1 ]
    }    
  ]
}
```