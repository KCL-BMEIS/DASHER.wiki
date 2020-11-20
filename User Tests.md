[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

**FOR RTTQA AND ARTNET TESTERS:**

**Before starting the User Tests, please read carefully the [Overview](Home) and [Requirements and technical details](Install%20Tested%20Platforms%20System%20Requirements%20and%20Other%20Considerations). The [XNAT Overview](Guide%20Overview%20of%20DASHER) is useful for navigating XNAT**

Here you can find an extensive list of User Tests that demonstrate the functionality of DASHER, and will test that it is working correctly on your system. We have provided data for performing these tests [see this page for instructions how to download this](Test%20Download%20Test%20Data).

We suggest you first complete the tests using the provided data, which we know should work correctly with DASHER. However, we would also like you to repeat the tests using 'dummy datasets' created using your own Treatment Planning Systems (TPS), e.g. from phantom scans. It is important that the header information in the dummy data resembles real data as much as possible, e.g. by including dummy information for all of the patient details that are usually present (name, DOB, etc.). The dummy datasets should **not** be anonymised/pseudonymised before being imported to DASHER. If you have suitable phantom scans from a variety of modalities (e.g. CT, MRI, PET) it would be very useful if you could test DASHER with these data as well. Testing DASHER with a wide variety of data from different scanners and TPS is the only way to ensure DASHER will work with data from different systems (and in particular those used in your hospital).

Please work through these tests and report any issues or comments via DASHER gitlab repo [Issues page](https://github.com/KCL-BMEIS/DASHER/issues).

When reporting an issue, please include your xnat.cfg file, your system setup (OS, memory, cpu etc) and the output to:

                docker image ls
                docker ps

Details of the different User Tests can be found via the links below. It is suggested to perform the tests in order, but it is not necessary to perform all the tests in a single session. The initial installation is part of the tests (tests no. 2-3) and may require a person with background knowledge of the local IT system. This may also be the case for test 17 "restarting docker". Those tests are marked in the table below with "IT support required". The other tests are aimed for users who will interact with the system on a day-to-day basis (including trial/user administration etc.). 

| No. | Name of test                                                                      | IT support required | 
| --- | --------------------------------------------------------------------------------- | --------------------|
|  1. | [Download Test Data](Test%20Download%20Test%20Data)                               |                     |
|  2. | [Installing DASHER](Test%20Installing%20DASHER)                     |                  X  |
|  3. | [Installing Plugins](Test%20Installing%20Plugins)                               |                  X  |
|  4. | [Adding Clinical Trial](Test%20Adding%20Clinical%20Trial)                         |                     |
|  5. | [Creating a New User](Test%20Creating%20a%20New%20User)                             |                     |
|  6. | [Importing Data into DASHER](Test%20Importing%20Data%20into%20DASHER)   |                     |
|  7. | [Pseudonymising Data 1](Test%20Pseudonymising%20data%201)                         |                     |
|  8. | [Export Pseudonymised Data Locally](Test%20Export%20Pseudonymised%20Data%20Locally) |                     |
|  9. | [Upload Data (XSync)](Test%20Upload%20Data%20XSync)                               |                     |
| 10. | [Import - DICOM push](Test%20Import%20DICOM%20push)                               |                     |
| 11. | [Import - Duplicate](Test%20Import%20Duplicate)                                 |                     |
| 12. | [Import - Single RTSTRUCT](Test%20Import%20Single%20RTSTRUCT)                     |                     |
| 13. | [Import - Quarantine](Test%20Import%20Quarantine)                               |                   X |
| 14. | [Pseudonymise - Edits](Test%20Pseudonymise%20Edits)                             |                     |
| 15. | [Pseudonymise - Missing structure](Test%20Pseudonymise%20Missing%20structure)     |                     |
| 16. | [Pseudonymise - Local research](Test%20Pseudonymise%20Local%20research)           |                     |
| 17. | [Restart docker](Test%20Restart%20Docker)                                       |                  X  |
