1. [US02.01.01](#us020101)
2. [US02.02.01](#us020201)
3. [US02.10.01](#us021001)
4. [US02.07.01](#us020701)
4. [US09.01.01](#us090101)
4. [US09.02.01](#us090201)

## US02.01.01

| UseCaseName |US02.01.01|
| ------: | :------ | 
| Participating Actors | Patient (primary), Care provider (secondary)|
| Goal | View all the records for a given problem |
| Trigger | Patient or care provider choose a given problem |
| Precondition | Patient or care provider knows which problem records to view |
| Postcondition | On success, every record including its title, description, photo, etc |
| Basic flow | 1: System prompts the list of all records, including its title, description, photo, etc |
| Exception | 1: If there are no records<br>1.1: System displays empty list|

## US02.02.01

| UseCaseName | US02.02.01 |  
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
| UseCaseName | US02.10.01 |  
| ------: | :------ |   
| Participating Actors | Patient |  
| Goal | photo records of a problem be browsed |  
| Trigger | Patient chooses the animate option |  
| Precondition | There are at least one photo records of a problem |  
| Postcondition | On success, slideshow is generated |  
| Basic flow | 1: System generate the slideshow of photo records |  
| Exceptions | 1: If there are no photo records<br>1.1: System displays an error |

## US02.07.01
| UseCaseName | US02.07.01 |  
| ------: | :------ |   
| Participating Actors | Care provider |  
| Goal | Add new comment records to a problem |  
| Trigger | Care provider choose add_comment option |  
| Precondition | The care provider know which problem to comment |  
| Postcondition | On success, the comment is added at the end of this problem |  
| Basic flow | 1: System prompts care provider to enter comment<br>2: Care provider submits comment<br>3: System displays the comment at the end |  

## US09.01.01
| UseCaseName | US09.01.01 |  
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
| UseCaseName | US09.02.01 |  
| ------: | :------ |   
| Participating Actors | Patient, Care provider |  
| Goal | View attached photograph for a record |  
| Trigger | Patient or care provider choose specific record |  
| Precondition | The record contains at least one photograph |  
| Postcondition | The photographs attached to record are being viewed |  
| Basic flow | 1: System prompts the photographs of record |  
| Exceptions | 1: If there are no photographs<br>1.1: System displays an error |