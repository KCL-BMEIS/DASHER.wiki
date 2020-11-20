[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Pseudonymise - Missing structure
This test demonstrates the workflow when a dataset with a missing structure is attempted to be pseudonymised. 

## Requirements

To perform the pseudonymisation in this test, you will need to have performed the following:
* In the non-anonymised XNAT a subject *Lung_SABR_planning* has to have the session *zzz-SARONplanning*. This dataset was imported in [this user test](Test%20Import%20DICOM%20push). 
* The additional clinical trials have to be installed as done in [this user test](Test%20Adding%20Clinical%20Trial).

## Test
* [Navigate to the session](Guide%20Overview%20of%20DASHER#navigating-within-xnat) *zzz-SARONplanning* of subject *Lung_SABR_planning*.  
* Pseudonymise this session as [described here](Guide%20Pseudonymising%20Data) with the following settings:
  * Select a **manual** psudonymisaion,  
  * Project **RTTQA** as the target project,
  * Trial **trial_testAddMissing**,
  * Trial subject ID **[YourHospitalCode]_subAddMissing_03** (again, replace **[YourHospitalCode]** as [previously done](Test%20Pseudonymising%20data%201))
  * Trial session ID **[YourHospitalCode]_sesAddMissing_03**. 
* When you now click on *Validate* you will notice that there are more required structures (i.e. 6) than currently available (i.e. 5). You need to *Cancel* this pseudonymisation. In a real-world application scenario this means that you have to 
  * go back to your TPS, 
  * add the missing structure, 
  * export the structure and linked image and 
  * import the new dataset into DASHER.
* We have a dataset ready for you where these steps were performed here: `[user_test_data_dir]/importMissingStructure_part2`. Import this dataset either via the [observed import folder or via a DICOM push](Guide%20Importing%20Data%20into%20DASHER#import-mechanisms) into DASHER. 
* [Monitor the import progress in the prearchive](Guide%20Importing%20Data%20into%20DASHER#monitoring-import-progress-in-the-prearchive) and see how a conflict is raised because a dataset with the same subject and session ID already exists.
* Resolve the import conflict by renaming the imported session to *zzz-SARONplanning_addStruct* as [described here](Guide%20Importing%20Data%20into%20DASHER#import-conflicts).
* Once the import is complete, [navigate to the session](Guide%20Overview%20of%20DASHER#navigating-within-xnat) *zzz-SARONplanning_addStruct* of subject *Lung_SABR_planning*.  
* Pseudonymise this session as [described here](Guide%20Pseudonymising%20Data) with the following settings above.
* Now, validate and pseudonymise this session. 
* Follow the steps performed in [this *User Test*](Test%20Export%20Pseudonymised%20Data%20Locally) to validate the pseudonymisation with your  TPS.

 
## Results
### Renaming imported session in the prearchive
![image_mod2](uploads/a038a2a0c4c6f1430b64a9a97a973cf0/image_mod2.png)

### Pesudonymised session in the second XNAT
![image](uploads/c3b9c8814a25376ee95335b51f132946/image.png)

---

**Next** [User Test: Pseudonymise for local research](Test%20Pseudonymise%20Local%20research)
