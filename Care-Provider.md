from  
https://stackoverflow.com/questions/11948245/markdown-to-create-pages-and-table-of-contents

# Table of Contents
0. [Format](#format)
1. [UseCase1](#usecase1)
2. [UseCase2](#usecase2)
3. [UseCase3](#usecase3)
4. [UseCase4](#usecase4)
5. [UseCase5](#usecase5)
6. [UseCase6](#usecase6)
7. [UseCase7](#usecase7)
8. [UseCase8](#usecase8)
9. [UseCase9](#usecase9)
10. [UseCase10](#usecase10)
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

## UseCase1
| UseCaseName | US 07.01.01 |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal | add patients that he is assigned to |
| Trigger | click add button |
| Precondition | user  have patient assigned to him |
| Postcondition | user add patients that he is assigned to |
| Basic flow | 1. user click on add button<br>2. System pops patient window<br>3. user choose patient to add.<br>4. System validate user input<br>5. System update patient list in database<br>6. System show patient is added |
| Exceptions | 3.1 no patient assigned to user <br> 3.2 System displays an error<br> 3.3 System returns to step1| 
## UseCase2
| UseCaseName | US 07.01.02 |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal |  browse his patients problems |
| Trigger | click patient name |
| Precondition | user have a patient |
| Postcondition | user browse his patients problems |
| Basic flow | 1. user click on patient name <br>2. System pops a problems list window<br>3. user browse his patients problems. |
| Exceptions | 2.1 no problems that user has <br> 2.2 System displays an error<br> 2.3 System returns to step1 | 
## UseCase3
| UseCaseName | US 07.01.03 |
| ------: | :------ | 
| Participating Actors | care provider |
| Goal | add comment records to my patients' problems |
| Trigger | click add comment button |
| Precondition | patients have a problem |
| Postcondition | user makes comment on his patients |
| Basic flow | 1. user click on add comment button <br>2. System pops a add comment window<br>3. user enter comment to add.<br>4. System validate user input<br>5. System update comment in database<br>6. System show comment is added | |
| Exceptions | 1.1 no problems that user has <br> 1.2 System displays an error<br> 1.3 System returns to step1 | 
## UseCase4
## UseCase5
## UseCase6
## UseCase7
## UseCase8
## UseCase9
## UseCase10