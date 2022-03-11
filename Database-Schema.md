## `Users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| firstName   | string    | not null              |
| lastName    | string    | not null              |
| email       | string    | not null, indexed, unique      |
| username    | string    | not null              |
| hashedPassword| string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* index on `email, unique: true`

## `Questions`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| content     | text      | not null              |
| views       | integer   | not null              |
| userId      | integer   | not null, foreign key |
| topicId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `Users` table
* `topicId` references `Topics` table

## `Answers`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `Users` table

## `Comments`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      | not null              |
| answerId    | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `answerId` references `Answers` table
* `userId` references `Users` table

## `Topics`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


