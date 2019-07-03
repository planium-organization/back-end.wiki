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
`GET card/2019-12-02/7`
* create new card
`POST card/`
```
{
  "course": {
     "title" : "",
     "color": "#123512"
   },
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
   "course": {
     "title" : "",
     "color": "#123512"
   },
  "duration": "timespan",
  "description": "desc",
}
```
* delete card
`DELETE card/studentId/cardId`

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
  ### "id" : "guid",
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
  "creationTime": "Date",
  "image": "text",
  "text": "some text",
  "classId": "guid",
}
```
* delete channelPost
`DELETE channelPost/id`

## entity: class
```
{
  "id": "guid",
  "name": "text",
  "schoolName": "text",
  "token": "text"
}
```
* get all classes of the logged in supervisor:
`GET class/`

* create class
`POST class/`
```
{
  "name": "text",
  "schoolName": "text",
}
```
* delete class
`DELETE class/id`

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