### Users
| column        | data type    | details               |
|---------------|--------------|-----------------------|
| id            | integer      | not null, primary key |
| username      | varchar(20)  | not null, unique      |
| email         | varchar(50)  | not null, unique      |
| hashedPassword| varchar(255) | not null              |
| createdAt     | timestampz   | not null              |
| updatedAt     | timestampz   | not null              |

### Events
| column    | data type    | details               |
|-----------|--------------|-----------------------|
| id        | integer      | not null, primary key |
| title     | varchar(100) | not null              |
| userId   | text         | not null              |
| categoryId   | text         | not null              |
| image | text         | not null              |
| description   | text         | not null              |
| location| text         |                       |
| dateAndTime  | integer      | not null, foreign key |
| content   | text         | not null              |
| content   | text         | not null              |
| createdAt | timestampz   | not null              |
| updatedAt | timestampz   | not null              |

### Comments
| column    | data type    | details               |
|-----------|--------------|-----------------------|
| id        | integer      | not null, primary key |
| content   | varchar(255) | not null              |
| articleId | integer      | not null, onDelete    |
| userId    | integer      | not null              |
| createdAt | timestampz   | not null              |
| updatedAt | timestampz   | not null              |

### PenPals
| column      | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| followerId  | integer    | not null              |
| followingId | integer    | not null              |
| createdAt   | timestampz | not null              |
| updatedAt   | timestampz | not null              |

### Stamps
| column    | data type  | details               |
|-----------|------------|-----------------------|
| id        | integer    | not null, primary key |
| articleId | integer    | not null, onDelete    |
| userId    | integer    | not null              |
| createdAt | timestampz | not null              |
| updatedAt | timestampz | not null              |