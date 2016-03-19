

> Useful commands that came in handy when doing the tutorial.


## See Running Docker Containers

```bash
docker ps
```

##### Example

```bash
KubernetesIntro$ docker ps

CONTAINER ID        IMAGE                                            COMMAND                  CREATED             STATUS              PORTS                    NAMES
da5639f7298b        gcr.io/severson-kubernetes-intro/hello-node:v1   "/bin/sh -c 'node ser"   About an hour ago   Up About an hour    0.0.0.0:8080->8080/tcp   big_spence
```

## SSH into Docker Container

```bash
docker exec -it <mycontainer> bash
```

##### Example
```bash
KubernetesIntro$ docker exec -it big_spence bash

root@da5639f7298b:/opt/hello-node# 
```

## Start the Docker Daemon

```bash
eval "$(docker-machine env default)"
```

## IP Address of Docker Container

```bash
docker-machine ip default
```