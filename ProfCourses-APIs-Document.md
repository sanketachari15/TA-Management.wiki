# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request
### 404 - Resource Not Found
# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| FullName                           | String                                                 |     Yes  |
| Email                              | String                                                 |     Yes  |
| Sem                                | Fall, Spring, Summer followed by year                  |     Yes  |
| Courses                            | Array of Courses                                       |     Yes  |

## Request Params for Courses
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| Name                               | String                                                 |     Yes  |
| Seats                              | Number                                                 |     Yes  |
| Announcements                      | Array of Strings                                       |     No   |
| Messages                           | Array of messages                                      |     No   |
| Files                              | Array of Strings                                       |     No   |

## Request Params for Messages
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| From                               | String                                                 |     No   |
| To                                 | String                                                 |     No   |
| Message                            | String                                                 |     No   

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| __v                                | Express generated                      |
| _id                                | MongoDb generated id for each document |

# API1 - Inserting a new entry into the profcourses table
## POST Request
## VERSION v1.0
## URL - localhost:3000/api/profcourses
### Sample request body
    {
        "FullName": "Ye Xia",
        "Sem": "Fall2017",
        "Email": "yx@ufl.edu",
        "Courses": [
            {
                "name": "CNT5106: Computer Networks",
                "seats": "80",
                "messages": [
                    {
                        "from": "Manager X",
                        "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                    },
                    {
                        "from": "TA2",
                        "message": "Professor can you please provide the details for Grade policy for this subject ?"
                    },
                    {
                        "from": "TA1",
                        "message": "Please have a look into the list of students who want to retake the exam 2"
                    }
                ],
                "announcements": [
                    "TA1 has released the grades for exam1",
                    "TA2 is not taking office hours this week",
                    "TA1 has is working on the evaluation of assignment 2"
                ]
            },
            {
                "name": "CIS6903: Data Center Management",
                "seats": "80",
                "messages": [
                    {
                        "from": "Manager X",
                        "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                    },
                    {
                        "from": "TA2",
                        "message": "Professor can you please provide the details for Grade policy for this subject ?"
                    },
                    {
                        "from": "TA1",
                        "message": "Please have a look into the list of students who want to retake the exam 2"
                    }
                ],
                "announcements": [
                    "TA1 has released the grades for exam1",
                    "TA2 is not taking office hours this week",
                    "TA1 has is working on the evaluation of assignment 2"
                ]
            }
        ]
    }
### Sample response body
    {
        "__v": 0,
        "FullName": "Ye Xia",
        "Sem": "Fall2017",
        "Email": "yx@ufl.edu",
        "_id": "5a1df8a7b7898c1083e87bde",
        "Courses": [
            {
                "name": "CNT5106: Computer Networks",
                "seats": 80,
                "files": [],
                "messages": [
                    {
                        "from": "Manager X",
                        "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                    },
                    {
                        "from": "TA2",
                        "message": "Professor can you please provide the details for Grade policy for this subject ?"
                    },
                    {
                        "from": "TA1",
                        "message": "Please have a look into the list of students who want to retake the exam 2"
                    }
                ],
                "announcements": [
                    "TA1 has released the grades for exam1",
                    "TA2 is not taking office hours this week",
                    "TA1 has is working on the evaluation of assignment 2"
                ]
            },
            {
                "name": "CIS6903: Data Center Management",
                "seats": 80,
                "files": [],
                "messages": [
                    {
                        "from": "Manager X",
                        "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                    },
                    {
                        "from": "TA2",
                        "message": "Professor can you please provide the details for Grade policy for this subject ?"
                    },
                    {
                        "from": "TA1",
                        "message": "Please have a look into the list of students who want to retake the exam 2"
                    }
                ],
                "announcements": [
                    "TA1 has released the grades for exam1",
                    "TA2 is not taking office hours this week",
                    "TA1 has is working on the evaluation of assignment 2"
                ]
            }
        ]
    }  

# API2 - Getting all the entries from the profcourses table
## Get Request
## VERSION v1.0
## URL - localhost:3000/api/profcourses
### Sample response body
    [
        {
            "_id": "5a14bd58a30a3db50756dce1",
            "__v": 0,
            "FullName": "Alin Dobra",
            "Sem": "Fall2017",
            "Email": "ad@ufl.edu",
            "Courses": [
                {
                    "name": "COP5615: Distributed Operating Systems",
                    "seats": 120,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                },
                {
                    "name": "CEN5035: Software Engineering",
                    "seats": 60,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                },
                {
                    "name": "CIS6930: Database Implementation",
                    "seats": 80,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                }
            ]
        },
        {
            "_id": "5a14bd58a30a3db50756dce2",
            "__v": 0,
            "FullName": "Beverly Sanders",
            "Sem": "Fall2017",
            "Email": "bs@ufl.edu",
            "Courses": [
                {
                    "name": "COP5556: Programming Language Principles",
                    "seats": 120,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                },
                {
                    "name": "CIS6930: Concurrent Programming",
                    "seats": 60,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                }
            ]
        },
        {
            "_id": "5a1df8a7b7898c1083e87bde",
            "FullName": "Ye Xia",
            "Sem": "Fall2017",
            "Email": "yx@ufl.edu",
            "__v": 0,
            "Courses": [
                {
                    "name": "CNT5106: Computer Networks",
                    "seats": 80,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                },
                {
                    "name": "CIS6903: Data Center Management",
                    "seats": 80,
                    "files": [],
                    "messages": [
                        {
                            "from": "Manager X",
                            "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                        },
                        {
                            "from": "TA2",
                            "message": "Professor can you please provide the details for Grade policy for this subject ?"
                        },
                        {
                            "from": "TA1",
                            "message": "Please have a look into the list of students who want to retake the exam 2"
                        }
                    ],
                    "announcements": [
                        "TA1 has released the grades for exam1",
                        "TA2 is not taking office hours this week",
                        "TA1 has is working on the evaluation of assignment 2"
                    ]
                }
            ]
        }
    ]


# API3 - Delete a specific entry through professor's email from the profcourses table
## Delete Request
## VERSION v1.0
## URL - localhost:3000/profcourses/yx@ufl.edu
### Sample response body
    {
        "_id": "5a1df8a7b7898c1083e87bde",
        "FullName": "Ye Xia",
        "Sem": "Fall2017",
        "Email": "yx@ufl.edu",
        "__v": 0,
        "Courses": [
            {
                "name": "CNT5106: Computer Networks",
                "seats": 80,
                "files": [],
                "messages": [
                    {
                        "from": "Manager X",
                        "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                    },
                    {
                        "from": "TA2",
                        "message": "Professor can you please provide the details for Grade policy for this subject ?"
                    },
                    {
                        "from": "TA1",
                        "message": "Please have a look into the list of students who want to retake the exam 2"
                    }
                ],
                "announcements": [
                    "TA1 has released the grades for exam1",
                    "TA2 is not taking office hours this week",
                    "TA1 has is working on the evaluation of assignment 2"
                ]
            },
            {
                "name": "CIS6903: Data Center Management",
                "seats": 80,
                "files": [],
                "messages": [
                    {
                        "from": "Manager X",
                        "message": "Please send the list of TAs. I would have to assign TAs till tomorrow"
                    },
                    {
                        "from": "TA2",
                        "message": "Professor can you please provide the details for Grade policy for this subject ?"
                    },
                    {
                        "from": "TA1",
                        "message": "Please have a look into the list of students who want to retake the exam 2"
                    }
                ],
                "announcements": [
                    "TA1 has released the grades for exam1",
                    "TA2 is not taking office hours this week",
                    "TA1 has is working on the evaluation of assignment 2"
                ]
            }
        ]
    }
