### Verify a service is running
``` bash
ss -tulnp
``` 
or
```bash
netstat -tulnp
```


### Watch Incoming Syn Packets
```bash
sudo tcpdump -i any tcp port 4444
```