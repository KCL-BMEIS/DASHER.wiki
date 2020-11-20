[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Upload Data (XSync)
## Requirements

* Sucessfully pseudonymised session *[hospital_code]sesPseudon01* in pseudonymised XNAT.
* XSync to remote server [configured including remote credentials](Install%20Setting%20up%20XSync).

## Test

This section tests the synchronisation of data with a remote XNAT server which was configured during the installation. 

* Navigate to the session *[hospital_code]sesPseudon01* and [initiate the synchronisation as described here](Guide%20Uploading%20Data%20to%20a%20Remote%20Server). 
* To confirm that the data was sent correctly, login to the remote server (you need your remote credentials for this) defined for the project and see if the data was uploaded correctly. You can download the data from the remote server, too. 

## Results

The session was sucessfully synchronised with dart-xnat.cs.ucl.ac.uk
![image](uploads/08240238e1c7f85524be2a3bd17fce49/image.png)

---

**Next**: [User Test: Import data via DICOM push](Test%20Import%20DICOM%20push)
