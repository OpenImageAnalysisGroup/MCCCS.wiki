Welcome to the MCCCS wiki!

MCCCS is currently being finalized and tested.

[[Current Bugs]]

## Docker Integration

MCCCS is automatically compiled from the GitHub sourcecode and compiled into a Docker Image. The docker Image may be used to run MCCCS but also to extract the startup-scripts and current build (JAR) of MCCCS. The according command line calls are explained in the following.

### Download current docker image

(1) `docker pull klukas/mcccs`

### Create MCCCS Container (runnable instance)

A docker container is an 'instance' of the docker image, which can be used for execution and data extraction.

Use the following command to create an container (without starting it):

(2) `docker create --name mcccs klukas/mcccs`

### Start container
Use the following command to start the container and to connect to it via a bash terminal Interface:

(3) `docker run -it mcccs /bin/bash`

You may exit the container by closing the bash console using the command `exit`.

### Start another process in a running container

You may investigate the running processes (e.g. operation status of the MCCCS scripts), by connecting a second time to the container and then by starting e.g. top:

(4) `docker exec -it mcccs /bin/bash`

(5) Within the bash terminal start `top`

### Stop container
(5) `docker stop mcccs`

## MCCCS docker walk-through

[[Docker run on example data]]