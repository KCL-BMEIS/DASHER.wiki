[[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Import duplicate data

This test will demonstrate DASHER's behaviour if you attempt to import a duplicate of an existing dataset.

## Requirements
* In the hospital project of the non-anonymised XNAT the subject *DECT_Phantom_Test* with the session *zzzDECTPhantom* must be present. This dataset was part of the import during the first [import user test](Test%20Importing%20Data%20into%20DASHER).

## Test
* Import the dataset available in the folder `[user_test_data_dir]/importViaObservedFolder/CT_struct_plan_dose` either via the [observed import folder or via a DICOM push](Guide%20Importing%20Data%20into%20DASHER#import-mechanisms) into DASHER. 
* [Monitor the import progress in the prearchive](Guide%20Importing%20Data%20into%20DASHER#monitoring-import-progress-in-the-prearchive) and see how a conflict is raised. 
* Since a dataset in the non-anonymised XNAT can be pseudonymised several times, there is no need to keep multiple copies of the same data in the non-anonymised XNAT. Resolve the conflict as [described here](Guide%20Importing%20Data%20into%20DASHER#import-conflicts) to delete the duplicate dataset from the prearchive.


## Results

### Conflict raised in the prearchive

![image](uploads/8b08dbc6a200ce9b49e2df5894a65e9d/image.png)

---

**Next** [User Test: Importing an RTStruct file without a linked scan](Test%20Import%20Single%20RTSTRUCT)
