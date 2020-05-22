Learning Docker
===============

https://www.linkedin.com/learning/learning-docker-2/why-create-containers-using-docker?pathUrn=urn%3Ali%3AlyndaLearningPath%3A5c48d3fc498e244c8376de8c&u=2169170

__Useful Command:__

```
docker build -t dataextract-productdata . 
docker run dataextract-productdata:latest -i
docker run -p 8000:8000 dataextract-productdata:latest -i

docker stop xxx
docker rm xxx
docker system prune -a
```

2. Using Docker
----------------

__The Docker flow: Images to containers__

![pc1](https://github.com/JongkukJayLee/Docker/blob/master/images/d1.jpg)

https://www.linkedin.com/learning/learning-docker-2/the-docker-flow-images-to-containers?pathUrn=urn%3Ali%3AlyndaLearningPath%3A5c48d3fc498e244c8376de8c&u=2169170

Command:

docker ps --format $FORMAT

echo $FORMAT

Create ubuntu, if it cannot find this image in local, then it finds on Internet.

```
docker run -ti ubuntu:latest bash
```

With this command, you can go into the docker using bash shell

Outside, you can use 

```
docker ps -l --format=$FORMAT
```

__The Docker flow: Containers to images__

https://www.linkedin.com/learning/learning-docker-2/the-docker-flow-containers-to-images?pathUrn=urn%3Ali%3AlyndaLearningPath%3A5c48d3fc498e244c8376de8c&u=2169170

(1) Open cmd

(2) docker run -it ubuntu:latest bash

-it: interact and terminal

(3) Create file(ex: touch test.txt)

(4) Open another cmd

(5) docker ps -l --format=$FORMAT

(6) docker commit <running docker name> <new images name>

ex: docker commit heuristic_gauss my-image-1
 
(7) run new image

docker run -it my-image-1:latest bash

(8) list files: ls -al

(9) conform if there is test.txt file in new docker

__Run processes in containers__

```
docker run --rm -ti ubuntu sleep 5

--rm: clean up

```

```
docker run -ti ubuntu bash -C "sleep 3; echo all done"

After 3 sec, shows "all done"

```

```
docker run -d -it ubuntu bash

-d: run background
```

Docker — attach vs exec commands

https://medium.com/bb-tutorials-and-thoughts/docker-attach-vs-exec-commands-473f591da3a8

>Both are used to explore the running container if you want to do that with the new command process or without exiting the running container use docker exec.

__Manage containers__

```
docker run --name example -d ubuntu bash -c "lose /etc/password"

docker logs example

bash: lose: command not found
```

```
docker kill container_name

docker rm container_name
```

>So stop attempts to trigger a graceful shutdown by sending the standard POSIX signal SIGTERM, whereas killjust kills the process by default (but also allows to send any other signal)

__Resource Constraint__

* Memory limits

```
docker run --memory maximum-allowed-memory image-name command
```
* CPU limits

```
docker run --cpu-shares relative to other container

docker run --cpu-quota to limit it in general
```

__Exposing ports__

Container Networking

* Programs in containers are isolated form the internet by default.
* You can group your containers into "private" networks.
* You explicitly choose who can connect to whom.
* Expose ports to let connections in
(docker allows access from outside network) 
* Private networks to connect between containers
* Explicitly specifies the port inside the container and outside
* Exposes as many ports as you want
* Requires coordination between containers
* Makes it easy to find the exposed ports

![pc1](https://github.com/JongkukJayLee/Docker/blob/master/images/d2.jpg)

```
docker run --rm -it -p 45678:45678 -p 45679:45679 --name echo-server ubuntu:14.04 bash

ex: docker run -it -p 45678:45678 -p 45679:45679 my-image-netcat3

--rm: clean up
-it: interact terminal
-p: publish
45678:45678 - internal/external port
45679:45679 - second port

```

Both port can be used in internal network, and if putting words then both show the words.

```
> nc localhost 45678
```

```
> nc localhost 45679
```

This time, we can connect 'netcat(nc)' inside client docker instead of local cmd.

![pc1](https://github.com/JongkukJayLee/Docker/blob/master/images/d3.jpg)

As you can see above picture, it works!

__Exposing Ports Dynamically__

* The port inside the container is fixed
* The port on the host is chosen from the unused ports
* This allows many containers running programs with fixed ports
* This often is used with a service discovery program like __kubernetes__

We saw that we can explicitly define the exposing port internal and external docker. If we want automatically to define the external port, then we can omit the external port definition part. In this case, docker automatically search the unused ports and put a port of them.

```
ex: docker run -it -p 45678 -p 45679 my-image-netcat3
```

![pc1](https://github.com/JongkukJayLee/Docker/blob/master/images/d4.jpg)

__Container networking__

```
> docker network ls                                                                                 
NETWORK ID          NAME                DRIVER              SCOPE
8d2792bbfe65        bridge              bridge              local
44cd3792ef30        host                host                local
97b1b094cba4        none                null                local
```

__bridge:__ used only among containers
__host:__ used externally
__none:__ no networking

3. Building Docker Images
-------------------------

__Tagging Images__

* Tagging gives images names

* docker commit tags images

* Example of the name structure:

```
registry.example.com:port/organization/image-name:verson-tag
or
organization/image-name is often enough
```

__docker pull__

* Run automatically by __docker run__

* Useful for offline work

* Opposite: docker push

__Cleaning Up__

* Images can accumulate quickly

```
docker rmi image-name:tag

docker rmi image-id
```




















