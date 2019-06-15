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


## entity: card
* `/api/cards/<id>`
```
{
  "id": "guid"
  "course": {},
  "duration": "timespan",
  "startTime": "date"
  "dueDate": "date"
  "description": "desc",
  "done": false,
  "expired": false,
  "editable": false,
  "supervisorCreated": true
}
```
* get all cards in specific day range (inclusive):
`GET /api/cards/2019-12-02/7`
* create new card
`POST /api/cards/`
```
{
  "course": {},
  "duration": "timespan",
  "startTime": "date"
  "description": "desc",
  "dueDate": "date",
  "studentId" "guid"
}
```
* edit card
`PUT /api/cards/studentId/cardId/`
```
{
  "course": {},
  "duration": "timespan",
  "startTime": "date"
  "description": "desc",
}
```
* delete card
`DELETE /api/cards/studentId/cardId`

## entity: comment
* `/api/comments/<id>`
```
{
  "createDate": "Date",
  "isSeen": false,
  "text": "some text"
}
```

* giving all comments in specific day range:
`/api/comments?date=2019-12-02&range=7`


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
  "ID":"76764",
  "image": "url",
  "fullName": "Amir Ehsandar",
  "schoolName": "Allame",
  "major": "Riazi",
}
```

## entity: Class
* `/api/Class/<id>`
```
{
  "ID": "726378",
  "Name": "4 e Tajrobi",
}
```