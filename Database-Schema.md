![Table Diagram](https://github.com/EricGartner47/w16-soloProject/blob/main/frontend/heroDB.png)

[db.io](https://dbdiagram.io/d/61ae235d8c901501c0e2e51e)

Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| username      | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Heroes
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| heroId        | integer       | not null, FK              |
| title         | string        | not null                  |
| description   | text          | not null                  |
| address       | string        | not null                  |
| city          | string        | not null                  |
| state         | string        | not null                  |
| zipCode       | integer       | not null                  |
| powers        | string        | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `heroId` references `users` table

Reviews
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| userId        | integer       | not null, FK              |
| vigilanteId   | integer       | not null, FK              |
| rating        | integer       | not null                  |
| answer        | text          | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `userId` references `users` table
* `vigilanteId` references `heroes` table