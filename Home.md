
## User - Login User
This endpoint for login user, user can login using username and password valid

### Flow API
![Login](https://i.ibb.co/XSCKTGY/login.png)

### Host

|Environment	|Link|
|-----------|-----------|
| Development | localhost:8080 |
| Staging | https://staging-api.example.com/ |
| Production | https://api.example.com/ |

### Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|User Login|POST|`/api/user/login`| this endpoint for get token and use each endpoint

### Authorization
this endpoint no auth because for get token. 

### CUrl
````
curl --location --request GET 'localhost:8081/api/user/login'
````

### Request 
````
{
	"email":"email_1@gmail.com",
	"password" : "password"
}
````

### Response

#### code 200
````
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": {
        "message": "Login is Success",
        "status": "valid",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJlbWFpbCI6ImVtYWlsXzFAZ21haWwuY29tIiwidGltZV9leHAiOiIyMDIwLTAxLTI4VDIxOjU4OjE4LjQ1NDY4NiswNzowMCJ9.5oq86lryMSxRpmjBswApGR5XIzWtyCyRg8if7XLr-z4"
    }
}
````

#### code 400
````
{
    "status": "failed",
    "message": "username and password invalid",
    "code": 400
}
````

#### code 500
````
{
    "status": "failed",
    "message": "internal server error",
    "code": 500
}
````