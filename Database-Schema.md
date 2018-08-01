Users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, unique, indexed |
| session key     | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| zip code        | string    | not null                  |
| Birthday        | string    | optional                  |

Business

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| Address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| zip code    | integer   | not null              |
| name        | string    | not null, indexed     |
| hours       | string    | not null              |
| price       | string    | not null              |
| phone       | string    | not null              |
| keywords    | string    | not null              |

Review

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| business_id | integer   | not null, foreign key, indexed |
| body        | text      | not null                       |
| rating      | integer   | not null, indexed              |

Photos

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| business_id | integer   | not null, foreign key, indexed |
| review_id   | integer   | not null, foreign key, indexed |
| caption     | string    | optional                       |
| image_url   | string    | not null                       |