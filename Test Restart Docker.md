[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test: Restart Docker

This test will demonstrate DASHER's behaviour if you restart Docker.

## Requirements
* Use the [instructions provided here to restart docker](Admin%20Guide/Maintenance#additional-scripts) - run *./Windows/restart.bat* or *.Linux/restart.sh*.

## Tests
* After a period of time (>30minutes) check to see if you are able to log into XNAT and the sessions still appear. 
* *Windows:* The database is only backed up every 30 minutes, therefore data may be lost if created after the last backup. Follow the instructions for Windows (removing the latest *xnat.sql.gz* file) if an error occurs and DASHER does not start. 

## Results
The Uploader has successfully restarted.

---

**Next:** Go to the pub and celebrate, you're done!
