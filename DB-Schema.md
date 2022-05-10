# **Database Schema**
![image](https://user-images.githubusercontent.com/94195000/167699241-57a90a8f-6178-40b3-9008-840d9cf926a5.png)

## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| full_name | string    | not null, indexed |
| hashed_password | string    | not null |
|remaining_fetches | int | |
|last_fetch| datetime | not null|
|initial_value | decimal | not null|
|cash_value | decimal | |
|assets_value | decimal ||
|value_history | string | |

## `players`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name | string | not null              |
| team_id | integer   | not null, foreign key |
| PPG (Points Per Game)| decimal | not null |
| Position | string |   |
| games_played | ineger    |   |
| in_game     | boolean  | not null              |
| last_five    | varchar  |               |
| initial_price | decimal | not null |
| current_price | decimal | not null|
| last_updated |datetime | not null |
| current_stats | string | |
|price_history | string  | |

* `team_id` references `Teams` table

## `Teams`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name | string  | not null |
| code     | string    | not null,                 |
| logo      | string    |                           |
| city      | string    |                           |
| confrence      | string   | not null                  |
| division      | string  | not null                  |
| win_Loss_ratio | decimal | not null |
| games_played | ineger    |   |
| in_game     | boolean  | not null              |
| last_five    | varchar  |               |
| initial_price | decimal | not null |
| current_price | decimal | not null|
| last_updated |datetime | not null |
| current_stats | string | |
|price_history | string  | |

## `TeamStocks`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id | integer | not null, foreign key|
| team_id | integer | not null, foreign key|
| shares | integer | |
| purchase_price | decimal | |
| current_value | decimal | |
| value_histoty | string | |
* `team_id` references `Teams` table
* `user_id` references `users` table

## `PlayerStocks`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id | integer | not null, foreign key|
| player_id | integer | not null, foreign key|
| shares | integer | |
| purchase_price | decimal | |
| current_value | decimal | |
| value_histoty | string | |
* `player_id` references `Players` table
* `user_id` references `Users` table