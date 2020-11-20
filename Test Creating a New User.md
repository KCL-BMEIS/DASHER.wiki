[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# User Test - Creating a New User

* When DASHER is installed it creates an *administrator* user and a *standard* user from the usernames and passwords specified in the *xnat.cfg*. Create a new standard user (on both the non-anonymised and pseudonymised XNAT) that is **prevented** from synchronising data with the remote server by following these instructions:
  * [Create and Edit Users](Admin%20Create%20and%20Edit%20Users)
* Once the new user is created log out as the *administrator* user and check you can log in to the non-anonymised server using both the standard user account created during installation and the standard user account created above. Check you can also login to the pseudonymised server with both user accounts.
  * [Logging in to the Servers](Guide%20Logging%20in%20to%20the%20Servers)
* In the pseudonymised server you should see for the RTTQA project that the user created during installation has the option on the right-hand side to initiate a project synchronisation with the remote server. 

<img src="uploads/ea791b6cb59cb4259731e9dbad0eaa0a/xsync_allowed2.png" width="75%">

* This should not be the case for the newly created standard user, who should see no such option on the right-hand side.

<img src="uploads/fa60448646f9c4572e8851d854a1b1c6/xsync_prevented.png" width="75%">



---

**Next** [User Test: Importing Data into DASHER](Test%20Importing%20Data%20into%20DASHER)
