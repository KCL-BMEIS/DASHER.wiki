[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Import RTSTRUCT without linked scan

This test demonstrates DASHER's behaviour if a single RTStruct file is imported without the associated image and how to handle such a case. Single RTStruct files do not fulfill the requirements for importing data as [described here](Guide%20Importing%20Data%20into%20DASHER#requirements). 

## Test

* Import the folder `[user_test_data_dir]/importLungData/Planning benchmark/RTstruct` containing only an RT structure set file without the linked CT either via the [observed import folder or via a DICOM push](Guide%20Importing%20Data%20into%20DASHER#import-mechanisms) into DASHER. 
* [Monitor the import progress in the prearchive](Guide%20Importing%20Data%20into%20DASHER#monitoring-import-progress-in-the-prearchive). You will notice that no file reaches the prearchive since an RTSRUCT without the linked scan does not fulfill [the requirements](Guide%20Importing%20Data%20into%20DASHER#requirements). 
* Check the import log file of the non-anonymised XNAT as [described here](Admin-Guide/Maintenance#logging) and note the *ERROR* at the bottom of the file that was raised due to the missing linked images. 
* Now import the complete dataset including CT, plan, dose and structure set, i.e. the whole folder  `[user_test_data_dir]/importLungData/Planning benchmark`.
* Again, [observe the import progress in the prearchive](Guide%20Importing%20Data%20into%20DASHER#monitoring-import-progress-in-the-prearchive). This time the dataset should be imported without any conflicts. 
* After the dataset was archived into the hospital project [navigate to the homepage of the non-anonymised XNAT](Guide%20Overview%20of%20DASHER#navigating-within-xnat) and take a look at the data contained within newly imported the session *CtE_Lung_P* for subject *CtE_Lung_P_Planning_Exercise*. 
 
## Results

### Log file indicating missing linked images
![image](uploads/b01e1d61dc22d9c83e0ef900bcc900d4/image.png)

### Complete session in hospital project
![image](uploads/880ff77040fc661d0d9b400e133909f0/image.png)

---

**Next** [User Test: Import - Quarantine](Test%20Import%20Quarantine)
