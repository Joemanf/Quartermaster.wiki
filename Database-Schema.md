# **Database Schema**

## `users`

| column name    | data type   | details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| username       | string      | not null, unique      |
| email          | string      | not null, unique      |
| hashedPassword | varbinary   | not null              |
| avatar         | text. (url) |                       |
| created_at     | datetime    | not null              |
| updated_at     | datetime    | not null              |


## `questions`

| column name | data type   | details               |
| ----------- | ----------- | --------------------- |
| id          | integer     | not null, primary key |
| title       | varchar(255)| not null              |
| body        | string      | not null              |
| userId      | integer     | not null, foreign key |
| created_at  | datetime    | not null              |
| updated_at  | datetime    | not null              |

* `userId` references `users` table


## `answers`

| column name | data type   | details               |
| ----------- | ----------- | --------------------- |
| id          | integer     | not null, primary key |
| body        | string      | not null              |
| userId      | integer     | not null, foreign key |
| questionId  | integer     | not null, foreign key |
| created_at  | datetime    | not null              |
| updated_at  | datetime    | not null              |

* `userId` references `users` table
* `questionId` references `questions` table


## `comments`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| body        | text      | not null              |
| userId      | integer   | not null, foreign key |
| answerId    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table
* `answerId` references `answers` table


## `tags`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | varchar   | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `questionTags`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| questionId  | integer   | not null, foreign key |
| tagId       | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `questionId` references `questions` table
* `tagId` references `tags` table

## `userTags`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| tagId       | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `userId` references `users` table
* `tagId` references `tags` table


## `likes`

| column name | data type | details                             |
| ----------- | --------- | ----------------------------------- |
| id          | integer   | not null, primary key               |
| userId      | integer   | not null, foreign key               |
| likeableId  | integer   |                                     |
| likeableType| string    |                                     |
| created_at  | datetime  | not null                            |
| updated-at  | datetime  | not null                            |

* composite unique with likeableType, likeableId, and userId
* `userId` references `users` table
