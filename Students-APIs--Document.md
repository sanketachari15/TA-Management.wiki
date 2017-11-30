# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found

# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| UFID                               | Unique String                                          |     Yes  |
| FirstName                          | String                                                 |     Yes  |
| LastName                           | String                                                 |     Yes  |
| GradOrUndergrad                    | Grad & UnderGrad                                       |     Yes  |
| SchoolYear                         | Number                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| CourseMostInterestedIn             | Array of Strings                                       |     Yes  |
| InterestLevel                      | Number                                                 |     Yes  |
| Email                              | String                                                 |     Yes  |
| ResumeLink                         | String                                                 |     Yes  |
| GPA                                | Number                                                 |     Yes  |

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |


# API1 - Inserting a new student in the students table
## POST request
## VERSION v1.0
## URL - localhost:3000/api/students

### Sample request body - 
```json
{  
  "UFID": "123456789011",
  "FirstName": "John",
  "LastName": "Johansson",
  "GradOrUndergrad": "Undergrad",
  "SchoolYear": 2,
  "Sem": "Fall2017",
  "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],
  "InterestLevel": 2,
  "Email": "johnjohansson@ufl.edu",
  "ResumeLink": "https://vadimdez.github.io/ng2-pdf-viewer/pdf-test.pdf",
  "GPA": 3.66 
}
```
###  Sample response body - 
```json
{  
    "__v": 0,  
    "UFID": "123456789011",
    "FirstName": "John",
    "LastName": "Johansson",
    "GradOrUndergrad": "Undergrad",
    "SchoolYear": 2,
    "Sem": "Fall2017",
    "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],
    "InterestLevel": 2,
    "Email": "johnjohansson@ufl.edu",
    "ResumeLink": "https://vadimdez.github.io/ng2-pdf-viewer/pdf-test.pdf",
    "GPA": 3.66, 
    "_id": "59e5475c59daa76734d5f1a8"  
}
```
# API2 - Getting all the students in the student table
## GET request
## VERSION v1.0
## URL - localhost:3000/api/students
### Sample response body - 
```json
{  
    "students": [  
        {  
            "_id": "59e53e2fd42715f931f08612",  
            "UFID": "123456789011",  
            "FirstName": "Test1",  
            "LastName": "Test1",  
            "GradOrUndergrad": "Undergrad",  
            "SchoolYear": 2,  
            "Sem": "Fall2017",  
            "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],  
            "InterestLevel": 2,  
            "Email": "test1Test1@ufl.edu",  
            "ResumeLink": "resumeOfTest1"  
        },  
        {  
            "_id": "59e53e2fd42715f931f08613",  
            "UFID": "123456789012",  
            "FirstName": "Test2",  
            "LastName": "Test2",  
            "GradOrUndergrad": "Undergrad",  
            "SchoolYear": 2,  
            "Sem": "Fall2017",  
            "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],  
            "InterestLevel": 3,  
            "Email": "test2Test2@ufl.edu",  
            "ResumeLink": "resumeOfTest2"  
        },  
        {  
            "_id": "59e5475c59daa76734d5f1a8",  
            "UFID": "123456",  
            "FirstName": "Sanket2",  
            "LastName": "Aachari2",  
            "GradOrUndergrad": "Grad",  
            "SchoolYear": 2,  
            "Sem": "Fall2017",  
            "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],  
            "InterestLevel": 5,  
            "Email": "sanketAachari2@ufl.edu",  
            "ResumeLink": "mnoTest",  
            "__v": 0  
        }  
    ]  
}  
```
# API3 - Getting a specific student through UFID in the student table
## GET request
## VERSION v1.0
## URL - localhost:3000/api/students/123456789011
### Sample response body - 
```json
{  
    "student": [  
        {  
            "_id": "59e53e2fd42715f931f08612",  
            "UFID": "123456789011",  
            "FirstName": "Test1",  
            "LastName": "Test1",  
            "GradOrUndergrad": "Undergrad",  
            "SchoolYear": 2,  
            "Sem": "Fall2017",  
            "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],  
            "InterestLevel": 2,  
            "Email": "test1Test1@ufl.edu",  
            "ResumeLink": "resumeOfTest1"  
        }  
    ]  
}  
```
# API4 - Deleting a specific student through UFID in the student table
## DELETE request
## VERSION v1.0
## URL - localhost:3000/api/students/123456789011
### Sample response body - 
```json
{  
    "student": {  
        "_id": "5a01dfc14a26730fb6eefbaf",  
        "__v": 0,  
        "UFID": "123456789011",  
        "FirstName": "John",  
        "LastName": "Johansson",  
        "GradOrUndergrad": "Undergrad",  
        "SchoolYear": 2,  
        "Sem": "Fall2017",  
        "InterestLevel": 2,  
        "Email": "johnjohansson@ufl.edu",  
        "ResumeLink": "resumeOfTest1",  
        "GPA": 3.66,  
        "CourseMostInterestedIn": [  
            "COP5615: Distributed Operating Systems",  
            "CEN5035: Software Engineering"  
        ]  
    }  
}  
```
# API5 - Updating a specific student through UFID in the student table
## PATCH request
## VERSION v1.0
## URL - localhost:3000/api/students/123456789011
### Sample request body -
```json
{ "InterestLevel": 5 }
```
### Sample response body - 
```json
{  
    "student": {  
        "_id": "5a012efddfbf7cd906986e5b",  
        "UFID": "123456789011",  
        "FirstName": "John",  
        "LastName": "Johansson",  
        "GradOrUndergrad": "Undergrad",  
        "SchoolYear": 2,  
        "Sem": "Fall2017",  
        "InterestLevel": 5,  
        "Email": "johnjohansson@ufl.edu",  
        "ResumeLink": "resumeOfTest1",  
        "GPA": 3.66,  
        "CourseMostInterestedIn": [  
            "COP5615: Distributed Operating Systems",  
            "CEN5035: Software Engineering"  
        ]  
    }  
}  
```