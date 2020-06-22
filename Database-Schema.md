# **Postgres Database Schema**

## **`users`**

| column name     | data type     | details                   |
| :-------------- |:-------------:| :-------------------------|
| `id`            |  integer      | not null, primary key     |
| `email`         | string        | not null, indexed, unique |
|`password_digest`| string        | not null                  |
|`session_token`  | string        | not null, indexed, unique |
|`created_at`     | datetime      | not null                  |
|`updated_at`     | datetime      | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## **`genres`**

| column name     | data type     | details                        |
| :-------------- |:-------------:| :------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed, unique      |
|`created_at`     | datetime      | not null                       |
|`updated_at`     | datetime      | not null                       |

* index on `name, unique: true`

## **`videos`**

| column name     | data type     | details                        |
| :-------------- |:-------------:| :------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `description`   | text          | not null                       |
| `image_url`     | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `genre_id`      | integer       | not null, indexed, foreign key |
|`created_at`     | datetime      | not null                       |
|`updated_at`     | datetime      | not null                       |

* `genre_id` references `genres`
* index on `genre_id`

## **`favorites`**

| column name     | data type     | details                        |
| :-------------- |:-------------:| :------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `video_id`      | integer       | not null, indexed, foreign key |
|`created_at`     | datetime      | not null                       |
|`updated_at`     | datetime      | not null                       |

* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id`
* index on `video_id`