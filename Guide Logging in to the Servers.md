[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

DASHER consists of two XNAT servers - a non-anonymised server and a pseudonymised server. Both servers can be accessed using a web browser. The URLs for the servers are:

* Non-anonymised server:
  * Non-SSL: http://[ip_address/URL] or
  * SSL: https://[ip_address/URL]
* Pseudonymised server:
  * Non-SSL: http://[ip_address/URL]:8082/anon or
  * SSL: https://[ip_address/URL]:443/anon
* where [ip_address/URL] is the IP address or URL that was specified in the [xnat.cfg](Install%20Editing%20DASHER%20Configuration File) file during installation. Also during installation the SSL/non-SSL option was determined.  
  * E.g. http://10.0.75.1
  * and  http://10.0.75.1:8082/anon

Navigating to these URLs will open the login screen as shown below. From here the user credentials can be entered to login to the server.

![login_page](uploads/36d08ff3225c603a49c145373df0849e/login_page.png)

Note - Two user accounts are created during installation, an *administrator* account and a *standard* user account, from the usernames and passwords provided in the xnat.cfg file (see [Editing DASHER Configuration File](Install%20Editing%20DASHER%20Configuration%20File) for more details). Further *standard* user accounts can be created by following the instructions here: [Create and Edit Users](Admin%20Create%20and%20Edit%20Users).

---
**Next**
* [Overview of DASHER](Guide%20Overview%20of%20DASHER)
