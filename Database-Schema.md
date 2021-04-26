### Users
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| username       | varchar(30)  | not null, unique      |
| email          | varchar(50)  | not null, unique      |
| hashedPassword | varchar      | not null              |
| createdAt      | timestampz   | not null              |
| updatedAt      | timestampz   | not null              |

### Events
| column       | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| title        | varchar(100) | not null              |
| userHostId   | integer      | not null, foreign key |
| categoryId   | integer      | not null, foreign key |
| image        | text(255)    | not null              |
| description  | text         | not null              |
| city         | varchar(50)  |                       |
| state        | varchar(50)  |                       |
| dateAndTime  | varchar(255) | not null              |
| totalTickets | integer      | not null              |
| ticketPrice  | decimal(10,2)| not null              |
| createdAt    | timestampz   | not null              |
| updatedAt    | timestampz   | not null              |

### Categories
| column    | data type    | details               |
|-----------|--------------|-----------------------|
| id        | integer      | not null, primary key |
| category  | varchar(50)  | not null, unique      |
| createdAt | timestampz   | not null              |
| updatedAt | timestampz   | not null              |

### Favorites
| column      | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| eventId     | integer    | not null, foreign key, onDelete|
| userId      | integer    | not null, foreign key          |
| createdAt   | timestampz | not null                       |
| updatedAt   | timestampz | not null                       |

### Tickets
| column    | data type  | details                        |
|-----------|------------|--------------------------------|
| id        | integer    | not null, primary key          |
| eventId   | integer    | not null, foreign key, onDelete|
| userId    | integer    | not null, foreign key          |
| createdAt | timestampz | not null                       |
| updatedAt | timestampz | not null                       |