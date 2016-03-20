
> Below is a play-by-play wiki documenting the hiccups, hints, and solutions I found along the way when running through the [Kubernetes](http://kubernetes.io) **hello-node** introduction [tutorial](http://kubernetes.io/docs/hellonode/). 



## Cannot connect to Docker Daemon

When following the instructions of setting up the `dockerfile` and running this command:

```bash
docker build -t gcr.io/PROJECT_ID/hello-node:v1 .
```

I would receive an error message ...

```
Can't connect to docker daemon. Is 'docker -d' running on this host?
```


#### Solution

Start the Docker Daemon via Terminal:

```bash
eval "$(docker-machine env default)"
```

or better yet, start the docker daemon every time you open your terminal by calling it in your terminal profile file located at `~./profile`.

```bash
# Start Docker Daemon Alias
alias DockerDaemon='eval "$(docker-machine env default)"'

# Actually Start the Docker Daemon
DockerDaemon
```

[See Stack Overflow Answer Used](http://stackoverflow.com/questions/21871479/docker-cant-connect-to-docker-daemon)


## localhost:8080 is not showing anything

After successfully running through the dockerfile tutorial, the localhost port 8080 was not showing anything.

[[https://github.com/DerekSeverson/severson-kubernetes-intro/blob/master/docs/images/kubernetes_dockerfile_instructions.png]]

Well, docker does not use localhost's IP (127.0.0.1), mine was 192.168.99.100.  You can find out what IP docker is using by running: 


```bash
docker-machine ls
```

**--OR--**

```
docker-machine ip default
```

**Resulting Outputs**

```bash
KubernetesIntro$ docker-machine ls

NAME      ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER    ERRORS
default   *        virtualbox   Running   tcp://192.168.99.100:2376           v1.10.1   


KubernetesIntro$ docker-machine ip default

192.168.99.100
```

What I ended up editing my hosts file via the [Gas Mask](http://clockwise.ee/) so I could just go to `http://docker.dev:8080` from within my browser. See screenshot. 

[[https://github.com/DerekSeverson/severson-kubernetes-intro/blob/master/docs/images/gasmask.png]]

[See Stack Overflow Answer Used](http://stackoverflow.com/questions/27191815/cant-access-containers-web-server-from-host-what-am-i-doing-wrong)

## Permission Denied when Pushing Docker Container

After trying to push v2 of the app, I was unable to push the docker container/image to the gcr.io registry.

```bash
KubernetesIntro$ docker push gcr.io/severson-kubernetes-intro/hello-node:v2

The push refers to a repository [gcr.io/severson-kubernetes-intro/hello-node]
c87675468da5: Preparing 
2d1a86757d3b: Preparing 
6e6150657874: Preparing 
5f70bf18a086: Preparing 
e2a5279d79f0: Preparing 
6b4fab929601: Waiting 
550f16cd8ed1: Waiting 
44267ec3aa94: Waiting 
bd750002938c: Waiting 
917c0fc99b35: Waiting 
denied: Unable to access the repository; please check that you have permission to access it.
```

Supposedly there's some docker login issues when using `docker` and `gcloud docker` commands.  What I ended up doing is just prepending `gcloud` to the command and it seemed to solve my issues.

```bash
KubernetesIntro$ gcloud docker push gcr.io/severson-kubernetes-intro/hello-node:v2

The push refers to a repository [gcr.io/severson-kubernetes-intro/hello-node]
c87675468da5: Pushed 
2d1a86757d3b: Pushed 
6e6150657874: Layer already exists 
5f70bf18a086: Layer already exists 
e2a5279d79f0: Layer already exists 
6b4fab929601: Layer already exists 
550f16cd8ed1: Layer already exists 
44267ec3aa94: Layer already exists 
bd750002938c: Layer already exists 
917c0fc99b35: Layer already exists 
v2: digest: sha256:86783dc5af27520d384cb616ff2debb9a1ce8a86340b2ecfbc03701904f88792 size: 10238
```

[See Stack Overflow Answer Used](http://stackoverflow.com/questions/31235586/google-container-registry-access-denied-when-pushing-docker-container)