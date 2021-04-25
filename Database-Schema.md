### Users
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| username       | varchar(20)  | not null, unique      |
| email          | varchar(50)  | not null, unique      |
| hashedPassword | varchar(255) | not null              |
| createdAt      | timestampz   | not null              |
| updatedAt      | timestampz   | not null              |

### Events
| column       | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| title        | varchar(125) | not null              |
| userId       | integer      | not null, foreign key |
| categoryId   | integer      | not null, foreign key |
| image        | text         | not null              |
| description  | text         | not null              |
| city         | varchar(100) |                       |
| state        | varchar(100) |                       |
| dateAndTime  | varchar(200) | not null              |
| totalTickets | integer      | not null              |
| ticketPrice  | integer      | not null              |
| createdAt    | timestampz   | not null              |
| updatedAt    | timestampz   | not null              |

### Categories
| column    | data type    | details               |
|-----------|--------------|-----------------------|
| id        | integer      | not null, primary key |
| category  | integer      | not null, unique      |
| createdAt | timestampz   | not null              |
| updatedAt | timestampz   | not null              |

### Favorites
| column      | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| eventId     | integer    | not null, onDelete    |
| userId      | integer    | not null              |
| createdAt   | timestampz | not null              |
| updatedAt   | timestampz | not null              |

### Tickets
| column    | data type  | details               |
|-----------|------------|-----------------------|
| id        | integer    | not null, primary key |
| eventId   | integer    | not null, onDelete    |
| userId    | integer    | not null              |
| createdAt | timestampz | not null              |
| updatedAt | timestampz | not null              |