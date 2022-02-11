## users
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| username    | string    | not null, unique      |
| email	      | string	  | not null, indexed, unique|
|hashedPassword| string	  | not null              |
| password    | string    | not null              |

## potions
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null, unique      |
| description | text      | not null              |
| type_id     | integer   | foreign key, not null |

## potion types
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null, unique      |

## comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| comment     | text      | not null              |
| user_id     | integer   | foreign key, not null |
| potion_id   | integer   | foreign key, not null |

## inventory
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | foreign key, not null |
| potion_id   | integer   | foreign key, not null |

## votes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | foreign key, not null |
| potion_id   | integer   | foreign key, not null |