###Description
Check the user’s email and password
###Route
POST /auth/login
###Request Body
```
{
    "email": " … ",
    "password":  "… "
}
```
###Response Code
200, on Success
400, on Bad Request
###Response on Success
```
{
      "token": "… ",
      "user": {
           "_id": "…",
           "email": "…",
           "fullname": "…",
           "role": "…",
           "__v": 0
      }
}
```
###Response on 400
```
{
      "message": {
            "password": "The password is not correct."
       }
}
```
###Response on Others
```
{
      "message": {
              "email": "This user does not exist."
       }
}
```