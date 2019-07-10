/api/student/...
## entity: card
```
{
  "id": "guid",
  "course": {  },
  "duration": "123", # minute
  "startTime": "Date", # nullable
  "dueDate": "Date",
  "description": "desc",
  "done": false,
  "expired": false,
  "editable": false,
  "supervisorCreated": true
}
```
* get all cards in specific day range (inclusive):
`GET card/2019-12-02/3`

* edit (done) card
`PUT card/id`
```
{
  "courseId": "guid",
  "duration": "123", # minute
  "startTime": "Date", # nullable
  "dueDate": "Date",
  "description": "desc",
  "done": true,
}
```

* create card
`POST card/`
```
{
  "courseId": "Guid",
  "duration": "123", # minute
  "startTime": "Date", # nullable
  "dueDate": "Date",
  "description": "desc",
}
```
* delete card
`DELETE card/id`

## entity: course
```
{
  "id": "guid",
  "title": "string",
  "color": "#413312"
}
```
* get all courses:
`GET course/`

* create course
`POST course/`
```
{
  "title": "string",
  "color": "#413312"
}
```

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
  "id": "guid",
  "date": "Date",
  "creationTime": "Date",
  "text": "some text",
}
```
* get all comments of a day with pagination:
`GET comment/2019-12-02/page(0 based)/count`

## entity: AnalysisData
```
[
  {"course": {
    "color": "#fff",
    "title": "biology"
  },
  "totalTime": "123",
  "totalDoneTime": "123"},...
]
```
* get all analysis data within a range
`GET analysis/date/range`

## entity: channelPost
```
{
  "id": "guid"
  "creationTime": "Date",
  "text": "some text",
  "image": "text"
}
```
* get all channelPosts of class with pagination:
`GET channelPost/page (0 based)/count`

## entity: schoolClass
```
{
  "id": "guid",
  "name": "text",
  "schoolName": "text",
  "token": "text",
  "supervisorName": "string"
}
```
* get schoolClass data
`GET schoolClass/`

* join class
`POST schoolClass/join`
```
{
  "token": "125512"
}
```

### no leave class was mentioned for student
* leave class
`DELETE schoolClass/`


## Register
```
{
   "email": "string",
   "password": "string",
   "role": "student",
   "userName": "string",
   "firstName": "string",
   "lastName": "string",
   "image": "byte[]"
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








