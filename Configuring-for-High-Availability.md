Once you have deployed your kvpbase nodes and configured them with the appropriate topology and neighbors, any API consumer can perform API calls using any node in the system.  This is possible because the receiving node will always compute which node should be responsible for processing the request, and the request is then either forwarded or a redirection response is returned.  Nodes can be configured to send failure responses to requests that are received which should have been sent to another node.  In its default configuration, API consumers can, assuming they follow redirect commands, submit requests to any node.

Redirection settings can be found in the System.json for each node.  An example is shown below:

```
  "Redirection": {
    "ReadRedirectionMode": "proxy",
    "ReadRedirectHttpStatus": 301,
    "ReadRedirectString": "Moved Permanently",
    "SearchRedirectionMode": "proxy",
    "SearchRedirectHttpStatus": 301,
    "SearchRedirectString": "Moved Permanently",
    "WriteRedirectionMode": "proxy",
    "WriteRedirectHttpStatus": 301,
    "WriteRedirectString": "Moved Permanently",
    "DeleteRedirectionMode": "proxy",
    "DeleteRedirectHttpStatus": 301,
    "DeleteRedirectString": "Moved Permanently"
  }
```

The redirection modes are as follows:
 - none - no redirection or proxying is performed.  If a request arrives at the wrong node, a failure response will be sent
 - proxy - the receiving node will find the owning node, perform the request on behalf of the requestor, and return the response from the owning node to the requestor
 - redirect - the receiving node will return a redirect response, instructing the requestor of the correct URL to use to have the request serviced

With the default configuration, nodes are configured to 'proxy' requests on behalf of the requestor.  This provides the simplest integration as the requestors do not need to be configured to follow redirect links.  It is generally recommended, however, that you use the 'redirect' redirection mode, and configure your API consumers to follow redirect links and persist them for future use.  This will ensure a reduced future load on the nodes in the network.

The valid values for the fields in the redirection settings are as follows:
 - (Read||Write||Delete)RedirectionMode - none, proxy, redirect
 - (Read||Write||Delete)RedirectHttpStatus - integer, typically 301 or 302
 - (Read||Write||Delete)RedirectString - string, generally 'Moved Permanently' for 301, or 'Moved Temporarily' for 302

In terms of high availability deployment scenarios, the following are the primary options.  These do not take replication into consideration; these options are regarding availability of endpoints to service API requests:

 - DNS load-balancing across physical nodes - configure multiple DNS records pointing to each physical server, and configure your DNS server to respond to name resolution inquiries in a load-balanced manner
 - kvpbase loadbalancer in front of physical nodes - use the simple load-balancer provided by kvpbase as described below
 - 3rd party load-balancer in front of physical nodes - use a load-balancer from a 3rd-party vendor

If you choose to use the kvpbase load-balancer, download the binary and install per the README file that is included.