## ER Diagram-
| User | Table |
| ----------- | ----------- |
| ID | Primary Key |
| First Name | VarChar(100) |
| Last_name | varchar(100) |
| Username | varchar(100) not null |
| Password | varchar(100) not null |
| email | varchar(100) |
| bio | TEXT |
| profilepic | varchar(100)   |

| Friends | Table |
| --------- | ----------- |
| id | Primary Key |
| friender | int |
| friendee | int |

| Posts | Table |
| --------- | ----------- |
| id | Primary Key |
| posterID | int |
| LikeID | integer |
| Content | TEXT |

| Comments | Table |
| --------- | ----------- |
| id | Primary Key |
| postID | int |
| parentID | int refrences this.ID if post id is null is null if initial reply|
| posterID | int |
| LikeID | int |
| datetime | varchar(25) |
| Content | TEXT (notnull)|


| Likes | table |
| --------| -------- |
| Id | Primary key | 
| postid | int can be either post or comment id |
| userID | int |