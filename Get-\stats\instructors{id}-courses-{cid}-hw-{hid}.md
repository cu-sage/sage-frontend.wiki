###Description
Get the instructor information by the given instructor id
###Route
Get /stats/instructors/{id}/courses/{cid}/hw/{hid}
###Response Code
200, on Success
403, on Unauthorized
###Response on Success
```
  "data": [
    {
       "name": … ,
       "id": … , 
       "score": … 
    }, …
  ],
  "average": … 
}
```
###Response on Others
```
{
    status: "failed",
    message: "Not authorized."
}
```
