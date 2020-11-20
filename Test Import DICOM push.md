[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Import Data via DICOM-push
## Requirements
* Tool to send the data contained in the folder `[user_test_data_dir]/importViaDicomPush` to DASHER via a DICOM-push mechanism. [*Dicom Browser*](https://nrg.wustl.edu/software/dicom-browser/) is a freely available tool to perform a dicom-push. 

## Test

This section tests the DICOM receiver of DASHER. 

**If you are not able to send the data to the DICOM receiver as described requested below, please import the data using the *observed input folder* method as  done in a [previous test](Test%20Importing%20Data%20into%20DASHER) and [described here](Guide%20Importing%20Data%20into%20DASHER#the-observed-import-folder). The data is required for upcoming tests.**

* Use a tool of your choice to send the data contained in the folder `[user_test_data_dir]/importViaDicomPush` to DASHER using the [infromation provided here](Guide%20Importing%20Data%20into%20DASHER#the-uploaders-dicom-receiver). 

* Once the data is sent, [monitor the import progress in the prearchive](Guide%20Importing%20Data%20into%20DASHER#monitoring-import-progress-in-the-prearchive).

## Results
The images appear in the prearchive.

![image](uploads/c98a1aa016a1032625f78b91b1ad9273/image.png)

And in the non-anonymised XNAT

![image_mod](uploads/940cbb6dec566d8f288aba0d946b99c4/image_mod.png)

---

**Next:** [User Test: Importing duplicate data](Test%20Import%20Duplicate)
