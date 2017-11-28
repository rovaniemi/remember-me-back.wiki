## API urls

| URL                   | METHOD        | BODY          | RESPONSE     |
| --------------------- |:-------------|:-------------| :------------|
| /api/v01/tips         | GET           | empty         | every tip (books,videos,blogposts etc..)
| /api/v01/books        | GET           | empty         | every book
| /api/v01/videos       | GET           | empty         | every video
| /api/v01/blogposts    | GET           | empty         | every blogpost
| /api/v01/books        | POST          | **required** <br> title: string <br> **required** <br> author: string <br> **optional** <br> comment: string <br> **optional** <br> description: string | new book
| /api/v01/videos       | POST          | **required** <br> title:string <br> **required** <br> url: string <br> **optional** <br> comment: string     | new video
| /api/v01/blogposts    | POST          | **required** <br> title:string <br> **required** <br> url: string <br> **required** <br> author: string <br> **optional** <br> comment: string    | new blogpost
| /api/v01/books/id     | DELETE        | empty | removed book
| /api/v01/videos/id    | DELETE        | empty | removed video
| /api/v01/blogposts/id | DELETE        | empty | removed blogpost
| /api/v01/books/id     | PUT        | **optional** <br> title: string <br> **optional** <br> author: string <br> **optional** <br> comment: string <br> **optional** <br> description: string <br> **optional** <br> read: boolean| modified book
| /api/v01/videos/id    | PUT        | **optional** <br> title:string <br> **optional** <br> url: string <br> **optional** <br> comment: string <br> **optional** <br> read: boolean| modified video
| /api/v01/blogposts/id | PUT        | **optional** <br> title:string <br> **optional** <br> url: string <br> **optional** <br> author: string <br> **optional** <br> comment: string <br> **optional** <br> read: boolean| modified blogpost



```javascript
{
   "title": "harry potter and the sorcerer's stone",
   "author": "j.k rowling",
   "comment": "hyvä kirja",
   "description": "",
   "read": false,
   "type": "book"
},
{
   "title": "videosivu",
   "url": "https://www.youtube.com/",
   "comment": "hieno sivu",
   "read": false,
   "type": "video"
},
{
   "title": "blogposti",
   "url": "https://www.blogisivu.com/asdf",
   "author": "kirjoittaja",
   "comment": "hieno blogi",
   "read": false,
   "type": "blogpost"
}
```