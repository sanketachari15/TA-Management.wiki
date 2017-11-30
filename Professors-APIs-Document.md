# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found

# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| FirstName                          | String                                                 |     Yes  |
| LastName                           | String                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| Email                              | String                                                 |     Yes  |
| WebsiteLink                        | String                                                 |     Yes  |
| TeachingCourses                    | Array of Strings                                       |     Yes  |

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |

# API1 - Inserting a new professor into the professor table
## POST Request
## VERSION v1.0
## URL - localhost:3000/api/professors
### Sample request body
```json
{  
  "FirstName": "Alper",  
  "LastName": "Ungor",  
  "Sem": "Fall2017",  
  "Email": "alperUngor@ufl.edu",  
  "WebsiteLink": "ungorTest",  
  "TeachingCourses": ["AOA", "Aproximation Algo"]  
}  
```
### Sample response body
```json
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
```
# API2 - Getting all the professors from the professors table
## Get Request
## VERSION v1.0
## URL - localhost:3000/api/professors
### Sample response body
```json
{  
    "professors": [  
        {  
            "_id": "59e53e2fd42715f931f08610",  
            "FirstName": "TestProf1",  
            "LastName": "TestProf1",  
            "Sem": "Fall2017",  
            "Email": "TestProf1TestProf1@ufl.edu",  
            "WebsiteLink": "xyzTestProf1",  
            "TeachingCourses": [  
                "TestSub11",  
                "TestSub12"  
            ]  
        },  
        {  
            "_id": "59e53e2fd42715f931f08611",  
            "FirstName": "TestProf2",  
            "LastName": "TestProf2",  
            "Sem": "Fall2017",  
            "Email": "TestProf2TestProf2@ufl.edu",  
            "WebsiteLink": "xyzTestProf2",  
            "TeachingCourses": [  
                "TestSub21",  
                "TestSub22"  
            ]  
        },  
        {  
            "_id": "59e54add59daa76734d5f1a9",  
            "FirstName": "Alper",  
            "LastName": "Ungor",  
            "Sem": "Fall2017",  
            "Email": "alperUngor@ufl.edu",  
            "WebsiteLink": "ungorTest",  
            "__v": 0,  
            "TeachingCourses": [    
                "AOA",  
                "Aproximation Algo"   
            ]  
        }  
    ]  
}  
```
# API3 - Getting a specific professor through professor email from the professors table
## Get Request
## VERSION v1.0
## URL - localhost:3000/api/professors/TestProf1TestProf1@ufl.edu
### Sample response body
```json
{  
    "professor": [  
        {  
            "_id": "59e53e2fd42715f931f08610",  
            "FirstName": "TestProf1",  
            "LastName": "TestProf1",  
            "Sem": "Fall2017",  
            "Email": "TestProf1TestProf1@ufl.edu",  
            "WebsiteLink": "xyzTestProf1",  
            "TeachingCourses": [  
                "TestSub11",  
                "TestSub12"  
            ]  
        }  
    ]  
}  
```