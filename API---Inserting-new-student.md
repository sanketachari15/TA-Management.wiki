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



