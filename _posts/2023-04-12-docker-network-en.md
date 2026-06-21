---
layout: post
title: "Errors I Hit While Configuring Docker Container Networking"
category: done
lang: en
ref: docker-network
---

### Background
- Trying to run a container that needs to connect to Redis.
- Tried `localhost`, `127.0.0.1`, and the container name — Redis not found, container dies.
```cmd
sudo docker run -p 8081:8081 --env-file env.list retrieval
```
```cmd
redis.exceptions.ConnectionError: Error -2 connecting to redis-stack-server:6379. -2.
```

### Problem
- Containers are isolated from each other. The host machine can reach Redis via localhost, but each container has its own internal localhost where Redis doesn't exist.

### Conclusion
- Containers need to be placed on the same Docker network using the `--network` option.

### Steps Taken

Check existing networks:
```cmd
sudo docker network ls
```
- `bridge`, `host`, and `none` are created by default.

Create a custom network:
```cmd
sudo docker network create sub1
```

Inspect it to verify:
```cmd
sudo docker network inspect sub1
```
- Confirms a subnet was assigned, e.g., `"Subnet": "172.18.0.0/16"` (172.18.0.0 through 172.18.255.255 as internal IPs)

Check container names:
```cmd
sudo docker ps
```

Connect containers to the network:
```cmd
sudo docker network connect sub1 redis-stack-server
sudo docker network connect sub1 sweet_elion
```

Re-inspect to confirm both containers are listed:
```cmd
sudo docker network inspect sub1
```

### Running with the Network Flag
```
sudo docker run -p 8081:8081 --env-file env.list --network sub1 --name retrieval2 retrieval
```
Note: the `--network` flag must come before the image name, otherwise you get:
```
docker: Error response from daemon: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: exec: "--network": executable file not found in $PATH: unknown.
```
[Stack Overflow reference](https://stackoverflow.com/questions/58581661/sql-server-in-docker-network-executable-file-not-found-in-path-unknown)

### Another Error After Getting It Running
```
redis.exceptions.AuthenticationError: AUTH <password> called without any password configured for the default user. Are you sure your configuration is correct?
```
- I had put a password in `env.list` but never configured Redis itself to require a password.
- Set the Redis password:
```
127.0.0.1:6379> config get requirepass
1) "requirepass"
2) ""
127.0.0.1:6379> config set requirepass superpass
OK
127.0.0.1:6379> config get requirepass
1) "requirepass"
2) "superpass"
127.0.0.1:6379> exit
```

### Clean Up and Re-run
The old container name is now taken. Clean up the failed containers first:
```
sudo docker ps -a
```
```
sudo docker rm ${CONTAINER_ID_OR_NAME}
```
```
sudo docker run -p 8081:8081 --env-file env.list --network sub1 --name retrieval2 retrieval
```
Success.
