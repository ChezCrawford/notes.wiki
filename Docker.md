# Useful Commands

```
# Cleanup any exited containers from failed builds (and maybe other stuff)
docker ps -aq --filter 'exited=2' | xargs docker rm

# Cleanup any unused images
docker images -q -f "dangling=true" | xargs docker rmi -f
```

# Networking

Connecting from a container to the host: `host.docker.internal`.
Source: https://stackoverflow.com/questions/24319662/from-inside-of-a-docker-container-how-do-i-connect-to-the-localhost-of-the-mach