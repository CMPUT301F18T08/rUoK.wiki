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
| Participating Actors | patient, care provider |
| Goal |  retrieve and see its corresponding contact information |
| Trigger | click username button |
| Precondition | user  have a patient profile |
| Postcondition | user edit his patient profile |
| Basic flow | 1. user click on edit profile button<br>2. user edits his own contact info etc.<br>4. System validate user input<br>5. System update profile information in database<br>6. System show profile is edited |
| Exceptions | 1.1 user do not have a profile <br> 1.2 System displays an error<br>  4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |
## UseCase3
| UseCaseName | US 03.01.01 |
| ------: | :------ | 
| Participating Actors | patient |
| Goal |  contact information  include an email address and a phone number |
| Trigger | click create profile button |
| Precondition | user does not have a patient profile |
| Postcondition | user has his unique patient profile  contact information to include an email address and a phone number|
| Basic flow | 1. user click on create profile button<br>2. System assigns a unique userid to user<br>3. user enters his own contact info and email address.<br>4. System validate user input<br>5. System update profile information in database<br>6. System show profile is created |
| Exceptions | 4.1 user input is invalid<br>4.2 System displays an error<br>4.3 System returns to step3 |
## UseCase4
## UseCase5
## UseCase6
## UseCase7
## UseCase8
## UseCase9
## UseCase10