# Database Schema

## `Users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| username    | string    | not null, unique      |
| email	      | string	  | not null, unique      |
|hashedPassword| string	  | not null              |
| created_at  |datetime   | not null              |
| updated_at  |datetime   | not null              |

## `Reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id	      | integer	  |not null, primary key  |
| arenaId     | integer   |not null, foreign key  |
| userId      | integer	  |not null, foreign key  |
| review      | string	  |not null               |
| created_at  | datetime  |not null               |
| updated_at  | datetime  |not null               |
* `userId` references `Users` table
* `arenaId` references `Arenas` table


## `Bookings`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| arenaId     |integer	  | not null, foreign key |
| userId      | integer   | not null, foreign key |
| startDate   | datetime  | not null              |
| endDate     |	datetime  | not null              |
| created_at  |	datetime  | not null              |
| updated_at  |	datetime  | not null              |
* `userId` references `Users` table
* `arenaId` references `Arenas` table

## `Arenas`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id	      | integer	  | not null, primary key |
| name	      | string    | not null              |
| userId      | integer   | not null, foreign key |
| price       | decimal   | not null              |
| address     |	string	  | not null              |
| city        |	string	  | not null              |
| state       |	string	  | not null              |
| country     |	string	  | not null              |
| created_at  |	datetime  | not null              |
| updated_at  |	datetime  | not null              |
* `userId` references `Users` table

## Images
| column name | data type | details               |
|-------------|-----------|-----------------------|
| Column Name |	Data Type | Details               |
| id	      | integer   | not null, primary key |
| arenaId     |	integer   | not null, foreign key |
| url         |	string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `arenaId` references `Arenas` table
