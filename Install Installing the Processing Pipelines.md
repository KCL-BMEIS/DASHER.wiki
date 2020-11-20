[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

![Installing Pipelines and Configuring XSync](uploads/b0d8f79661d5a81b0fb250b6c6b7df6a/Installing_Pipelines_V3-1.m4v)


# Install the Pipelines for Processing and Pseudonymisation in the non-Anonymised XNAT:

* Log in to the non-anonymised XNAT with the administrator account. The non-anonymised XNAT can be accessed with a web browser at:
  * Non-SSL: http://[xnat_host]
  * SSL: https://[xnat_host]
  * where [xnat_host] is the IP Address/URL specified in the *xnat.cfg* file.
  * E.g. http://10.0.75.1
* On some browsers a warning regarding *multiple sessions* may appear on the top if the browser is on the same computer as the server. This is because the install process creates sessions to set up the server. These sessions will expire after a while and the warnings can be ignored.
* Click under *Administer* -> *Pipelines*
* Click on *Add Pipeline to Repository*
* Add the following Pipelines one by one (ensuring no trailing spaces if copying):
        
           /data/xnat/scripts/pipelines/anonymise.xml
           /data/xnat/scripts/pipelines/delete_dicom_files.xml

These paths relate to the location of the files within the container, not the paths of the host computer. The *Custom Webpage* box can be left empty.

![install_pipeline1](uploads/012fed71923664de8812f177e54d7a01/install_pipeline1.png)


# Install the pipelines in the hospital Project:

* Go to the homepage by clicking the XNAT logo in the top left of the window ![xnat_logo](uploads/cca405479c7d8b76a186cfe022acabae/xnat_logo.PNG)
* Click on the project named with the hospital code. This takes you to the project page. 
* Select the Pipelines Tab.
* Select Add More Pipelines. A list of available pipelines will appear.
* For each pipeline, click on ‘Add’ and a pop-up windows will appear.

![install_pipeline2](uploads/840cb5bfb3b2c15668c4d7f7b947e336/install_pipeline2.png)

* Click on Submit.

---
**Next**
* [Setting up XSync](Install%20Setting%20up%20XSync)
