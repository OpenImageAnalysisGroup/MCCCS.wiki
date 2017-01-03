# Using docker to perform the MCCCS example data analysis pipeline

## Download of the image and start of the docker container

To interact with the docker command line, start the `Terminal` application on Mac or Linux, on Windows start the `Windows PowerShell`. Then type the following commands.

1. Download image

   `docker pull klukas/mcccs`
2. Create, start and exit container

   `docker run -it --name mcccs klukas/mcccs /bin/bash`

   `exit`
3. Check list of Containers

   `docker ps -a`
4. Start and connect to existing stopped container

   `docker start -ai mcccs`

## Download example data and libraries

Within the MCCCS docker bash shell (use step 4 from previous section to start the shell) execute the following commands.

1. `cd start`
2. `./prepare_datasets.sh`

### Hyper-spectral example analysis (classification)

Within the MCCCS docker bash shell (still open from previous section, or from step 4 of section 1) perform the following operations.

1. `cd /start/example_data/hyper_example_1_classification/`
2. `bash process_hyper_example_1_classification.sh`

## Investigate current operation status of the running docker container

You may investigate the running processes (e.g. operation status of the MCCCS scripts), by connecting a second time to the container and then by starting e.g. top:

1. `docker exec -it mcccs /bin/bash`
2. Within the bash terminal start `top`

### Stop container
`docker stop mcccs`