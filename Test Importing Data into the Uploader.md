[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User test: Importing Data into DASHER

The *import folder* of DASHER allows you to import data by simply copying data into this folder. You can import one or multiple datasets at a time. This test will explore this option by importing two datasets at once.



# Import the data:
* Copy the data provided in the folder `[user_test_data_dir]/importViaObservedFolder` into the *import folder*. [Use the instructions provided here](Guide%20Importing Data into DASHER#the-observed-import-folder). 
* Observe the import progress by [following these instructions](Guide%20Importing%20Data%20into%20the%20Uploader#monitoring-import-progress-in-the-prearchive). 
* Navigate to the subjects *DECT_Phantom_Test* and have a look at the session pages as described [here](Guide%20Overview%20of%20DASHER#navigating-within-xnat).
* Repeat the previous point for subject *NH1074*.

# Results

## Prearchive
During the import the prearchive should show the following:

![image](uploads/61e3d07e2d3b55052bae9f53c83ecc07/image.png)

In the prearchive you can already see where the data will end up in the non-anonymised XNAT after the data was successfully received. For instance the first dataset will appear in the project *LHC* as subject *DECT_Phantom_Test* with a session *zzzDECTPhantom*. 


## XNAT homepage

![image](uploads/30724ffdfa73fb1e4ce367e783c29538/image.png)

After a few minutes all the data will appear in the hospital project. You should see on the homepage of the non-anonymised XNAT under *Recent Data Activity* that the *zzzDECTPhantom* and *HN1074* has appeared. 

## DECT_Phantom_test session

![image](uploads/4da023ffcad7ee541256a4a56d82d0e4/image.png)

---

**Next** [User test: Pseudonymising data 1](Test%20Pseudonymising%20data%201)
