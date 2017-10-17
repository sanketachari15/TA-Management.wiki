# API1 - Inserting a new professor into the professor table
## POST Request
## URL - localhost:3000/professors
### Sample request body
{  
  "FirstName": "Alper",  
  "LastName": "Ungor",  
  "Sem": "Fall2017",  
  "Email": "alperUngor@ufl.edu",  
  "WebsiteLink": "ungorTest",  
  "TeachingCourses": ["AOA", "Aproximation Algo"]  
}  
### Sample response body
{  
    "__v": 0,  
    "FirstName": "Alper",  
    "LastName": "Ungor",  
    "Sem": "Fall2017",  
    "Email": "alperUngor@ufl.edu",  
    "WebsiteLink": "ungorTest",  
    "_id": "59e54add59daa76734d5f1a9",  
    "TeachingCourses": [  
        "AOA",  
        "Aproximation Algo"  
    ]  
}  