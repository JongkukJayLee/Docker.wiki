Learning Docker

https://www.linkedin.com/learning/learning-docker-2/why-create-containers-using-docker?pathUrn=urn%3Ali%3AlyndaLearningPath%3A5c48d3fc498e244c8376de8c&u=2169170

Command:

docker ps --format $FORMAT

echo $FORMAT

Create ubuntu, if it cannot find this image in local, then it finds on Internet.

docker run -ti ubuntu:latest bash

With this command, you can go into the docker using bash shell

Outside, you can use docker ps -l --format=$FORMAT

![pc1](https://github.com/JongkukJayLee/Docker/blob/master/images/d1.jpg)

```
PS C:\Users\jongkukl> docker commit heuristic_gauss my-image-1
sha256:0f853b8bdbd74ee15ca74e71e0e4259128a88016589e57986d0eb0df5b7ec039
PS C:\Users\jongkukl> docker images
REPOSITORY                   TAG                 IMAGE ID            CREATED             SIZE
my-image-1                   latest              0f853b8bdbd7        24 seconds ago      73.9MB
dataextract-productsummary   latest              e6f6833dcd7d        9 days ago          252MB
adoptopenjdk                 8-jre-hotspot       3530c64022ed        3 weeks ago         206MB
ubuntu                       latest              1d622ef86b13        3 weeks ago         73.9MB
PS C:\Users\jongkukl> docker run my-image-1:latest bash
PS C:\Users\jongkukl> docker run -it my-image-1:latest bash
root@6d57e64eca80:/# ls -al
total 56
drwxr-xr-x   1 root root 4096 May 17 03:01 .
drwxr-xr-x   1 root root 4096 May 17 03:01 ..
-rwxr-xr-x   1 root root    0 May 17 03:01 .dockerenv
lrwxrwxrwx   1 root root    7 Apr 23 11:06 bin -> usr/bin
drwxr-xr-x   2 root root 4096 Apr 15 11:09 boot
drwxr-xr-x   5 root root  360 May 17 03:01 dev
drwxr-xr-x   1 root root 4096 May 17 03:01 etc
drwxr-xr-x   2 root root 4096 Apr 15 11:09 home
lrwxrwxrwx   1 root root    7 Apr 23 11:06 lib -> usr/lib
lrwxrwxrwx   1 root root    9 Apr 23 11:06 lib32 -> usr/lib32
lrwxrwxrwx   1 root root    9 Apr 23 11:06 lib64 -> usr/lib64
lrwxrwxrwx   1 root root   10 Apr 23 11:06 libx32 -> usr/libx32
drwxr-xr-x   2 root root 4096 Apr 23 11:06 media
drwxr-xr-x   2 root root 4096 Apr 23 11:06 mnt
drwxr-xr-x   2 root root 4096 Apr 23 11:06 opt
dr-xr-xr-x 146 root root    0 May 17 03:01 proc
drwx------   2 root root 4096 Apr 23 11:09 root
drwxr-xr-x   1 root root 4096 Apr 24 01:07 run
lrwxrwxrwx   1 root root    8 Apr 23 11:06 sbin -> usr/sbin
drwxr-xr-x   2 root root 4096 Apr 23 11:06 srv
dr-xr-xr-x  13 root root    0 May 17 02:21 sys
-rw-r--r--   1 root root    0 May 17 02:58 test.txt
drwxrwxrwt   2 root root 4096 Apr 23 11:09 tmp
drwxr-xr-x   1 root root 4096 Apr 23 11:06 usr
drwxr-xr-x   1 root root 4096 Apr 23 11:09 var
root@6d57e64eca80:/#
```



















