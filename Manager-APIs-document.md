# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found

# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| FirstName                          | String                                                 |     Yes  |
| LastName                           | String                                                 |     Yes  |
| Email                              | String                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| Announcements                      | Array of Strings                                       |     No   |
| Messages                           | Array of Messages                                      |     No   |
| Files                              | Array of Strings                                       |     No   |

## Request Params for Messages
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| From                               | String                                                 |     No   |
| To                                 | String                                                 |     No   |
| Message                            | String                                                 |     No   |


# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |

# API1 - Insert new entry into Manager table
## POST Request
## VERSION v1.0
## URL - localhost:3000/api/manager
### Sample request body
    {
        "FirstName": "FirstNameManager1",
        "LastName": "LastNameManger1",
        "Email": "m1@ufl.edu",
        "Sem": "Fall2017",
        "announcements": ["TA1 has released the grades for exam1", "TA2 is not taking office hours this week", "TA1 has is working on the evaluation of assignment 2"],
        "messages": [
            {
            "from": "Manager X",
            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
            },
            {
            "from": "Prof1",
            "message": "Can you please provide the list of students?"
            },
            {
            "from": "Prof2",
            "message": "I have added TAs to my subject"
            },
            {
            "to": "Prof3",
            "message": "How many TAs do you want?"
            }
        ]
    }

### Sample response body
    {
        "__v": 0,
        "FirstName": "FirstNameManager1",
        "LastName": "LastNameManger1",
        "Email": "m1@ufl.edu",
        "Sem": "Fall2017",
        "_id": "5a1e00cc348ccb11c63bc183",
        "files": [],
        "messages": [
            {
                "from": "Manager X",
                "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
            },
            {
                "from": "Prof1",
                "message": "Can you please provide the list of students?"
            },
            {
                "from": "Prof2",
                "message": "I have added TAs to my subject"
            },
            {
                "to": "Prof3",
                "message": "How many TAs do you want?"
            }
        ],
        "announcements": [
            "TA1 has released the grades for exam1",
            "TA2 is not taking office hours this week",
            "TA1 has is working on the evaluation of assignment 2"
        ]
    }

# API2 - Get all entries from manager table
## GET Request
## VERSION v1.0
## URL - localhost:3000/api/manager
### Sample response body
    [
        {
            "_id": "5a14bd58a30a3db50756dce0",
            "__v": 0,
            "FirstName": "Alice",
            "LastName": "Scott",
            "Sem": "Fall2017",
            "Email": "ad@ufl.edu",
            "files": [],
            "messages": [
                {
                    "from": "Manager X",
                    "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                },
                {
                    "from": "Prof1",
                    "message": "Can you please provide the list of students?"
                },
                {
                    "from": "Prof2",
                    "message": "I have added TAs to my subject"
                },
                {
                    "to": "Prof3",
                    "message": "How many TAs do you want?"
                }
            ],
            "announcements": [
                "TA1 has released the grades for exam1",
                "TA2 is not taking office hours this week",
                "TA1 has is working on the evaluation of assignment 2"
            ]
        },
        {
            "_id": "5a1e00cc348ccb11c63bc183",
            "FirstName": "FirstNameManager1",
            "LastName": "LastNameManger1",
            "Email": "m1@ufl.edu",
            "Sem": "Fall2017",
            "__v": 0,
            "files": [],
            "messages": [
                {
                    "from": "Manager X",
                    "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                },
                {
                    "from": "Prof1",
                    "message": "Can you please provide the list of students?"
                },
                {
                    "from": "Prof2",
                    "message": "I have added TAs to my subject"
                },
                {
                    "to": "Prof3",
                    "message": "How many TAs do you want?"
                }
            ],
            "announcements": [
                "TA1 has released the grades for exam1",
                "TA2 is not taking office hours this week",
                "TA1 has is working on the evaluation of assignment 2"
            ]
        }
    ]  

# API3 - Get manager by email
## GET Request
## VERSION v1.0
## URL - localhost:3000/api/tas/as@ufl.edu
### Sample response body
    [
        {
            "_id": "5a14bd58a30a3db50756dce0",
            "__v": 0,
            "FirstName": "Alice",
            "LastName": "Scott",
            "Sem": "Fall2017",
            "Email": "as@ufl.edu",
            "files": [],
            "messages": [
                {
                    "from": "Manager X",
                    "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                },
                {
                    "from": "Prof1",
                    "message": "Can you please provide the list of students?"
                },
                {
                    "from": "Prof2",
                    "message": "I have added TAs to my subject"
                },
                {
                    "to": "Prof3",
                    "message": "How many TAs do you want?"
                }
            ],
            "announcements": [
                "TA1 has released the grades for exam1",
                "TA2 is not taking office hours this week",
                "TA1 has is working on the evaluation of assignment 2"
            ]
        }
    ] 