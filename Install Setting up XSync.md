[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

The installation process creates a project and sets it to sync to the remote server at UCL specified in the *xnat.cfg* file. However, the user name and password for the remote server need to be set. These should have been provided to you.

**Proxy!:** *If you are installing behind a proxy, skip this step.*

* Log in to the pseudonymised XNAT with the administrator account. The pseudonymised XNAT can be accessed with a web browser at:
  * Non-SSL: http://[xnat_host]:8082/anon
  * SSL: https://[xnat_host]:443/anon
  * where [xnat_host] is the IP Address/URL specified in the *xnat.cfg* file.
  * E.g. http://10.0.75.1:8082/anon
* Click on the project page (*RTTQA* in the test version of DASHER)
* Click on the *Manage* tab and click on the *XSync Configuration* section.
* Click on *Remote Credentials*. 
* Enter the remote XNAT username and password when asked. Click on Continue.


 ![xsync_crendentials](uploads/e03d5613ef531496092b9b889f8956b0/xsync_crendentials.png)

---
If you have followed all the installation instructions DASHER should now be ready to use on your system.\
Please see the User Guide for details on how to import data into DASHER, how to pseudonymise data, and how to sync data to a remote server:
- [User Guide](User%20Guide)

Please see the Admin Guide for details on how to perform administrative tasks such as adding new users, clinical trials, remote servers, and more:
- [Admin Guide](Admin%20Guide)
