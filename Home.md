## API urls

| URL                   | METHOD        | BODY          | RESPONSE     |
| --------------------- |:-------------:|:-------------:| :------------|
| /api/v01/tips         | GET           | empty         | every tip (books,videos,blogposts etc..)
| /api/v01/books        | GET           | empty         | every book
| /api/v01/videos       | GET           | empty         | every video
| /api/v01/blogposts     | GET           | empty         | every blogpost
| /api/v01/books        | POST          | title:string, author: string | new book
| /api/v01/videos       | POST          | title:string, url: string    | new video
| /api/v01/blogposts    | POST          | title:string, url: string    | new blogpost
| /api/v01/books/id     | DELETE        | empty | removed book
| /api/v01/videos/id    | DELETE        | empty | removed video
| /api/v01/blogposts/id | DELETE        | empty | removed blogpost

