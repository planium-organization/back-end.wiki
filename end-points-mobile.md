/api/student/...
## entity: card
```
{
  "id": "guid",
  "course": {
     "title" : "",
     "color": "#123512"
   },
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
`GET cards/2019-12-02/3`

* edit (done) card
`PUT cards/id`
```
{
  "course": {
     "title" : "",
     "color": "#123512"
   },
  "duration": "123", # minute
  "startTime": "Date", # nullable
  "dueDate": "Date",
  "description": "desc",
  "done": true,
}
```

* create card
`POST cards/`
```
{
  "course": {
     "title" : "",
     "color": "#123512"
   },
  "duration": "123", # minute
  "startTime": "Date", # nullable
  "dueDate": "Date",
  "description": "desc",
}
```



## entity: course
* `/api/courses/<id>?startDate=2019-09-23`
```
{
  "color": "#123456",
  "title": "Physics",
  "totalTime": 123,
  "totalGoal": 123
}
```
* giving all courses in specific day range:
`/api/courses?startDate=2019-12-02`
* date: first day



## entity: comment
* `/api/comments/<id>`
```
{
  "createDate": "Date",
  "onDay": "Date",
  "supervisor": {},
  "isSeen": false,
  "text": "some text"
}
```

* giving all comments in specific day range:
`/api/comments?date=2019-12-02&range=3`


## entity: post
* `/api/posts/<id>`
```
{
  "createDate": "Date",
  "supervisor": {},
  "classId": int
  "content": {
    "image": "url",
    "text": "some text"
  }
}
```
* giving all posts in paginated foramt:
`/api/posts?page=1&perPage=10`


## entity: student
* `/api/student/<id>`
```
{
  "supervisor": {},
  "image": "url",
  "fullName": "Amir Ehsandar",
  "schoolName": "Allame",
  "email": "ehsan@folan",
  "major": "Riazi",
  "supervisorCode": "gesgeheghaehbaet"
}
```