[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Import Quarantine
## Background

The “protocol” determines what type of data is allowed into the hospital project of DASHER. Only allowed files will be available for anonymisation and synchronisation – other files will be sent to a quarantine project. This mechanism can be utilised for instance to prevent data from modalities that are known to burn patient data into the images (such as some ultrasound machines) to inadvertently being insufficiently anonymised. At the moment DASHER only pseudonymises header information and not pixel data directly.


For this test we will be using MR data which is known **not** to have patient information burnt into the image data. Hence moving it out of the *QUARANTINE* project can be safely done.

## Test
* Modify the protocol such that it sends data from a Siemens Magnetom “Aera” into the quarantine project as [described here](Admin%20Setting%20Quarantine%20Protocol). Edit the protocol of DASHER so that it has the following contents:
```
0008,0060   Modality                ALL
0008,1090   ManufacturersModelName  Aera
```
* [Restart the *tomcat server*](Admin-Guide/Maintenance#restarting-tomcat) and leave sufficient time for the changes to take effect. 
* Import the MR-dataset available in the folder `[user_test_data_dir]/importForQuarantine` either via the [observed import folder or via a DICOM push](Guide%20Importing%20Data%20into%20DASHER#import-mechanisms) into DASHER. 
* [Monitor the import progress in the prearchive](Guide%20Importing%20Data%20into%20DASHER#monitoring-import-progress-in-the-prearchive) and see how the incoming data is destined for the *QUARANTINE* project. 
* When the session was successfully archived into the *QUARANTINE* project, [navigate to that session](Guide%20Overview%20of%20DASHER#navigating-within-xnat).
* In a realistic clinical workflow at this stage you would validate that the image data contained in the quarantined session does not contain burnt-in patient information. Here we know that this is not the case and can proceed.
* To move the quarantined session out of the *QUARANTINE* project into the hospital project, [follow the instructions provided here](Admin%20The QUARANTINE Project). Note, that the *subject* will remain listed in the *QUARANTINE* project, but without any *session*. 

---

* Now, please revert the behaviour of DASHER to its default, i.e. no data is being sent to the *QUARANTINE* project. To do this modify the protocol as [described here](Admin%20Setting%20Quarantine%20Protocol) such that its contents is:
```
0008,0060   Modality                ALL
0008,1090   ManufacturersModelName  ALLOW ALL
```
* [Restart the *tomcat server*](Admin-Guide/Maintenance#restarting-tomcat) and leave sufficient time for the changes to take effect. Usually 30 minutes. 
* Verify that MR-data are now directly sent to the hospital project by importing the MR-dataset available in the folder `[user_test_data_dir]/importForQuarantine_part2` either via the [observed import folder or via a DICOM push](Guide%20Importing%20Data%20into%20DASHER#import-mechanisms) into DASHER. 
* [Navigate to the hospital project](Guide%20Overview%20of%20DASHER#navigating-within-xnat) and identify both MR sessions which are labelled *RTMAC-TRAIN-023* and *RTMAC-TRAIN-024*. 

## Results

### Session redirected to *QUARANTINE* project in the prearchive
![image](uploads/9a3d82be5f6bfa6ab3a8c8a69d1d099f/image.png)

### Session archived into the *QUARANTINE* project
![image](uploads/e0dc42cd6a374e1e1334dc42f9df77d4/image.png)

### Relocated session in hospital project
![image](uploads/860fd75c9ee2326badbc5009ee3dddcc/image.png)

### Import of MR-data after reverting to default protocol
![image](uploads/c97d118760a56b2e3425df75fbc00dfb/image.png)

--- 

**Next** [User Test: Pseudonymise with edits](Test%20Pseudonymise%20Edits)
