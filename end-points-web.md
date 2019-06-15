http://172.17.3.71:8080/api/supervisor/...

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
`GET cards/2019-12-02/7`
* create new card
`POST cards/`
```
{
  "course": {
     "title" : "",
     "color": "#123512"
   },
  "duration": "timespan",
  "startTime": "date"
  "description": "desc",
  "dueDate": "date",
  "studentId" "guid"
}
```
* edit card
`PUT cards/studentId/cardId/`
```
{
   "course": {
     "title" : "",
     "color": "#123512"
   },
  "duration": "timespan",
  "startTime": "date"
  "description": "desc",
}
```
* delete card
`DELETE /cards/studentId/cardId`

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
* giving all comments in specific day range:
`GET comments/2019-12-02/7`

* create comment
`POST comments/`
```
{
  "date": "Date",
  "text": "some text",
  "studentId": "guid",
}
```