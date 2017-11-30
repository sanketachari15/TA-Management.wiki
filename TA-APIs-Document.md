# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found
# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| UFID                               | String                                                 |     Yes  |
| FirstName                         | String                                                 |     Yes  |
| LastName                           | String                                                 |     Yes  |
| GradOrUndergrad                    | Undergrad or Grad                                      |     Yes  |
| SchoolYear                         | Number                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| TAofCourse                         | String                                                 |     Yes  |
| isTA                               | Boolean                                                |     Yes  |
| Resume Link                        | String                                                 |     Yes  |
| CourseMostInterestedIn             | Array of Strings                                       |     Yes  |
| InterestLevel                      | Number                                                 |     Yes  |
| Email                              | String                                                 |     Yes  |
| GPA                                | Number                                                 |     Yes  |

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |

# API1 - Getting all entries from TA table
## GET Request
## VERSION v1.0
## URL - localhost:3000/api/tas
### Sample response body
    [
        {
            "_id": "5a14bd58a30a3db50756dcf2",
            "__v": 0,
            "UFID": "123456789011",
            "FirstName": "John",
            "LastName": "Johansson",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 2,
            "Email": "johnjohansson@ufl.edu",
            "ResumeLink": "testResumeLink",
            "GPA": 3.66,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CEN5035: Software Engineering"
            ],
            "isTA": true,
            "TAofCourse": "COP5615: Distributed Operating Systems"
        },
        {
            "_id": "5a14bd58a30a3db50756dcf3",
            "__v": 0,
            "UFID": "123456789012",
            "FirstName": "Jane",
            "LastName": "Zukerberg Johansson",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 3,
            "Email": "jzj@ufl.edu",
            "ResumeLink": "resumeOfTest2",
            "GPA": 3.75,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CIS6930: Database Implementation"
            ],
            "isTA": true,
            "TAofCourse": "COP5615: Distributed Operating Systems"
        },
        {
            "_id": "5a14bd58a30a3db50756dcf4",
            "__v": 0,
            "UFID": "123456789013",
            "FirstName": "Nicolaus",
            "LastName": "Copernicus",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 3,
            "Email": "nc@ufl.edu",
            "ResumeLink": "resumeOfTest3",
            "GPA": 3.5,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CIS6930: Database Implementation"
            ],
            "isTA": true,
            "TAofCourse": "COP5615: Distributed Operating Systems"
        },
        {
            "_id": "5a14bd58a30a3db50756dcf5",
            "__v": 0,
            "UFID": "123456789019",
            "FirstName": "Patricia",
            "LastName": "S. Goldman-Rakic",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 5,
            "Email": "psgr@ufl.edu",
            "ResumeLink": "resumeOfTest9",
            "GPA": 3.67,
            "CourseMostInterestedIn": [
                "CEN5035: Software Engineering"
            ],
            "isTA": true,
            "TAofCourse": "CEN5035: Software Engineering"
        },
        {
            "_id": "5a14bd58a30a3db50756dcf6",
            "__v": 0,
            "UFID": "123456789022",
            "FirstName": "Rita",
            "LastName": "Levi-Montalcini",
            "GradOrUndergrad": "grad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 5,
            "Email": "rlm@ufl.edu",
            "ResumeLink": "resumeOfTest12",
            "GPA": 3.75,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CEN5035: Software Engineering",
                "CIS6930: Database Implementation"
            ],
            "isTA": true,
            "TAofCourse": "CIS6930: Database Implementation"
        }
    ]

# API2 - Get all entries from TA table for specific course
## GET Request
## VERSION v1.0
## URL - localhost:3000/api/tas/COP5615: Distributed Operating Systems
### Sample response body
    [
        {
            "_id": "5a14bd58a30a3db50756dcf2",
            "__v": 0,
            "UFID": "123456789011",
            "FirstName": "John",
            "LastName": "Johansson",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 2,
            "Email": "johnjohansson@ufl.edu",
            "ResumeLink": "testResumeLink",
            "GPA": 3.66,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CEN5035: Software Engineering"
            ],
            "isTA": true,
            "TAofCourse": "COP5615: Distributed Operating Systems"
        },
        {
            "_id": "5a14bd58a30a3db50756dcf3",
            "__v": 0,
            "UFID": "123456789012",
            "FirstName": "Jane",
            "LastName": "Zukerberg Johansson",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 3,
            "Email": "jzj@ufl.edu",
            "ResumeLink": "resumeOfTest2",
            "GPA": 3.75,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CIS6930: Database Implementation"
            ],
            "isTA": true,
            "TAofCourse": "COP5615: Distributed Operating Systems"
        },
        {
            "_id": "5a14bd58a30a3db50756dcf4",
            "__v": 0,
            "UFID": "123456789013",
            "FirstName": "Nicolaus",
            "LastName": "Copernicus",
            "GradOrUndergrad": "Undergrad",
            "SchoolYear": 2,
            "Sem": "Fall2017",
            "InterestLevel": 3,
            "Email": "nc@ufl.edu",
            "ResumeLink": "resumeOfTest3",
            "GPA": 3.5,
            "CourseMostInterestedIn": [
                "COP5615: Distributed Operating Systems",
                "CIS6930: Database Implementation"
            ],
            "isTA": true,
            "TAofCourse": "COP5615: Distributed Operating Systems"
        }
    ]

# API3 - Delete specific TA from TA table
## Delete Request
## VERSION v1.0
## URL - localhost:3000/api/tas/123456789011
### Sample response body
    {
        "_id": "5a14bd58a30a3db50756dcf2",
        "__v": 0,
        "UFID": "123456789011",
        "FirstName": "John",
        "LastName": "Johansson",
        "GradOrUndergrad": "Undergrad",
        "SchoolYear": 2,
        "Sem": "Fall2017",
        "InterestLevel": 2,
        "Email": "johnjohansson@ufl.edu",
        "ResumeLink": "testResumeLink",
        "GPA": 3.66,
        "CourseMostInterestedIn": [
            "COP5615: Distributed Operating Systems",
            "CEN5035: Software Engineering"
        ],
        "isTA": true,
        "TAofCourse": "COP5615: Distributed Operating Systems"
    }

# API3 - Inserting new TA specific TA from TA table
## POST Request
## VERSION v1.0
## URL - localhost:3000/api/tas
### Sample request body
    {
        "UFID": "123456789034",
        "FirstName": "Pablo",
        "LastName": "Escobar",
        "GradOrUndergrad": "Undergrad",
        "SchoolYear": "2",
        "Sem": "Fall2017",
        "TAofCourse": "COP5615: Distributed Operating Systems",
        "isTA": "false",
        "CourseMostInterestedIn": ["COP5615: Distributed Operating Systems", "CEN5035: Software Engineering"],
        "InterestLevel": "2",
        "Email": "pbebr@ufl.edu",
        "ResumeLink": "testResumeLink",
        "GPA": "3.66"
    }

### Sample response body
    {
        "__v": 0,
        "UFID": "123456789034",
        "FirstName": "Pablo",
        "LastName": "Escobar",
        "GradOrUndergrad": "Undergrad",
        "SchoolYear": 2,
        "Sem": "Fall2017",
        "InterestLevel": 2,
        "Email": "pbebr@ufl.edu",
        "ResumeLink": "testResumeLink",
        "GPA": 3.66,
        "_id": "5a1dffd0348ccb11c63bc182",
        "CourseMostInterestedIn": [
            "COP5615: Distributed Operating Systems",
            "CEN5035: Software Engineering"
        ],
        "isTA": false,
        "TAofCourse": "COP5615: Distributed Operating Systems"
    }