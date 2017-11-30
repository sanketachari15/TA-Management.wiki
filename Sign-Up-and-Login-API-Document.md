# Status Codes used in the APIs
### 200 - OK
### 400 - Bad Request

# Request Params used in the APIs
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| Email                              | String, Unique, Valid Email                            |     Yes  |
| Password                           | String                                                 |     Yes  |

# Some extra response params 
| Param                              | Meaning                                         
| ---------------------------------- | -------------------------------------- |
| x-auth                             | Authorization Token generated          |
| _id                                | MongoDb generated id for each document |


# API1 - Signing up for TAManagement System
## POST request
## VERSION v1.0
## URL - localhost:3000/api/users

### Sample request body - 
```json
{
     "Email":"nikitasaxena08@gmail.com",
     "Password":"abc"
}
```
###  Sample response body - 
```json
{
    "_id": "5a1f8c3d40a5864526dff4c7",
    "Email": "nikitasaxena08@gmail.com"
}
```
###  Sample response header - 
```authorization token
x-auth →eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1YTFmOGMzZDQwYTU4NjQ1MjZkZmY0YzciLCJhY2Nlc3MiOiJhdXRoIiwiaWF0IjoxNTEyMDE2OTU4fQ.HqRseIvkNOVy0JtwZYc4ynTZLv3MYSTK2xXYRD2RTSI
```
# API2 - Log in into TA Management System
## POST request
## VERSION v1.0
## URL - localhost:3000/api/users/login
### Sample request body - 
```json
{
     "Email":"nikitasaxena08@gmail.com",
     "Password":"abc"
}
```
###  Sample response body - 
```json
{
    "_id": "5a1f8c3d40a5864526dff4c7",
    "Email": "nikitasaxena08@gmail.com"
}
```