* Find TCP connections in use by a particular process
```
// OS X
charlie @ Big-Rig scripts $ lsof -n -P -iTCP | grep 23279
main      23279 charlie    5u  IPv6 0x8a81a6f605440f0b      0t0  TCP [::1]:57901->[::1]:5432 (ESTABLISHED)
main      23279 charlie   10u  IPv6 0x8a81a6f6173ad9cb      0t0  TCP *:3000 (LISTEN)
```

* Dump traffic on a network
```
sudo tcpdump -evvA ‘tcp port 1433’
```
## curl
* `curl -v -I --max-time 6 https://www.google.com/` - Make a `HEAD` request with a maximum timeout.

## dig
* `dig [hostname]` - Returns any A record found within the queried hostname’s zone.
* `dig [hostname] [record type]` - Returns the records of that type found within the queried hostname’s zone.
* `dig [hostname] +short` - Provides a terse answer, usually just an IP address.
* `dig @[nameserver address] [hostname]` - Queries the nameserver directly instead of your ISP’s resolver.
* `dig [hostname] +trace` - Instructs dig to resolve the query from the root nameserver downwards and to report the results from each query step.
* `dig -X [IP address]` - Reverse lookup for IP addresses.
* `dig [hostname] any` - Returns all records for a hostname.

## TLS

* `openssl x509 -text -noout -in certificate.crt` - View certificate
* `openssl s_client -host api.google.com -port 443 -showcerts` - View certificates from server

## TCP
* {host,port} pairs form _socket addresses_ which act as TCP endpoints
* _Servers_ listen for connections to sockets they have opened
* _Clients_ are endpoints that initiate connections to a server
* _Connections_ are an abstraction and are uniquely identified by the client, server TCP endpoints
  * A single client can make multiple connects to a single server socket address; they are distinguished by the client port

Each TCP packet has four fields for addressing:

```
source_ip source_port destination_ip destination_port
<----- client ------> <--------- server ------------>
```

The fields make up a "unique key" used to match packets to connections.

There are 65,535 ports. A single client could establish ~64K connections to a single server port.
Multiple clients can each establish 64K connections to the same server port.  Adding multiple ports to the server increases the limit further.

Each individual socket connection is given a file descriptor.

# References
* https://stackoverflow.com/questions/410616/increasing-the-maximum-number-of-tcp-ip-connections-in-linux/3923785#3923785
* https://help.dyn.com/how-to-use-binds-dig-tool/

* [cloudflare/cfssl](https://github.com/cloudflare/cfssl)
* [traffic-analysis-of-an-ssl-slash-tls-session](http://blog.fourthbit.com/2014/12/23/traffic-analysis-of-an-ssl-slash-tls-session/)
* [What does it mean to listen on a port?](https://paulbutler.org/2022/what-does-it-mean-to-listen-on-a-port/)

* https://roll.urown.net/ca/index.html
* https://caddyserver.com/docs/getting-started
* https://github.com/ghostunnel/ghostunnel
* https://jvns.ca/blog/2018/06/19/what-i-use-wireshark-for/
* https://everything.curl.dev/