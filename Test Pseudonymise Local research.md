[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Pseudonymise for local research

In this test you will generate a project for local research in the pseudonymised XNAT and will perform several pseudonymisations into this project.

## Requirements
To perform the pseudonymisation in this test, you will need to have performed the following:
* In the non-anonymised XNAT a subject *DECT_Phantom_Test* has to have the session *zzzDECTPhantom*. This dataset was imported in [this user test](Test%20Importing%20Data%20into%20DASHER). 
* In the non-anonymised XNAT a subject *RTMAC-TRAIN-023* has to have the session *RTMAC-TRAIN-023*. This dataset was imported in [this user test](Test%20Import%20Quarantine). 
* In the non-anonymised XNAT a subject *CtE_Lung_P_Planning_Exercise* has to have the session *CtE_Lung_P*. This dataset was imported in [this user test](Test%20Import%20Singe%20RTSTRUCT). 
* The additional clinical trials have to be installed as done in [this user test](Test%20Adding%20Clinical%20Trial).

## Tests
* Create a project with the name, running title, and ID as *LOCAL* for local research purposes. [Follow these instructions](Admin%20Adding%20a%20Project%20for%20Local%20Research). 
* Set the permissions of the standard user created during the installation to *member* as [described here](Admin%20Create%20and%20Edit%20Users#editing-the-details-and-roles-of-an-existing-user).

---
* In the non-anonymised XNAT navigate to the session *zzzDECTPhantom* of subject *DECT_Phantom_Test*.
* Pseudonymise this with the following settings ([as described here](Guide%20Pseudonymising%20Data))
  * Target project **LOCAL**
  * And **automatic** ID generation
* Login to the pseudonymised XNAT, identify the newly added *subject* and *session* in the project *LOCAL* and follow the steps performed in [this *User Test*](Test%20Export%20Pseudonymised%20Data%20Locally) to validate the pseudonymisation with your TPS.
---
* In the non-anonymised XNAT navigate to the session *RTMAC-TRAIN-023* of subject *RTMAC-TRAIN-023*.
* Pseudonymise this with the following settings ([as described here](Guide%20Pseudonymising%20Data))
  * Target project **LOCAL**
  * And **manual** ID generation
  * Clinical tial name **No Trial**
  * Subject ID: **localMRSubject**
  * Session ID: **localMRSession** 
* Login to the pseudonymised XNAT, identify the newly added *subject* and *session* in the project *LOCAL* and follow the steps performed in [this *User Test*](Test%20Export%20Pseudonymised%20Data%20Locally) to validate the pseudonymisation with your TPS.
---
* In the non-anonymised XNAT navigate to the session *CtE_Lung_P* of subject *CtE_Lung_P_Planning_Exercise*.
* Pseudonymise this with the following settings ([as described here](Guide%20Pseudonymising%20Data))
  * Target project **LOCAL**
  * And **manual** ID generation
  * Clinical tial name **trial_testLung**
  * Subject ID: **lungSubject**
  * Session ID: **sessionAccordingToTrial** 
* Login to the pseudonymised XNAT, identify the newly added *subject* and *session* in the project *LOCAL* and follow the steps performed in [this *User Test*](Test%20Export%20Pseudonymised%20Data%20Locally) to validate the pseudonymisation with your TPS.
* You may have noted, that the edits in the structure label names were no longer required, since DASHER saved these changes to your subject. Also DASHER suggested the subject name that was used in the trial ([c.f. this user test](Test%20Pseudonymise%20Edits))



## Results
### Two projects are available in the pseudonymised XNAT.
![image](uploads/50ce4c87b5d16187c3a9a739aa9ab844/image.png)

### Automatically generated IDs in the project *LOCAL*
![image](uploads/7f46d35fd552fddd35989ad80324170e/image.png)

### Manually defined IDs for pseudonymisation into project *LOCAL*.
![image](uploads/d426d3d2f28a6d762d4c15d153bebd91/image.png)

### All three new pseudonymised subjects appear in the LOCAL project
![image](uploads/b1c33fd707491380881f12f30e3fc0ab/image.png)

---

**Next** [User Test: Restart Docker](Test%20Restart%20Docker)
