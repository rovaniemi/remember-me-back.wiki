## API urls

| URL               | METHOD        | BODY          | RESPONSE     |
| -------------     |:-------------:|:-------------:| :------------|
| /api/v01/books    | GET           | empty         | every book
| /api/v01/videos   | GET           | empty         | every video
| /api/v01/blogpost | GET           | empty         | every blogpost
| /api/v01/tips     | GET           | empty         | every tip (books,videos,blogposts etc..)
| /api/v01/books    | POST          | name:string, author: string | new book