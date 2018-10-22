from  
https://stackoverflow.com/questions/11948245/markdown-to-create-pages-and-table-of-contents

# Table of Contents
0. [Format](#format)
1. [US01.01.01](#us010101)
2. [US01.02.01](#us010201)
3. [US01.03.01](#us010301)
4. [US01.04.01](#us010401)
5. [US01.05.01](#us010501)
6. [US02.01.01](#us020101)
7. [US02.02.01](#us020201)
8. [US02.10.01](#us021001)
9. [US02.07.01](#us020701)
10. [US09.01.01](#us090101)
11. [US09.02.01](#us090201)
12. [US11.01.01](#us110101)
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

## US02.01.01

| UseCaseName |US 02.01.01|
| ------: | :------ | 
| Participating Actors | Patient (primary), Care provider (secondary)|
| Goal | View all the records for a given problem |
| Trigger | Patient or care provider choose a given problem |
| Precondition | Patient or care provider knows which problem records to view |
| Postcondition | On success, every record including its title, description, photo, etc |
| Basic flow | 1: System prompts the list of all records, including its title, description, photo, etc |
| Exception | 1: If there are no records<br>1.1: System displays empty list|

## US02.02.01

| UseCaseName | US 02.02.01 |  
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
| UseCaseName | US 02.10.01 |  
| ------: | :------ |   
| Participating Actors | Patient |  
| Goal | photo records of a problem be browsed |  
| Trigger | Patient chooses the animate option |  
| Precondition | There are at least one photo records of a problem |  
| Postcondition | On success, slideshow is generated |  
| Basic flow | 1: System generate the slideshow of photo records |  
| Exceptions | 1: If there are no photo records<br>1.1: System displays an error |

## US02.07.01
| UseCaseName | us 02.07.01 |  
| ------: | :------ |   
| Participating Actors | Care provider |  
| Goal | Add new comment records to a problem |  
| Trigger | Care provider choose add_comment option |  
| Precondition | The care provider know which problem to comment |  
| Postcondition | On success, the comment is added at the end of this problem |  
| Basic flow | 1: System prompts care provider to enter comment<br>2: Care provider submits comment<br>3: System displays the comment at the end |  

## US09.01.01
| UseCaseName | US 09.01.01 |  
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
| UseCaseName | US 09.02.01 |  
| ------: | :------ |   
| Participating Actors | Patient, Care provider |  
| Goal | View attached photograph for a record |  
| Trigger | Patient or care provider choose specific record |  
| Precondition | The record contains at least one photograph |  
| Postcondition | The photographs attached to record are being viewed |  
| Basic flow | 1: System prompts the photographs of record |  
| Exceptions | 1: If there are no photographs<br>1.1: System displays an error |


## US11.01.01
| UseCaseName | UploadBodyLocationPhoto |
| ------: | :------ | 
| Participating Actors | Patients |
| Goal | Patient uploads at least front and back body-location photos |
| Trigger | Patient selects 'add body-location photo' option|
| Precondition | Patient already log in his account|
| Postcondition | System stores photos uploaded  |
| Basic flow | 1. Patient selects 'add body-location photo' option<br>2. System shows a new page for uploading photos<br> 3.Patient choose photos to upload<br>4. System stores photos |
| Exceptions |   |  
| Qualities | 1.Body locations are effectively a reference to a body-location photo and a point location on the photo<br>2. At least 2 body location pictures<br>3. It should be a clear indicator of a point on a body-location picture  |