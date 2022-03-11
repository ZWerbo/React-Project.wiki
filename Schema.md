| ColumnName      | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| timeStamps      | datetime  | not null                  |
| id              | integer   | not null, primary key     |