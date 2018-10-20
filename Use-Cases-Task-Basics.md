1. [US 01.01.01](#US01.01.01)
## US 01.01.01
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