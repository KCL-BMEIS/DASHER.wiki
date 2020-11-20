[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# Installing Plugins

This test will get you to install XNAT plugins for both, the non-anonymised and the pseudonymised instance. Plugins in general extend the functionality of XNAT and in this particular test case they add the *RTTQA* branding to the browser interface. The plugins you need are part of the test data that you [can download as described here](Test%20Download%20Test%20Data) and are in the folder `[user_test_data_dir]/installingPlugins`.  

Follow the [instructions provided here](Admin%20Maintenance#installing-new-plugins-in-an-existing-uploader) to 

* add the plugin `rrtqa-branding-plugin-1.0.0.jar` to the non-anonymised XNAT instance, 
* the plugin `rttqa-anon-branding-plugin-1.0.0.jar` to the pseudonymised XNAT instance

Overwrite potentially already existing plugins with the same name. 

# Results

After both plugins were successfully installed and the tomcat services were restarted the RTTQA logo should appear on the login page and in the header of the main XNAT interfaces instead of the standard XNAT logo. 

![image](uploads/71d7da3bc3b797dd705080ed6d20db48/image.png)

---

**Next** [Adding Clinical Trial](Test%20Adding%20Clinical%20Trial)


