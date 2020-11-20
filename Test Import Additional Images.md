[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# Requirements
* Subject *NH1074* with session ID *NH1074* present in non-anonymised XNAT

# Test
Here an additional PET scan is added to the CT and RTStruct file that was imported into DASHER in [the first data import test](Test%20Importing%20Data%20into%20DASHER). The PET scan should be added to the same session as the previous data - well it should - it doesn't.

* Use either the observed import folder or the DICOM push method to import the data in folder `[install_dir]/tests/UserTestData/03_importAdditionalScan` into DASHER.

# Results

Conflict in prearchive. 

---
**Next:** [Importing duplicate images](Test%20Import%20Duplicate)