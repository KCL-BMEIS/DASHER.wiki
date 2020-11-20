[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

Additional remote repositories can be added to DASHER. Each remote XNAT repository needs a separate *Project* in the Pseudonymised XNAT from which to synchronise. User credentials and a destination XNAT project on the remote XNAT repository are required. You must then create a new Project on the Pseudonymised XNAT in order to synchronise data from. 

For RTTQA and ARTNET, the remote XNAT projects are named after your hospital code (for example *KCL* for King's College London). For testing, there is only one destination XNAT server - dart-xnat.cs.ucl.ac.uk.

In the example below, the Pseudonymised project *RTTQA* syncrhronises data to a remote XNAT repository managed by RTTQA. The other Pseudonymised *ARTNET* synchronises to the remote XNAT repsitory managed by ARTNET.



![ARTNET and RTTQA Uploader Configuration](uploads/ee5c085fa74d073eaf7d2ab512225002/artnet_and_rttqa_uplaoder_setup.jpg)


* Log onto the Pseudonymized XNAT.
* from the top menu, click on New/Add Project
* Fill in the project details - further information can be found on the [XNAT website](https://wiki.xnat.org/documentation/how-to-use-xnat/creating-and-managing-projects). You can ignore keywords, aliases and Investigators etc. Select *Protected* project, as shown in example:



![Create a Project on Pseudonymised XNAT Site](uploads/c836723da78e74aa0391557904ba36dc/Create_Anon_Project.png)

* When the project has been created, configure XNAT - on the project page, select the Manage tab. A list of new tabs appear - select the XSync tab, as shown below: 

![Xsync Tab](uploads/f33c446f9d6dda42cf8a196eed31a97c/manage_project_xsync_tab.png)

**If installed behind a proxy server please read [these instructions](Install%20Installing%20behind%20a%20proxy). The following will not work:**

* Fill in the remote server details. You should have the details beforehand and the name of the project you are syncing to on the remote XNAT server. In the example below, a project KCL exists on the remote XNAT server dart-xnat.cs.ucl.ac.uk. Sync setting should be set to *On Demand*. Select all resources to be be synced. After clicking *Submit*, a window will appear asking for the credentials of the remote server.

![Xsync Configuration](uploads/d87e2c9a948e4ea08ae9c1be40958a7b/xsync_config.png)

* The project will be available in the Pseudonymisation form after a maximum of 10 minutes. If required sooner, on the host server run:
 
              sudo ./Linux/update_xnat_projects.sh (Linux) or ./Windows/update_xnat_projects.bat (Windows)