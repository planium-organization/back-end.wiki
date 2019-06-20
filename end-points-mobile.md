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
`GET card/2019-12-02/3`

* edit (done) card
`PUT card/id`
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
`POST card/`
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
* delete card
`DELETE card/id`

## entity: comment
```
{
  "id": "guid"
  "date": "Date",
  "creationTime": "Date",
  "text": "some text",
  "studentId": "guid",
}
```
* get all comments of a day with pagination:
`GET comment/2019-12-02/page(0 based)/count`

## entity: AlalysisData
```
{
  "course": {
    "color": "#fff",
    "title": "biology"
  },
  "totalTime": "123",
  "totalDoneTime": "123"
}
```
* get all analysis data within a week

