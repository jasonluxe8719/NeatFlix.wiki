# **Postgres Database Schema**

## **`users`**

| column name     | data type     | details                   |
| :-------------- |:-------------:| :-------------------------|
| `id`            |  integer      | not null, primary key     |
| `username`      | string        | not null, indexed, unique |
| `email`         | string        | not null, indexed, unique |
|`password_digest`| string        | not null                  |
|`session_token`  | string        | not null, indexed, unique |
|`created_at`     | datetime      | not null                  |
|`updated_at`     | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`genres`**

| column name     | data type     | details                        |
| :-------------- |:-------------:| :------------------------------|
| `id`            | integer       | not null, primary key          |
| `type`          | string        | not null, indexed, unique      |
| `video_id`      | integer       | not null, indexed, foreign key |
|`created_at`     | datetime      | not null                       |
|`updated_at`     | datetime      | not null                       |

* `video_id` references `videos`
* index on `type, unique: true`

## **`videos`**

| column name     | data type     | details                        |
| :-------------- |:-------------:| :------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `description`   | text          | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `genre_id`      | integer       | not null, indexed, foreign key |
|`created_at`     | datetime      | not null                       |
|`updated_at`     | datetime      | not null                       |

* `user_id` references `users`
* `genre_id` references `genres`
* index on `user_id`
* index on `genre_id`
