# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found

# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| Code                               | Unique String                                          |     Yes  |
| Name                               | String                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| Department                         | String                                                 |     Yes  |
| CourseCredits                      | Number                                                 |     Yes  |
| ProfessorFullName                  | String                                                 |     Yes  |
| ProfessorEmail                     | String                                                 |     Yes  |
| CourseScheduleLink                 | String                                                 |     Yes  |
| CourseSyllabusLink                 | String                                                 |     Yes  |
| MaxStudents                        | Number                                                 |     Yes  |
| TAs                                | Array of Strings of UFIDs                              |     Yes  |

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |

# API1 - Inserting new course into the Courses table
## POST Request
## VERSION v1.0
## URL - localhost:3000/api/courses
### Sample request body
```json
{  
  "Code": "CN124",  
  "Name": "DOS",  
  "Sem": "Fall2017",  
  "Department": "CSE",  
  "CourseCredits": 3,  
  "ProfessorFullName": "Alin Dobra",  
  "ProfessorEmail": "alinDobra@ufl.edu",  
  "CourseScheduleLink": "courseScheduleTest",  
  "CourseSyllabusLink": "courseSyllabusTest",  
  "MaxStudents": 50,  
  "TAs": ["17162351"]  
}
```
### Sample response body
```json
{  
    "__v": 0,  
    "Code": "CN124",  
    "Name": "DOS",  
    "Sem": "Fall2017",  
    "Department": "CSE",  
    "CourseCredits": 3,  
    "ProfessorFullName": "Alin Dobra",  
    "ProfessorEmail": "alinDobra@ufl.edu",  
    "CourseScheduleLink": "courseScheduleTest",  
    "CourseSyllabusLink": "courseSyllabusTest",  
    "MaxStudents": 50,  
    "_id": "59e54caf59daa76734d5f1aa",  
    "TAs": [  
        "17162351"  
    ]  
}  
```
# API2 - Getting all the courses from the Courses table
## GET Request
## VERSION v1.0
## URL - localhost:3000/api/courses
### Sample response body
```json
{  
    "courses": [  
        {  
            "_id": "59e53e2fd42715f931f0860e",  
            "Code": "Test1",  
            "Name": "TestCourse1",  
            "Sem": "Fall2017",  
            "Department": "CSE",  
            "CourseCredits": 3,  
            "ProfessorFullName": "TestProf1",  
            "ProfessorEmail": "TestProf1TestProf1@ufl.edu",  
            "CourseScheduleLink": "courseScheduleTest1",  
            "CourseSyllabusLink": "courseSyllabusTest1",  
            "MaxStudents": 50,  
            "TAs": [  
                "17162351"  
            ]  
        },  
        {  
            "_id": "59e53e2fd42715f931f0860f",  
            "Code": "Test2",  
            "Name": "TestCourse2",  
            "Sem": "Fall2017",  
            "Department": "CSE",  
            "CourseCredits": 3,  
            "ProfessorFullName": "TestProf2",  
            "ProfessorEmail": "TestProf2TestProf2@ufl.edu",  
            "CourseScheduleLink": "courseScheduleTest2",  
            "CourseSyllabusLink": "courseSyllabusTest2",  
            "MaxStudents": 50,  
            "TAs": [  
                "17162351"  
            ]  
        },  
        {  
            "_id": "59e54caf59daa76734d5f1aa",  
            "Code": "CN124",  
            "Name": "DOS",  
            "Sem": "Fall2017",  
            "Department": "CSE",  
            "CourseCredits": 3,  
            "ProfessorFullName": "Alin Dobra",  
            "ProfessorEmail": "alinDobra@ufl.edu",  
            "CourseScheduleLink": "courseScheduleTest",  
            "CourseSyllabusLink": "courseSyllabusTest",  
            "MaxStudents": 50,  
            "__v": 0,  
            "TAs": [  
                "17162351"  
            ]  
        }  
    ]  
}  
```
# API3 - Getting a specific course through course code from the Courses table
## GET Request
## VERSION v1.0
## URL - localhost:3000/api/courses/Test1
### Sample response body
```json
{  
    "course": [  
        {  
            "_id": "59e53e2fd42715f931f0860e",  
            "Code": "Test1",  
            "Name": "TestCourse1",  
            "Sem": "Fall2017",  
            "Department": "CSE",  
            "CourseCredits": 3,  
            "ProfessorFullName": "TestProf1",  
            "ProfessorEmail": "TestProf1TestProf1@ufl.edu",  
            "CourseScheduleLink": "courseScheduleTest1",  
            "CourseSyllabusLink": "courseSyllabusTest1",  
            "MaxStudents": 50,  
            "TAs": [  
                "17162351"  
            ]  
        }  
    ]  
}  
```
# API4 - Deleting a specific course through course code from the Courses table
## DELETE Request
## VERSION v1.0
## URL - localhost:3000/api/courses/Test1
### Sample response body
```
{  
    "course": [  
        {  
            "_id": "59e53e2fd42715f931f0860e",  
            "Code": "Test1",  
            "Name": "TestCourse1",  
            "Sem": "Fall2017",  
            "Department": "CSE",  
            "CourseCredits": 3,  
            "ProfessorFullName": "TestProf1",  
            "ProfessorEmail": "TestProf1TestProf1@ufl.edu",  
            "CourseScheduleLink": "courseScheduleTest1",  
            "CourseSyllabusLink": "courseSyllabusTest1",  
            "MaxStudents": 50,  
            "TAs": [  
                "17162351"  
            ]  
        }  
    ]  
}  
```
# API4 - Updating a specific course through course code from the Courses table
## PATCH Request
## VERSION v1.0
## URL - localhost:3000/api/courses/Test1
### Sample request body
```json
{  
    "ProfessorFullName": "TestProf3",  
    "MaxStudents": 100  
}  
```
### Sample response body
```json
{  
    "course": [  
        {  
            "_id": "59e53e2fd42715f931f0860e",  
            "Code": "Test1",  
            "Name": "TestCourse1",  
            "Sem": "Fall2017",  
            "Department": "CSE",  
            "CourseCredits": 3,  
            "ProfessorFullName": "TestProf1",  
            "ProfessorEmail": "TestProf1TestProf1@ufl.edu",  
            "CourseScheduleLink": "courseScheduleTest1",  
            "CourseSyllabusLink": "courseSyllabusTest1",  
            "MaxStudents": 50,  
            "TAs": [  
                "17162351"  
            ]  
        }  
    ]  
}  
```