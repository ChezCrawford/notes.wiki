# Useful Commands

```
# Cleanup any exited containers from failed builds (and maybe other stuff)
docker ps -aq --filter 'exited=2' | xargs docker rm

# Cleanup any unused images
docker images -q -f "dangling=true" | xargs docker rmi -f
```