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

# References
* https://stackoverflow.com/questions/410616/increasing-the-maximum-number-of-tcp-ip-connections-in-linux/3923785#3923785