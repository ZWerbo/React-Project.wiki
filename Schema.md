### Postgres Schema!


# Users

| ColumnName      | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| timeStamps      | datetime  | not null                  |
| id              | integer   | not null, primary key     |
| reviews         | integer   |                           |
---------------------------
User has_many reviews 



# Restaurants

| ColumnName      | Data Type | Details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, indexed, primary |
| restaurant_name | string    | not null                   |
| review_id       | integer   | not null                   |
| address         | string    | not null                   |
| menu            | string    | not null                   |
----------------------------------
Restaurant has_many reviews 



# Restaurant Reviews
| ColumnName        | Data Type | Details                    |
|-------------------|-----------|----------------------------|
| id                | integer   | not null, indexed, primary |
| restaurant_review | string    | not null                   |
| restaurant_id     | integer   | not null                   |
| author_id         | integer   | not null                   |
--------------------------
Review belongs_to a user 
Review belongs_to a restaurant 


# Favorite Restaurant 
| ColumnName    | Data Type | Details                    |
|---------------|-----------|----------------------------|
| id            | integer   | not null, indexed, primary |
| restaurant_id | integer   | not null                   |
| user_id       | integer   | not null                   |



# Reservations 
| ColumnName    | Data Type     | Details                    |
|---------------|---------------|----------------------------|
| id            | integer       | not null, indexed, primary |
| restaurant_id | integer       | not null                   |
| user_id       | integer       | not null                   |
| party_size    | integer       | not null                   |
| date          | date          | not null                   |
| time          | time?(string) | not null                   |



am I going to need schemas for the restaurants? or will that be info I connect to my site? 