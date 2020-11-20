[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

Open the Command Prompt:

![windows_cmd_prompt1](uploads/f7617b36b6f4fda3288c63a06674a052/windows_cmd_prompt1.png)*        	

cd to the [install folder]\DASHER\Windows directory, e.g.: 

               cd c:\[install folder]\DASHER\Windows

Run build script: 

               build.bat

The build process can take a considerable amount of time, depending on the internet speed etc. A series of tests will follow, which will also take a considerable time. The total process can take an hour or more. Please be patient and allow the build and tests to finish.

The command prompt will update as the build and tests progress, and will indicate when the process has finished. If the build and tests were successful the command prompt should look like this:

![install_success](uploads/7c5ebe5f60ddea3fb95427b11f6b5a5a/install_success.png)

You can also check the docker containers are running by typing the following command in the command prompt:

            docker ps

There should be 5 active containers:


![docker_ps](uploads/c5c654fa482641be85cda2e291a9c223/docker_ps.png)

If the build or tests did not appear to complete successfully, or if there are not 5 active containers running as shown above, please raise an issue on the [Issues page](https://github.com/KCL-BMEIS/DASHER/issues).

Please include your xnat.cfg file, your system setup (OS, memory, cpu etc), the outputs to:

                docker image ls
                docker ps

And the log files:\
*[storage_path]/scripts1/logs/setup-xnat.log*\
*[storage_path]/scripts2/logs/setup-xnat.log*

---
**Next**
* [Installing the Processing Pipelines](Install%20Installing%20the%20Processing%20Pipelines)
