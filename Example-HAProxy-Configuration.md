Below is a simple HAProxy loadbalancer configuration for a two node kvpbase deployment:

```
global
    daemon
    maxconn 256
 
defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
 
frontend http-in
    bind *:80
    default_backend kvpbase
 
backend kvpbase
    option httpchk GET /loopback
    server s1 10.1.1.10:80 maxconn 32
    server s2 10.1.1.11:80 maxconn 32
    server s3 10.1.1.12:80 maxconn 32
 
listen admin
    bind *:8080
    stats enable
```

Once this file is created, HAProxy can be run using the following:

```
ubuntu:~$ sudo haproxy -f haproxy.cfg
```