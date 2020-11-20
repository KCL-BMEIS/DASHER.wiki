[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

## Prerequisites:

Before installing DASHER, please install Docker CE. Please see Documentation for Docker CE:


[Docker Installation Instructions](https://docs.docker.com/install/)


and if downloading DASHER code via Git, you'll need to install Git for Windows:


[Download GIT](https://git-scm.com/downloads)

When installing GIT, ensure to leave the option to install environment variables selected. 

You will also need an account (username and password) of a remote XNAT server to synchronise the data to. This should be provided to you before installation. 

## UPDATE August 2020: WSL2:

Windows have introduced WSL2 - Windows Subsystem for Linux - to run Linux Docker containers natively on Windows. WSL2 requires Windows build 2004 onward, and the latest Docker Desktop. If you do have WSL2 you do not need to change Docker settings as described below. You just need to ensure that WSL2 is enabled.

**Change Docker Settings (Only change settings if not using WSL2) :**

Ensure any drives you intend to use are shared with Docker:

![docker_windows_settings1](uploads/40b74cf26e2b76ae1694daf8e0fb3907/docker_windows_settings1.png)

Ensure containers have sufficient resources. DASHER requires 7GB ram and 4 CPUs. The disk image size is dependent on the amount of data expected to be stored:

![docker_windows_settings2](uploads/605a26fe2be68eb05cd1f1077f702d9b/docker_windows_settings2.png)


## Download DASHER:

Create a [install folder] for installing DASHER, e.g. C:\DASHER

Open the Command Prompt:


![windows_cmd_prompt1](uploads/f7617b36b6f4fda3288c63a06674a052/windows_cmd_prompt1.png)*     

cd to the [install folder] folder (if not already there), for example:

      cd  C:\DASHER\

then clone the repository

      git clone https://gitlab.com/KCL-BMEIS/Data-Analytics/data_uploader.git


---
**Next**
* [Editing DASHER Configuration File](Install%20Editing%20DASHER%20Configuration%20File)
