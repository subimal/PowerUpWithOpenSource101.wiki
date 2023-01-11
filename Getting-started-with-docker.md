## Prerequisites
* Installation of docker

## Let's use docker

We will use an Ubuntu container for our example.

### Pulling a docker container
Many docker containers are available on [dockerhub](https://hub.docker.com/). Click on the `Explore` link. You will see the docker images that are available there. This is not the only accessible container image repository. (Exercise: Find a few more.)

Task: Filter container images by checking `Linux` in the filter options. You will see all the major linux flavours available for pulling.

We will start with an Ubuntu container. (You can choose any other flavour of linux, no bindings. The in-container commands will have to be suitably modified.). We can pull an Ubuntu container by typing (whatever follows the `$` symbol)

```bash
$ docker pull ubuntu
```
on your shell prompt. The `$` tells you that whatever follows it should be typed on the command prompt.


This will pull the latest uploaded version of an Ubuntu container. 

**Caution:** I suggest that you use only the marked official images to avoid letting undesirable code get into your system. 

If you need a specific version of Ubuntu, check the tags and use one. For example, if you need Ubuntu 22.04 LTS, 

```bash
$ docker pull ubuntu:22.04
```

### Listing our local images

Type 
```bash
$ docker images
```


You will see something that looks like
```bash
$ docker images
REPOSITORY                     TAG       IMAGE ID       CREATED        SIZE
fedora                         37        95b7a2603d3a   4 weeks ago    184MB
ubuntu                         22.04     6b7dfa7e8fdb   4 weeks ago    77.8MB
alpine                         latest    49176f190c7e   7 weeks ago    7.05MB
$
```

You see that I have three container images - `fedora:37`, `ubuntu:22.04` and `alpine:latest`. I got these using

```bash
$ docker pull fedora:37
```
```bash
$ docker pull ubuntu:22.04
```
```bash
$ docker pull alpine
```
Questions
* What is the default tag while pulling if you do not specify it?
* What is the size of the `ubuntu:22.04` image?
* What is `alpine`?
* I have the `ubuntu:22.04` container image. How do I use it?

Here is how to use the ubuntu container image. You can use an image in several ways:
* Spin up a container from the image.
* Use this as a base image to build your environment.


#### Spin up a container from an image

#### Use it as a base image