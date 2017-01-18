# Extract current MCCCS build from Docker image

You may either download the current MCCCS build from the GitHub release pages, or extract the current build from an Docker image, if you have downloaded and installed Docker for Windows. At this place the Docker extraction is explained. You need to have an installation of Docker, if it is not yet installed, first check the Docker website for instructions.

1. Use start menu to search for 'PowerShell'
2. Start 'Windows PowerShell'
3. cd c:\Temp
4. mkdir mcccs
5. cd mcccs
6. docker pull klukas/mcccs
7. docker create --name copysrc klukas/mcccs
8. docker cp copysrc:/start .
9. docker rm copysrc

# Activate / intstall Bash on Ubuntu on Windows

1. Enable developer mode
2. Use start menu to search for "windows features"
3. Select "Windows subsystem for Linux"
4. Reboot
5. Use start menu to search for "bash on ubuntu"
6. Start 'Bash on Ubuntu on Windows'

# Install OpenJDK 8 on Ubuntu on Windows

1. sudo add-apt-repository ppa:openjdk-r/ppa
2. sudo apt-get update 
3. sudo apt-get install openjdk-8-jdk
4. (if previously another java version has been installed) sudo update-alternatives --config java
5. (if previously another java version has been installed) sudo update-alternatives --config javac

# Install other required helper utilities

1. sudo apt-get install realpath parallel bc htop

# Download MCCCS example files

1. cd /mnt/c/Temp/mcccs/start
2. bash ./prepare_datasets.sh

# Start example scripts

For example for dataset 1:

1. cd example_data/segmentation_example_1_classification/
2. bash process_segmentation_example_1_classification.sh

# Example-run screenshots

![](https://github.com/OpenImageAnalysisGroup/MCCCS/raw/master/MCCCS/logo/MCCCS%20on%20Bash%20on%20Ubuntu%20on%20Windows%202.png)