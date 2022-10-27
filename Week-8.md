https://cyverse-learning-materials.github.io/foss/07_reproducibility_ii/

https://cyverse-learning-materials.github.io/container-camp/docker/intro/
 "have a computational exnvorment to run your analysis is a good step to making your research more reproducible" - tyson

============================
# APPENDIX
@fai-wasimon ➜ /workspaces/intro2docker (main) $ ls -al
total 56
drwxrwxrwx+ 9 codespace root 4096 Oct 27 22:40 .
drwxr-xrwx+ 5 codespace root 4096 Oct 27 22:41 ..
drwxrwxrwx+ 2 codespace root 4096 Oct 27 22:40 alpine
drwxrwxrwx+ 4 codespace root 4096 Oct 27 22:40 builder
drwxrwxrwx+ 2 codespace root 4096 Oct 27 22:40 cowsay
drwxrwxrwx+ 8 codespace root 4096 Oct 27 22:41 .git
-rw-rw-rw-  1 codespace root 6002 Oct 27 22:40 .gitignore
drwxrwxrwx+ 3 codespace root 4096 Oct 27 22:40 jupyter
-rw-rw-rw-  1 codespace root 7048 Oct 27 22:40 LICENSE
-rw-rw-rw-  1 codespace root   53 Oct 27 22:40 README.md
drwxrwxrwx+ 3 codespace root 4096 Oct 27 22:40 rstudio
drwxrwxrwx+ 2 codespace root 4096 Oct 27 22:40 ubuntu
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker search busybox
NAME                                DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
busybox                             Busybox base image.                             2791      [OK]       
radial/busyboxplus                  Full-chain, Internet enabled, busybox made f…   49                   [OK]
yauritux/busybox-curl               Busybox with CURL                               18                   
arm32v7/busybox                     Busybox base image.                             10                   
arm64v8/busybox                     Busybox base image.                             4                    
odise/busybox-curl                                                                  4                    [OK]
i386/busybox                        Busybox base image.                             3                    
busybox42/zimbra-docker-centos      A Zimbra Docker image, based in ZCS 8.8.9 an…   2                    [OK]
s390x/busybox                       Busybox base image.                             2                    
prom/busybox                        Prometheus Busybox Docker base images           2                    [OK]
joeshaw/busybox-nonroot             Busybox container with non-root user nobody     2                    
p7ppc64/busybox                     Busybox base image for ppc64.                   2                    
vukomir/busybox                     busybox and curl                                1                    
spotify/busybox                     Spotify fork of https://hub.docker.com/_/bus…   1                    
busybox42/nginx_php-docker-centos   This is a nginx/php-fpm server running on Ce…   1                    [OK]
ppc64le/busybox                     Busybox base image.                             1                    
amd64/busybox                       Busybox base image.                             1                    
ibmcom/busybox-ppc64le                                                              0                    
busybox42/alpine-pod                                                                0                    
ibmcom/busybox-amd64                                                                0                    
antrea/busybox                                                                      0                    
openebs/busybox-client                                                              0                    
ibmcom/busybox                                                                      0                    
rancher/busybox                                                                     0                    
arm32v5/busybox                     Busybox base image.                             0                    
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run hello world
Unable to find image 'hello:latest' locally
docker: Error response from daemon: pull access denied for hello, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
See 'docker run --help'.
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run -it —rm hello-world:latest
docker: invalid reference format.
See 'docker run --help'.
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker pull busybox
Using default tag: latest
latest: Pulling from library/busybox
22b70bddd3ac: Pull complete 
Digest: sha256:6bdd92bf5240be1b5f3bf71324f5e371fe59f0e153b27fa1f1620f78ba16963c
Status: Downloaded newer image for busybox:latest
docker.io/library/busybox:latest
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker images
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
busybox      latest    bc01a3326866   40 hours ago   1.24MB
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run hello world
Unable to find image 'hello:latest' locally
docker: Error response from daemon: pull access denied for hello, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
See 'docker run --help'.
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker pull hello-world:latest
latest: Pulling from library/hello-world
2db29710123e: Pull complete 
Digest: sha256:e18f0a777aefabe047a671ab3ec3eed05414477c951ab1a6f352a06974245fe7
Status: Downloaded newer image for hello-world:latest
docker.io/library/hello-world:latest
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run hello world
Unable to find image 'hello:latest' locally
docker: Error response from daemon: pull access denied for hello, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
See 'docker run --help'.
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run --rm hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

@fai-wasimon ➜ /workspaces/intro2docker (main) $ run -it --rm busybox:latest
bash: run: command not found
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run -it --rm busybox:latest
/ # 
/ # ls
bin   dev   etc   home  proc  root  sys   tmp   usr   var
/ # cd
~ # 
~ # 
~ # exit
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker container ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED         STATUS                     PORTS     NAMES
2bed05781caf   hello-world   "/hello"   2 minutes ago   Exited (0) 2 minutes ago             exciting_brown
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run -it --rm busybox:latest echo "Hello World!"
Hello World!
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run -it --rm busybox:latest ls /etc
group        hosts        mtab         passwd       shadow
hostname     localtime    network      resolv.conf
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker run -it --rm busybox:latest cal 10 2022
    October 2022
Su Mo Tu We Th Fr Sa
                   1
 2  3  4  5  6  7  8
 9 10 11 12 13 14 15
16 17 18 19 20 21 22
23 24 25 26 27 28 29
30 31
@fai-wasimon ➜ /workspaces/intro2docker (main) $ ^Ccker pull busybox
@fai-wasimon ➜ /workspaces/intro2docker (main) $ docker pull busyboxdocker pull busybox


command line syntax -- entry point language for dockerfile