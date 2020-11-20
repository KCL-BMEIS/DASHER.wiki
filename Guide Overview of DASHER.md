[Home](Home) |
[Installation Guide](Installation%20Guide) |
[User Guide](User%20Guide) |
[Admin Guide](Admin%20Guide) |
[User Tests](User%20Tests)

--------------------

# Non-anonymised and Pseudonymised XNAT instances

DASHER consists of two separate XNAT servers, one containing the non-anonymised data and the other containing the pseudonymised data. Full instructions for XNAT can be found in the [XNAT User Guide](https://www.xnat.org/), however, DASHER uses heavily customised versions of XNAT, with many features deliberately removed to simplify or restrict use, so some parts of the user guide may not be applicable to DASHER.

Once you have logged on to DASHER you will be presented with the home page. **Note**: The controls available will vary with the permissions granted to the user account you use for logging in. 

On the non-anonymised server you should see two projects listed on the left-hand side, one named with the hospital code for your site (KCL in the example below) and the other called QUARANTINE. See [The QUARANTINE Project](Guide%20The%20QUARANTINE%20Project) for more details:

![uploader_homepage](uploads/c379dc93bd61cbd2e7817071902890a6/uploader_homepage.png)

On the pseudonymised server you should see a project set during the installation. This is linked to a remote server which data from the project is sent to. In the example below, the project RTTQA is linked to a remote server. You will also see any additional projects that have been created for local research (see [Adding a Project for Local Research](Admin%20Adding%20a%20Project%20for%20Local%20Research)) or for sending data to other remote servers (see [Adding a Project for a Remote Server](Admin%20Adding%20a%20Project%20for%20a%20Remote%20Server)).

![image](uploads/7bb0014d30ca15f6be6175e0fb3b4e78/image.png)

# Data organisation within XNAT

Data in XNAT is stored in the *Archive*. Importing data usually comes in via a *Prearchive* to identify and prevent any conflicts before data is added to the *Archive* (see how to [Import Data into DASHER](Guide%20Importing%20Data%20into%20DASHER) for more information). 

Data is organised into a hierarchical structure within XNAT. 

**Project** -> **Subject** (patient) -> **Experiments** -> **Session** such as **Imaging session**, or other **Subject Assessments**

A *project* contains one or more  *subjects* which usually represent individual patients. *Subjects* cannot exist outside a project.  Each *subject* can have one or more *experiments*. The term *experiment* is used in the XNAT world for any event that acquires or produces data. One particular type of experiment is an *imaging session* which for instance can contains CT, MR, or PET scans. Other types of *experiments* describe assessments, non-imaging sessions, and other custom *experiments*. For more information have a look at the  [XNAT documentation](https://wiki.xnat.org/documentation/how-to-use-xnat/understanding-the-xnat-data-model).

Within this documentation we use a simplified hierarchy:

**Project** -> **Subject** -> **Session** 

# Navigating within XNAT

Once you are logged into XNAT you can navigate to the home-page by clicking on the XNAT-icon in the top left-hand corner.
<img src="uploads/d1c19bddd92eca435057d64fea1ad5b7/image.png" width="50">

## The XNAT homepage

The homepage has four main components:
* Top: The bar for general navigation, administration (if given appropriate rights), and help.
* Middle: The search area with the tabs called *Subjects*, *MR*, *PET*, and *CT* allows you to search for data within these categories. 
* Bottom left: A list of projects.
* Bottom right: A list of recent data activity.

Clicking on the Hospital project (KCL in the example) will get you to the project page.

## The Project page

The project page provides tabs which provide access to project related settings such as access control, plugin related management, and pipeline settings. Below this you will find a list of subjects included in this project. You can add extra tabs to the table (for example with MR sessions) by clicking on ‘Add Tab’. A drop-down menu with additional tables will appear. You can view the details of each subject or session by clicking on the link in the *Subject* column.

![project_page](uploads/cb0675d8cbf5230036907929b0dadb9e/project_page.png)


## The subject page

The Subject page (you will get here by clicking on a subject) lists the sessions (experiments) and demographic information related to that subject.   

![subject_page](uploads/1df17136f7cfbfd7d57e64b2dad9fb46/subject_page.png)

In this example, the patient *zsabrSPINE* has two imaging sessions  - *zzsabrSPINE* and *ZZZspine*. The session *zzsabrSPINE* has been pseudonymised twice - first for a clinical trial (label '*rttqa-test-trial_CT_TestSession1*') and second for other research by automatic hashing (label '*_RESEARCH__CT_4b664d52-dc64-432d-98b9-3bbdf88d8ab*'). An imaging session can be pseudonymised multiple times. 

## The session page

The session page gives detailed information about this session which may contain multiple items. CT images and corresponding RT-structures are listed under scans. Assessments of this session appear at the bottom. In this example you see that the RT Struct files was processed into a ROI Collection. 

![session_page](uploads/f608b27a64fc82107a7b487c081c2ac1/session_page.png)

---
**Next**
* [Importing Data into DASHER](Guide%20Importing%20Data%20into%20DASHER)
