from  
https://stackoverflow.com/questions/11948245/markdown-to-create-pages-and-table-of-contents

# Table of Contents
0. [Format](#format)
1. [US01.01.01](#us010101)
2. [US01.02.01](#us010201)
3. [US01.03.01](#us010301)
4. [US01.04.01](#us010401)
5. [US01.05.01](#us010501)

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
| Trigger | Todo |
| Precondition | Patient already log in his account |
| Postcondition | System shows a listView with all problems with titles, dates, and number of records |
| Basic flow | Todo |
| Exceptions | ------ |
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


## UseCase1
| UseCaseName | US 03.01.01 |
| ------: | :------ | 
| Participating Actors | patient |
| Goal | Create an unique profile |
| Trigger | click create profile button |
| Precondition | user does not have a patient profile |
| Postcondition | user has his unique patient profile |
| Basic flow | 1. user click on create profile button<br>2. System assigns a unique userid to user<br>3. user enters his own contact info etc.<br>4. System validate user input<br>5. System update profile information in database<br>6. System show profile is created |
| Exceptions | 4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |
| Qualities | 2.1 minimum userid should be at least 8 characters <br> 3.1 contact information should include an email address and a phone number <br> |

## UseCase2
| UseCaseName | US 03.03.01 |
| ------: | :------ | 
| Participating Actors | patient |
| Goal |  patient can edit contact info |
| Trigger | click edit button |
| Precondition | user  have a patient profile |
| Postcondition | user edit his patient profile |
| Basic flow | 1. user click on edit profile button in my profile<br>2. user edits his own contact info etc.<br>4. System validate user input<br>5. System update profile information in database<br>6. System show profile is edited |
| Exceptions | 1.1 user do not have a profile <br> 1.2 System displays an error<br>  4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |
## UseCase3
| UseCaseName | US 03.01.01 |
| ------: | :------ | 
| Participating Actors | patient, care provider |
| Goal |  retrieve and see its corresponding contact information |
| Trigger | click username button |
| Precondition | user have a patient profile |
| Postcondition | user retrieve and see its corresponding contact information  |
| Basic flow | 1. user click on username button<br>2. user retrieve and see its corresponding contact information |
| Exceptions | 2.1 user do not have a profile <br> 2.2 System displays an error
