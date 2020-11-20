[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

## Remove previous installation:

Check that Docker is still running (look in the system tray). If it is not running, restart it.\
![docker_is_running](uploads/82aeb9b7cdbaee1e33d3c5960828fb92/docker_is_running.png)

Open the Command Prompt:\
![windows_cmd_prompt1](uploads/f7617b36b6f4fda3288c63a06674a052/windows_cmd_prompt1.png)    	

Navigate to the [install folder]\DASHER\Windows folder, e.g. using cd: 

               cd c:\DASHER\DASHER\Windows

run the clean_docker.bat script:

               clean_docker.bat

and 

`docker swarm leave`

**Then delete the entire contents of the [install folder].**\
Also delete the storage_path and import_data_folder if they were not inside the [install folder].

## Download DASHER:

If using Git:

Navigate to the [install folder] folder (if not already there)

    cd c:\DASHER\

then clone the repository

    git clone --branch test_release_v4 https://gitlab.com/KCL-BMEIS/Data-Analytics/data_uploader.git


---
**Next**
* [Editing DASHER Configuration File](Install%20Editing%20DASHER%20Configuration%20File)
