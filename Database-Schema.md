![](https://github.com/laurengus17/images2/blob/main/Film%20Club.png)

***
## `Users`
***
| Column Name    | Data Type | Details              |
| -----------    |-----------|-----------           |
| id             | integer   |not null, primary key |
| username       | string    |   not null           |
| email          | string    |   not null, unique   |
| profileImageUrl| string    |   not null, unique   |
| hashedPassword | string    |   not null           |
| createdAt      | datetime  |   not null           |
| updatedAt      | datetime  |   not null           |

***
## `Photos`
***
| Column Name    | Data Type | Details              |
| -----------    |-----------|-----------           |
| id             | integer   |not null, primary key |
| url            | string    |   not null, unique   |
| title          | string    |   not null           |
| description    | string    |   not null           |
| userId         | integer   |not null, foreign key |
| albumId        | integer   |not null, foreign key |
| createdAt      | datetime  |   not null           |
| updatedAt      | datetime  |   not null           |

***
## `Albums`
***
| Column Name    | Data Type | Details              |
| -----------    |-----------|-----------           |
| id             | integer   |not null, primary key |
| title          | string    |   not null           |
| description    | string    |   not null           |
| userId         | integer   |not null, foreign key |
| createdAt      | datetime  |   not null           |
| updatedAt      | datetime  |   not null           |


***
## `Comments`
***
| Column Name    | Data Type | Details              |
| -----------    |-----------|-----------           |
| id             | integer   |not null, primary key |
| content        | string    |   not null           |
| userId         | integer   |not null, foreign key |
| imageId        | integer   |not null, foreign key |
| createdAt      | datetime  |   not null           |
| updatedAt      | datetime  |   not null           |