| ColumnName      | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| timeStamps      | datetime  | not null                  |
| id              | integer   | not null, primary key     |



| ColumnName        | Data Type | Details                    |
|-------------------|-----------|----------------------------|
| id                | integer   | not null, indexed, primary |
| restaurant_review | string    | not null                   |
| restaurant_id     | integer   | not null                   |
| author_id         | integer   | not null                   |


am I going to need schemas for the restaurants? or will that be info I connect to my site? 