### HTTP EndPoints

Get the instructor information by the given instructor id:

[GET /stats/instructors/{id}](https://github.com/cu-sage/sage-frontend/wiki/GET-%5Cstats%5Cinstructors%5C%7Bid%7D)

***

Get the instructor information by the given instructor id:

[GET /stats/instructors/{id}/courses/{cid}/hw/{hid}](https://github.com/cu-sage/sage-frontend/wiki/GET-%5Cstats%5Cinstructors%5C%7Bid%7D%5Ccourses%5C%7Bcid%7D%5Chw%5C%7Bhid%7D)

***

Get the student information with the given student id:

[GET /stats/students/{id}](https://github.com/cu-sage/sage-frontend/wiki/GET-%5Cstats%5Cstudents%5C%7Bid%7D)

***

Check the user’s email and password: 

[POST /auth/login](https://github.com/cu-sage/sage-frontend/wiki/POST-%5Cauth%5Clogin)

***

Register the user’s email, password, username and role as student or instructor:

[POST /auth/reg](https://github.com/cu-sage/sage-frontend/wiki/POST-%5Cauth%5Creg)

***

Upload student avatar to the S3 bucket on AWS:

[POST /upload](https://github.com/cu-sage/sage-frontend/wiki/POST-%5Cupload)

***

Upload video to the S3 bucket on AWS:

[POST /uploadVideo](https://github.com/cu-sage/sage-frontend/wiki/POST-%5CuploadVideo)

### Path
####Student Dashboard
The student overview page can be access by the path:
```
http://localhost:3000/student/#/overview/{sid}
```

The student tasks page can be access by the path:
```
http://localhost:3000/student/#/tasks/{sid}
```

The student account page can be accessed by the path:
```
http://localhost:3000/student/#/account/{sid}
```

####Instructor Dashboard
The instructor overview page can be access by the path:
```
http://localhost:3000/instructor/#/overview/{id}
```

The instructor upload video page can be access by the path:
```
http://localhost:3000/instructor/#/uploadVideo/{id}
```
