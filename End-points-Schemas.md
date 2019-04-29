# Welcome to the back-end echemas wiki!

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
  "course": {},
  "duration": "123",
  "startTime": "Date",
  "date": "Date",
  "description": "desc",
  "type": "todo|burned|expired|backward",
  "isDone": false,
  "isExpired": false,
  "isEditable": false,
  "supervisorCreated": true
}
```
* giving all cards in specific day range:
`/api/cards?date=2019-12-02&range=3`
* date: first day inclusive
* range: length inclusive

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
* date: first day inclusive
* range: length inclusive


## entity: post
* `/api/posts/<id>`
```
{
  "createDate": "Date",
  "supervisor": {},
  "content": {
    "image": "url",
    "text": "some text"
  }
}
```
* giving all posts in paginated foramt:
`/api/posts?page=1&perPage=10`


## entity: profile
* `/api/profiles/<id>`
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