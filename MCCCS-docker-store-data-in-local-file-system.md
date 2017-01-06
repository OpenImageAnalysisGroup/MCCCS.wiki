# Working on the local file System

Instead of storing the example data downloads and result files within the docker container, it is possible, to mount a local file system folder into the container runtime. 

## Copy existing downloaded data to the local file system
If you already performed the example-run (see [[MCCCS docker run on example data]]), you may at first copy the downloaded example data and processing result to your local folder:

`docker cp mcccs:/start/example_data .`

This command copies the directory '/start/example_data' from the docker container, with name 'mcccs' to the current directory ('.'). 

## Working on the local file System
The MCCCS example code (see [[MCCCS docker run on example data]]) uses the folder '/start/example_data' for data download, data processing (temp files) and also for storing the result images and result data tables.

In order to start the MCCCS container in a way to use a local directory for data storage, use the following command to start MCCCS:

`docker run -v .:/start/example_data -it --name mcccs klukas/mcccs /bin/bash`

The '.' after the Parameter '-v' stands for the current directory, which would be mounted in the container as directory '/start/example_data'. If that directory already exists or contains data, that data will be hidden and not available. Instead the content of the current directory would be visible inside the container, instead.

By using this Approach, you just need to modify command step 2 in the example walk-through (see [[MCCCS docker run on example data]]), to use the local file storage.

### Adjust docker share settings if desired local folder is not accessible to docker (Windows)
If you get an error message like 'Error response from daemon: F: drive is not shared. Please share it in Docker for Windows Settings.', you need to open the docker control panel from notification area icon list. Select 'Shared Drives' and allow access to the desired drive.

### Read-only containers
You may add the paramter '--rm' to the run call above, to automatically remove the container once it is stopped. This helps and indicates, that the container is working in quasi read-only mode, result files and modifications are limited to the local mounted directory. This helps and becomes important, when multiple containers are used to process a larger number of data files in parallel. 