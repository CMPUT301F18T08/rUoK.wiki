## US 02.01.01

| UseCaseName |US 02.01.01|
| ------: | :------ | 
| Participating Actors | Patient (primary), Care provider (secondary)|
| Goal | View all the records for a given problem |
| Trigger | Patient or care provider choose a given problem |
| Precondition | Patient or care provider knows which problem records to view |
| Postcondition | On success, every record including its title, description, photo, etc |
| Basic flow | 1: System prompts the list of all records, including its title, description, photo, etc |
| Exception | 1: If there are no records<br>1.1: System displays empty list|

## US 02.02.01

| UseCaseName | US 02.02.01 |  
| ------: | :------ |   
| Participating Actors | Patient (primary) |  
| Goal | Add records to problems |  
| Trigger | Patient chooses the add_record option |  
| Precondition | Patient knows which problem to record |  
| Postcondition | On success, the record is added under the specific problem |  
| Basic flow | 1: System prompts patient to enter a title for this record<br>2: Patient submits the title<br>3: System prompts the patient to take a photo<br>4: Patient take a photo<br>5: System prompts patient to confirm the photo taken<br>6: System prompts patient to enter the comment<br>5: Patient submits the comment<br>7: System prompts the record title, timestamp, geo-location, body location, comment, photos for patient to confirm<br>8: patient confirm the information of record<br>9: System presents all the information for the record |  
| Exceptions | 7: If patient choose not to confirm<br>7.1: Patient choose a step to return to<br>7.2: System returns to the specify step |
| Qualities | System generate the local date-time as timestamp<br>System locate the patient location as geo-location<br>System generate body location as the body part patient click before