from  
https://stackoverflow.com/questions/11948245/markdown-to-create-pages-and-table-of-contents

# Table of Contents
0. [Format](#format)
1. [US01.01.01  RecordProblems](#us010101)
2. [US01.02.01 ViewListOfProblems](#us010201)
3. [US01.03.01 EditProblems](#us010301)
4. [US01.04.01 DeleteProblems](#us010401)
5. [US01.05.01 AddRecords](#us010501)
6. [US02.01.01 View records](#us020101)
7. [US02.02.01 Add records ](#us020201)
8. [US02.10.01 Browse photo records](#us021001)
9. [US02.07.01  add comment records](#us020701)
10. [US03.01.01 create a profile](#us030101)
11. [US03.02.01 edit contact info](#us030201)
12. [US03.03.01 retrieve and see contact info ](#us030301)
13. [US04.01.01 search for all problems](#us040101)
14. [US06.01.01 view list of patients](#us060101)
15. [US07.01.01 add patients](#us070101)
16. [US07.01.02 browse patient problems](#us070102)
17. [US07.01.03 add comment records](#us070103)
18. [US08.01.01 offlineBehaviour](#us080101)
19. [US09.01.01 attach photos](#us090101)
20. [US09.02.01 view attached photo](#us090201)
21. [US10.01.01 specify location](#us100101)
22. [US10.02.01 find location](#us100201)
23. [US10.03.01 view locations](#us100301)
24. [US11.01.01 UploadBodyLocationPhoto](#us110101)  
25. [UserSignUp](#usersignup)  
26. [UserSignIn](#usersignin) 
27. [ResetPassword](#resetpassword)
## Format
| UseCaseName |-------   |
| ------: | :------ | 
| Participating Actors | ------ |
| Goal | ------ |
| Trigger | ------ |
| Precondition | ------ |
| Postcondition | ------ |
| Basic flow | ------ |
| Exceptions | ------ |

```
| UseCaseName | ------ |  
| ------: | :------ |   
| Participating Actors | ------ |  
| Goal | ------ |  
| Trigger | ------ |  
| Precondition | ------ |  
| Postcondition | ------ |  
| Basic flow | ------ |  
| Exceptions | ------ |
```


## US01.01.01
| UseCaseName | RecordProblems |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | record Patient's problems, each denoted with a title, date started, and a brief description |
| Trigger | Patient selects 'record problem' option |
| Precondition | Patient wants to record his problem and already log in his account|
| Postcondition | On success, problems recorded in the system |
| Basic flow | 1. Patient selects 'record problem' option<br>2. System shows a dialog window for recording problem<br> 3.Patient enters title, date started and a brief description<br>4. System stores the problem information |
| Exceptions | 3. Patient enters invalid title or description<br>3.1 System displays an error and prompts patient to re-enter title or description   |  
| Qualities |1. The maximum length of the task title to be at least 30 characters<br>2. the maximum length of the task description to be at least 300 characters|
## US01.02.01
| UseCaseName |ViewListOfProblems |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | Patient views a list of my problems, with their titles, dates, and number of records |
| Trigger | Patient request for viewing for all problems |
| Precondition | Patient already log in his account |
| Postcondition | System shows a listView with all problems with titles, dates, and number of records |
| Basic flow | 1. Patient request for viewing for all problems<br>2. System shows a new page to display the list of problems |
| Exceptions | 2. No problem found<br>2.1 System displays that there is no problem |
| Qualities | |
## US01.03.01
| UseCaseName |EditProblems |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | Patient edits the details of his problem |
| Trigger | Patient selects 'edit' option |
| Precondition | Patient already logs in his account and views the list of his problems |
| Postcondition | Details of problems edited |
| Basic flow | 1.Patient selects 'edit' option near the problem in the listview<br>2. System shows a dialog window for editing<br>3. Patient enters new title and dates<br>4. System stores the updated title and dates and shows the updated list of problems page. |
| Exceptions | 3. Patient enters invalid title or description<br>3.1 System displays an error and prompts patient to re-enter title or description  |
| Qualities | 1. The maximum length of the task title to be at least 30 characters<br>2. the maximum length of the task description to be at least 300 characters|
## US01.04.01
| UseCaseName |DeleteProblems |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | Patient deletes his problem |
| Trigger | Patient selects 'delete' option |
| Precondition | Patient already logs in his account and views the list of his problems |
| Postcondition | Chosen problem deleted |
| Basic flow | 1.Patient selects 'delete' option near the problem in the listview<br>2. System prompts patient to confirm the delete request<br>3. Patient confirms the delete request<br>4. System delete information of chosen problem and shows the updated list of problems page. |
| Exceptions | 3. Patient cancels the delete request<br>3.1 System returns to the list of probems page. |
| Qualities | |
## US01.05.01
| UseCaseName | AddRecords |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | Patient add records (photos, locations, comments) to his problems |
| Trigger | Patient selects 'add record' option|
| Precondition | Patient already logs in his account and views the problem title page |
| Postcondition | Records added to problem |
| Basic flow | 1.Patient selects 'add record' option<br>2. System opens a new page to add record<br>3. Patient enters title, date, body location, location, details and comments<br>4. System stores the information and shows the updated problem title page. |
| Exceptions | |
| Qualities | |

## US02.01.01

| UseCaseName |View records|
| ------: | :------ | 
| Participating Actors | Patient (primary), Care provider (secondary)|
| Goal | View all the records for a given problem |
| Trigger | Patient or care provider choose a given problem |
| Precondition | Patient or care provider knows which problem records to view |
| Postcondition | On success, every record including its title, description, photo, etc |
| Basic flow | 1: System prompts the list of all records, including its title, description, photo, etc |
| Exception | 1: If there are no records<br>1.1: System displays empty list|

## US02.02.01

| UseCaseName | Add records |  
| ------: | :------ |   
| Participating Actors | Patient (primary) |  
| Goal | Add records to problems |  
| Trigger | Patient chooses the add_record option |  
| Precondition | Patient knows which problem to record |  
| Postcondition | On success, the record is added under the specific problem |  
| Basic flow | 1: System prompts patient to enter a title for this record<br>2: Patient submits the title<br>3: System prompts the patient to take a photo<br>4 System prompts patient to enter the comment<br>5: Patient submits the comment<br>6: System prompts the record title, timestamp, geo-location, body location, comment, photos for patient to confirm<br>7: patient confirm the information of record<br>8: System presents all the information for the record |  
| Exceptions | 3: If patient choose not to take photo<br>3.1: System skip to step 4<br>6: If patient choose not to confirm<br>6.1: Patient choose a step to return to<br>6.2: System returns to the specify step |
| Qualities | System generate the local date-time as timestamp<br>System locate the patient location as geo-location<br>System generate body location as the body part patient click before

## US02.10.01
| UseCaseName | brose photo records |  
| ------: | :------ |   
| Participating Actors | Patient |  
| Goal | photo records of a problem be browsed |  
| Trigger | Patient chooses the animate option |  
| Precondition | There are at least one photo records of a problem |  
| Postcondition | On success, slideshow is generated |  
| Basic flow | 1: System generate the slideshow of photo records |  
| Exceptions | 1: If there are no photo records<br>1.1: System displays an error |

## US02.07.01
| UseCaseName | add comment records |  
| ------: | :------ |   
| Participating Actors | Care provider |  
| Goal | Add new comment records to a problem |  
| Trigger | Care provider choose add_comment option |  
| Precondition | The care provider know which problem to comment |  
| Postcondition | On success, the comment is added at the end of this problem |  
| Basic flow | 1: System prompts care provider to enter comment<br>2: Care provider submits comment<br>3: System displays the comment at the end |  

## US03.01.01
| UseCaseName | create a profile |
| ------: | :------ | 
| Participating Actors | patient |
| Goal | Create an unique profile |
| Trigger | click create profile button |
| Precondition | user does not have a patient profile |
| Postcondition | user has his unique patient profile |
| Basic flow | 1. user click on create profile button<br>2. System assigns a unique userid to user<br>3. user enters his own contact info etc.<br>4. System validate user input<br>5. System update profile information in database<br>6. System show profile is created |
| Exceptions | 4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |
| Qualities | 2.1 minimum userid should be at least 8 characters <br> 3.1 contact information should include an email address and a phone number <br> |

## US03.02.01
| UseCaseName | edit contact info |
| ------: | :------ | 
| Participating Actors | patient |
| Goal |  patient can edit contact info |
| Trigger | click edit button |
| Precondition | user  have a patient profile |
| Postcondition | user edit his patient profile |
| Basic flow | 1. user click on edit profile button in my profile<br>2. user edits his own contact info etc.<br>4. System validate user input<br>5. System update profile information in database<br>6. System show profile is edited |
| Exceptions | 1.1 user do not have a profile <br> 1.2 System displays an error<br>  4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |

## US03.03.01 
| UseCaseName | retrieve and see contact info |
| ------: | :------ | 
| Participating Actors | patient, care provider |
| Goal |  retrieve and see its corresponding contact information |
| Trigger | click username button |
| Precondition | user have a patient profile |
| Postcondition | user retrieve and see its corresponding contact information  |
| Basic flow | 1. user click on username button<br>2. user retrieve and see its corresponding contact information |
| Exceptions | 2.1 user do not have a profile <br> 2.2 System displays an error

## US04.01.01
| UseCaseName | search for all problems |
| ------: | :------ | 
| Participating Actors | patient , care provider |
| Goal | search for all problems or records by keyword |
| Trigger | click search button |
| Precondition | user type a keyword |
| Postcondition | user get problems or records about keyword |
| Basic flow | 1. user type a keyword <br>2. user click on search button <br>3. useruser get problems or records about keyword |
| Exceptions | 2.1 user input is invalid<br>2.2 System displays an error<br>2.3 System returns to step1 |
| Qualites | 3.1 user can search record by particular Geo-location <br> 3.2 user can search record by particular body-location. |

## US06.01.01
| UseCaseName | view list of patients |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal | view a list of patients he is assigned to. |
| Trigger | click patients button |
| Precondition | user assigned patients |
| Postcondition | user get a list of his patient |
| Basic flow | 1. user click patient button<br>2. System pops list window<br>3. user view the patient assigned to him  |
| Exceptions | 1.1 no patient assign to him <br>1.2 System displays an error<br>1.3 System returns to step3 |

## US07.01.01
| UseCaseName | add patients |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal | add patients that he is assigned to |
| Trigger | click add button |
| Precondition | user  have patient assigned to him |
| Postcondition | user add patients that he is assigned to |
| Basic flow | 1. user click on add button<br>2. System pops patient window<br>3. user choose patient to add.<br>4. System validate user input<br>5. System update patient list in database<br>6. System show patient is added |
| Exceptions | 3.1 no patient assigned to user <br> 3.2 System displays an error<br> 3.3 System returns to step1| 
## US07.01.02
| UseCaseName | browse patient problems |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal |  browse his patients problems |
| Trigger | click patient name |
| Precondition | user have a patient |
| Postcondition | user browse his patients problems |
| Basic flow | 1. user click on patient name <br>2. System pops a problems list window<br>3. user browse his patients problems. |
| Exceptions | 2.1 no problems that user has <br> 2.2 System displays an error<br> 2.3 System returns to step1 | 
## US07.01.03
| UseCaseName | add comment records |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal | add comment records to my patients' problems |
| Trigger | click add comment button |
| Precondition | patients have a problem |
| Postcondition | user makes comment on his patients |
| Basic flow | 1. user click on add comment button <br>2. System pops a add comment window<br>3. user enter comment to add.<br>4. System validate user input<br>5. System update comment in database<br>6. System show comment is added | |
| Exceptions | 1.1 no problems that user has <br> 1.2 System displays an error<br> 1.3 System returns to step1 | 
## US08.01.01
| UseCaseName | offlineBehaviour |
| ------: | :------ | 
| Participating Actors | patient |
| Goal | add problems and edit records while off the network |
| Trigger | click add button |
| Precondition | user has a problems |
| Postcondition | user added a problem |
| Basic flow | 1. user click on add button<br>2. System pops add window<br>3. user enters problems to add.<br>4. System validate user input<br>5. System store data in local<br>6. After connect to internet, System update data in database<br> 7. System show problem is created |
| Exceptions | 4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |

## US09.01.01
| UseCaseName | attach photos |  
| ------: | :------ |   
| Participating Actors | Patient |  
| Goal | attach one or more photographs |  
| Trigger | Patient choose to take photo |  
| Precondition | Patient is adding a new record |  
| Postcondition | The photographs attached to the record |  
| Basic flow | 1: System prompts camera for patient to take photo<br>2: Patient confirm the photo taken<br>3: System prompts Patient to take another photo<br>4: System attach photographs to record |  
| Exceptions | 2: If patient not confirm the photo taken<br>2.1: System return to step 1<br>3: If patient choose to take another photo<br>3.1: System return to step 1<br>4: If no photographs obtain<br>4.1: Patient choose to exit or system return to step 1|
| Qualities | System takes maximum 10 photographs for a single record<br>Every photographs must be under 65536 bytes in size

## US09.02.01
| UseCaseName | view attached photo |  
| ------: | :------ |   
| Participating Actors | Patient, Care provider |  
| Goal | View attached photograph for a record |  
| Trigger | Patient or care provider choose specific record |  
| Precondition | The record contains at least one photograph |  
| Postcondition | The photographs attached to record are being viewed |  
| Basic flow | 1: System prompts the photographs of record |  
| Exceptions | 1: If there are no photographs<br>1.1: System displays an error |

## US10.01.01
| UseCaseName | SpecifyLocation |
| ------: | :------ | 
| Participating Actors | Patient (Primary) |
| Goal | Specify a geo location of record on map |
| Trigger | Patient select location option |
| Precondition | Geo location of records connected to map |
| Postcondition | On success, geo location of the record will change on the map |
| Basic flow | 1. System prompts patient to enter a geo location<br>2. Patient submits geo location<br>3. System specify a location on the map |
| Exceptions | 3: If there are no matching geo location<br>3.1: System displays an error<br>3.2: System returns to step 1 |

## US10.02.01
| UseCaseName | FindLocation |
| ------: | :------ | 
| Participating Actors | Patient (Primary), Provider (Secondary) |
| Goal | Specify a geo location of record on map |
| Trigger | Patient select search option |
| Precondition | Geo location of records connected to map |
| Postcondition | On success, geo location of the record will display on the map |
| Basic flow | 1. System prompts patient to enter title of the record<br>2. Patient submits title<br>3. System specify a location on the map |
| Exceptions | 3: If there are no matching title<br>3.1: System displays an error<br>3.2: System returns to step 1 |

## US10.03.01
| UseCaseName | ViewLocations |
| ------: | :------ | 
| Participating Actors | Patient (Primary), Care provider (Secondary) |
| Goal | Demonstrate a map of all records for a patient |
| Trigger | Patient or Care provider choose view_map |
| Precondition | view_map is connected to a map |
| Postcondition | On success, every record specified on the map with location |
| Basic flow | 1. Patient or care provider choose view_map<br>2. System prompts map |
| Exceptions | 2: If there are no map connect<br>2.1: System displays an error<br>2.2: System exit|
## US11.01.01
| UseCaseName | UploadBodyLocationPhoto |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | Patient uploads at least front and back body-location photos |
| Trigger | Patient clicks '+' button |
| Precondition | Patient already log in his account and in body location page|
| Postcondition | System stores photos uploaded  |
| Basic flow | 1. Patient clicks '+' button<br>2. System shows a new page for uploading photos<br> 3.Patient choose photos to upload<br>4. System stores photos |
| Exceptions |   |  
| Qualities | 1.Body locations are effectively a reference to a body-location photo and a point location on the photo<br>2. At least 2 body location pictures<br>3. It should be a clear indicator of a point on a body-location picture  |  
## UserSignUp
| UseCaseName | Sign up |
| ------: | :------ | 
| Participating Actors | User |
| Goal | Sign up an account |
| Trigger | User selects 'Sign up' option|
| Precondition | App started |
| Postcondition | Account created and system save the info.  |
| Basic flow | 1. User selects sign up option<br>2. System displays a new page for user to fill in basic info.<br>3. User enters basic info.<br>4. System stores the info |
| Exceptions | 3. User enters invalid inputs<br>3.1 System prompts users to re-enter the info |  
| Qualities | User name at least 8 characters | 
## UserSignIn
| UseCaseName | Sign in |
| ------: | :------ | 
| Participating Actors | User |
| Goal | Sign in |
| Trigger | User selects 'Sign in' option|
| Precondition | User has an account |
| Postcondition | Sign in account and go to main page  |
| Basic flow | 1. User enters username and password<br>2. System displays main page for user |
| Exceptions | 1. User enters invalid username or password<br>3.1 System prompts users to re-enter |  
| Qualities | username at least 8 characters| 
## ResetPassword
| UseCaseName | reset password |
| ------: | :------ | 
| Participating Actors | User |
| Goal | reset password |
| Trigger | User selects 'reset password' option|
| Precondition | User has an account |
| Postcondition | password reset, System stores new password info for user  |
| Basic flow | 1. User enters old password, new password and conform the new password<br>2. System stores the new password |
| Exceptions | 1. User enters wrong old password<br>3.1 System prompts users to re-enter |  
| Qualities | | 