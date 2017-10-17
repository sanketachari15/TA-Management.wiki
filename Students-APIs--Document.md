# API1 - Inserting a new student in the students table
## POST request
## URL - localhost:3000/students
### Sample request body - 
{  
  "FirstName": "Sanket2",  
  "LastName": "Aachari2",  
  "GradOrUndergrad": "Grad",  
  "SchoolYear": "2",  
  "Sem": "Fall2017",  
  "CourseMostInterestedIn": "CN123",  
  "InterestLevel": "5",  
  "Email": "sanketAachari2@ufl.edu",  
  "ResumeLink": "mnoTest"  
}
###  Sample response body - 
{  
    "__v": 0,  
    "UFID": "123456",  
    "FirstName": "Sanket2",  
    "LastName": "Aachari2",  
    "GradOrUndergrad": "Grad",  
    "SchoolYear": 2,  
    "Sem": "Fall2017",  
    "CourseMostInterestedIn": "CN123",  
    "InterestLevel": 5,  
    "Email": "sanketAachari2@ufl.edu",  
    "ResumeLink": "mnoTest",  
    "_id": "59e5475c59daa76734d5f1a8"  
}

# API2 - Getting all the students in the student table
## GET request
## URL - localhost:3000/students
### Sample response body - 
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
            "CourseMostInterestedIn": "CN123",  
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
            "CourseMostInterestedIn": "CN123",  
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
            "CourseMostInterestedIn": "CN123",  
            "InterestLevel": 5,  
            "Email": "sanketAachari2@ufl.edu",  
            "ResumeLink": "mnoTest",  
            "__v": 0  
        }  
    ]  
}  

# API3 - Getting a specific student through UFID in the student table
## GET request
## URL - localhost:3000/students/123456789011
### Sample response body - 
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
            "CourseMostInterestedIn": "CN123",  
            "InterestLevel": 2,  
            "Email": "test1Test1@ufl.edu",  
            "ResumeLink": "resumeOfTest1"  
        }  
    ]  
}  

