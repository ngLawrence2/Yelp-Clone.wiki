`Users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, unique, indexed |
| session key     | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| zip code        | string    | not null                  |



`Business`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| city        | string    | not null              |
| Longitude   | float     | not null              |
| Latitude    | float     | not null              |
| zip code    | integer   | not null              |
| name        | string    | not null, indexed     |
| hours       | string    | not null              |
| price       | string    | not null              |
| phone       | string    | not null              |
| numOfStars  | integer    | not null              |
| numOfReviews   | integer    | not null              |
| address   | string    | not null              |


`Review`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| business_id | integer   | not null, foreign key, indexed |
| body        | text      | not null                       |
| rating      | integer   | not null, indexed              |

* user_id will reference the user table as the owner of the review
* business_id will reference the business table as to where this review belongs to

`Photos`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| business_id | integer   | not null, foreign key, indexed |
| review_id   | integer   | foreign key, indexed           |
| user_id     | Integer   | not null, foreign key, indexed |
| caption     | string    |                                |

* user_id will reference the user table as the owner of the photo
* business_id will reference the business table as the photo 
* review_id will reference the review table as the photo included with the review

`Keywords`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |


`Categories`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| business_id | integer   | not null,foreign key, indexed  |
| keyword_id  | integer   | not null, foreign key, indexed |

* business_id will reference the business table.
* keyword_id will reference the keyword table
