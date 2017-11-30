# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found

# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| UFID                               | Unique String                                          |     Yes  |
| FullName                           | String                                                 |     Yes  |
| Email                              | String                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| Courses                            | Array of Strings                                       |     Yes  |
| Course - name                      | Number                                                 |     Yes  |
| Course - announcements             | Array of Strings                                       |     No   |
| Course - Messages                  | Array of Strings                                       |     No   |
| Course - Files                     | Array of Strings (Links)                               |     No   |

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |

# API1 - Inserting new student home resources including announcements, messages, files for individual students.
## POST request
## VERSION v1.0
## URL - localhost:3000/api/studenthome
### Request Information
***
### Sample request body -
```json 
{
    "FullName":"John Johansson",
    "Sem":"Fall2017",
    "Email":"johnjohansson@ufl.edu",
    "Courses":[
      {
        "name":"COP5615: Distributed Operating Systems",
        "announcements":[
           "Professor has requested a meeting",
           "Professor is not taking office hours this week",
           "Grades are now released for assignment 2"
         ],
        "messages":[
           {
             "from":"Professor X",
             "message":"Please send me the list of students whose presentations are due friday."
           },
           {
             "from":"Student 1",
             "message":"Can i please get an extention on assignment 3?"
           },
           {
             "from":"Student 2",
             "message":"I need to request a meeting with you during TA hours tommorow."
           }
         ]
      }
   ]
}
```
###  Sample response body - 
```json
{
  "__v": 0,
  "FullName": "John Johansson",
  "Sem": "Fall2017",
  "Email": "johnjohansson@ufl.edu",
  "_id": "5a1f80db4c13cd2d10523e75",
  "Courses": [
        {
            "name": "COP5615: Distributed Operating Systems",
            "files": [],
            "messages": [
                {
                    "from": "Professor X",
                    "message": "Please send me the list of students whose presentations are due friday."
                },
                {
                    "from": "Student 1",
                    "message": "Can i please get an extention on assignment 3?"
                },
                {
                    "from": "Student 2",
                    "message": "I need to request a meeting with you during TA hours tommorow."
                }
            ],
            "announcements": [
                "Professor has requested a meeting",
                "Professor is not taking office hours this week",
                "Grades are now released for assignment 2"
            ]
        }
    ]
}
```
# API2 - Getting student home resources including announcements, messages, files for a student.
## GET request
## VERSION v1.0
## URL - localhost:3000/api/studenthome
### Sample response body - 
```json
{
   "_id":"5a1f80db4c13cd2d10523e75",
   "FullName":"John Johansson",
   "Sem":"Fall2017",
   "Email":"johnjohansson@ufl.edu",
   "__v":0,
   "Courses":[
      {
         "name":"COP5615: Distributed Operating Systems",
         "files":[

         ],
         "messages":[
            {
               "from":"Professor X",
               "message":"Please send me the list of students whose presentations are due friday."
            },
            {
               "from":"Student 1",
               "message":"Can i please get an extention on assignment 3?"
            },
            {
               "from":"Student 2",
               "message":"I need to request a meeting with you during TA hours tommorow."
            }
         ],
         "announcements":[
            "Professor has requested a meeting",
            "Professor is not taking office hours this week",
            "Grades are now released for assignment 2"
         ]
      }
   ]
}
```