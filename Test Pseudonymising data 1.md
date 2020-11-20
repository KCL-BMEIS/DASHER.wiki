[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User test: Pseudonymising data 1

## Requirements
* Successfully imported subject *DECT_Phantom_Test* [from previous task](Test%20Importing Data into DASHER).

## Tests

This test will pseudonymise previously imported data. 

* For the session **zzzDECTPhantom** of the subject **DECT_Phantom_Test** perform a **manual** pseudonymisation into the project **RTTQA** for the trial called **testtrial1**. Follow the [instructions provided here](Guide%20Pseudonymising%20Data).
* To initiate the pseudonymisation select the *subject ID* to be *[hospital_code]_subPseudon_01* and the *session ID* to be *[hospital_code]_sesPseudon_01* (replace *[hospital_code]* with your hospital code. Reason: since we expect to receive the same test data on the remote XNAT server we need to make sure that the IDs of that same dataset are different from each site. In a real-world application scenario this would usually not be required since the data will be different).
* Take a look at the pseudonymisation session report [as described here](Guide%20Pseudonymising%20Data#pseudonymised-session-report).
* Login to the pseudonymised XNAT and [navigate to the pseudonymised session as described here](Guide%20Logging in%20to%20the%20Servers).
  * Note that any special characters, in this example the underscore, were removed from the session and subject IDs. 
* Inspect the DICOM header with DASHER as [described here](Guide%20Pseudonymising%20Data#viewing-the-dicom-header-of-the-pseudonymised-data).

## Results

### The Pseudonymisation form

![image](uploads/0d53848eac843027213c67598f140392/image.png)

### The pesudonymised session report

![image](uploads/d92d1e972388a359767379bae05faf30/image.png)

### The pseudonymised session 

![image](uploads/d7a31d4052a4e07883f4102e64f94313/image.png)


---

**Next:** [Exporting Pseudonymised Data locally](Test%20Export%20Pseudonymised%20Data%20Locally)
