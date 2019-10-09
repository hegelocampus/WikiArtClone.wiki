# Database Schema
## `users`
column name     | data type | details
--------------- | --------- | -------
`id`              | int       | not null, primary key
`username`        | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `artists`
column name       | data type | details
----------------- | --------- | -------
`id`              | int       | not null, primary key
`name`            | string    | not null, indexed
`birth_date`      | string    | not null, `default: "Unknown"`
`death_date`      | string    |
`wiki_url`        | string    |
`nationality_id`  | string    |
`school_id`       | string    | indexed
`field_id`        | string    | indexed
`art_movement_id` | string    | not null, indexed

- index on `name`, `school`,`field`, and `art_movement`
- `birth_date default: "Unknown"`
- `art_movement` is imperative because the artist's url will be nested within their `art_movement`

## `nationalities`, `schools`, `fields`, and `art_movements`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`name`        | string    | not null, indexed
- `has_many :artists`

## `artworks`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`name`        | string    | not null, indexed, default: "Untitled"
`date`        | int       | indexed
`location`    | string    |
`genre_id`    | int       | not null, indexed, foreign key 
`famous`      | boolean   | not null, indexed, default: false
- name `default: "Untitled"`
- index on `name`, `date`, `genre`, and `famous`
- `genre_id` references `genre`
- `has_many :styles through: :artwork_styles, source: :style_id`
- `belongs_to :genre`
- date will just hold a year as its value

## `images`
column name      | data type | details
---------------- | --------- | -------
`id`             | int       | not null, primary key
`url`            | string    | not null, indexed
`caption`        | string    | 
`imageable_id`   | int       | not null, indexed, foreign key, polymorphic
`imageable_type` | string    | not null, indexed
- `imageable_id` references `artists` and `artworks`
- index on `[:imageable_type, :imageable_id]`


## `genres`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`name`        | string    | not null, indexed
- `has_many :artworks`

## `artwork_styles`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`artwork_id`  | int       | not null, indexed, foreign key
`style_id`    | int       | not null, indexed, foreign key
- `artwork_id` references `artworks`
- `style_id` references `styles`
- index on `:artwork_id, :style_id`

## `styles`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`style_name`  | string    | not null, indexed, unique
- index on `style_name, unique: true`
- `has_many :artworks through: :artwork_styles, source: :artwork_id`

## `albums`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`name`        | string    | not null
`user_id`     | int       | not null, indexed, foreign key
- index on `[:name, :user_id], unique: true`
  - A user cannot have more than one album with the same name but multiple users can have albums that share a name
- `user_id` references `users`

## `album_artworks`
column name | data type | details
----------- | --------- | -------
`id`          | int       | not null, primary key
`album_id`    | int       | not null, indexed, foreign key
`artwork_id`  | int       | not null, indexed, foreign key
- `album_id` references `albums`
- `artwork_id` references `artworks`
- index on `[:album_id, :artwork_id], unique: true`
