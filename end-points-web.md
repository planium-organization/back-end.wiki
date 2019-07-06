/api/supervisor/...

## entity: card
```
{
  "id": "guid"
  "course": {
     "title" : "",
     "color": "#123512"
   },
  "duration": "timespan",
  "startTime": "date"
  "dueDate": "date"
  "description": "desc",
  "done": false,
  "expired": false, # due date < today
  "editable": false, # done or expired
  "supervisorCreated": true
}
```
* get all cards in specific day range (inclusive): array of 7 arrays (one for each day)
`GET card/2019-12-02/7`
* create new card
`POST card/`
```
{
  "courseId": "guid". 
  "duration": "timespan",
  "description": "desc",
  "dueDate": "date",
  "studentId" "guid"
}
```
* edit card
`PUT card/studentId/cardId/`
```
{
   "courseId": "guid",
  "duration": "timespan",
  "description": "desc",
}
```
* delete card
`DELETE card/studentId/cardId`

## entity: course
```
{
  "id": "guid",
  "title": "string",
  "color": "#413312"
}
```
* get all courses
`GET /courses`

* get all courses of a student:
`GET /course/student/studentId`

* edit course
`PUT course/id`
```
{
  "title": "string",
  "color": "#413312"
}
```



## entity: comment
```
{
  "id": "guid"
  "date": "Date",
  "creationTime": "Date",
  "text": "some text",
  "studentId": "guid"
}
```
* get all comments of a day with pagination:
`GET comment/2019-12-02/page (0 based)/count`

* create comment
`POST comment/`
```
{
  "date": "Date",
  "text": "some text",
  "studentId": "guid",
}
```
## entity: channelPost
```
{
  "id": "guid"
  "creationTime": "Date",
  "text": "some text",
  "image": "text"
  "classId": "guid"
}
```
* get all channelPosts of a class with pagination:
`GET channelPost/classId/page (0 based)/count`

* create channelPost
`POST channelPost/`
```
{
  "image": "text",
  "text": "some text",
  "classId": "guid",
}
```
* delete channelPost
`DELETE channelPost/id`

## entity: schoolClass
```
{
  "id": "guid",
  "name": "text",
  "schoolName": "text",
  "token": "text"
}
```
* get all schoolClasses of the logged in supervisor:
`GET schoolClass/`

* create class
`POST schoolClass/`
```
{
  "name": "text",
  "schoolName": "text",
}
```
* delete schoolClass
`DELETE schoolClass/id`

## entity: course
```
{
  "id": "guid",
  "title": "text",
  "color": "text",
  "studentId": "guid"
}
```
## entity: student
```
{
  "id": "guid",
  "name": "text",
  "schoolName": "text",
  "major": "text",
  "courseList": ["course"{}]
}
```
* get all students in a specific class of the logged in supervisor:
## !!! needs attention

## Register
```
{
   "email": "string",
   "password": "string",
   "role": "supervisor"
}
```
`POST /api/shared/account/register`

## Login
```
{
    "email": "string",
    "password": "string"
}
```
`POST /api/shared/account/login`
* test: `GET /api/shared/user/name`

## Logout
`POST /api/shared/account/logout`

