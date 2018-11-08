# Database Schema


## `users`
|column name      |data type|details              |
|---	          |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`username`       |string   |not null             |
|`email`          |string   |not null             |
|`password_digest`|string   |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* index on `username, unique: true`
* index on `session_token, unique: true`

***


## `artists`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`name`           |string   |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at `    |timestamp|not null             |

* index on `name`

***

## `albums`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`name`           |string   |not null             |
|`artist_id`      |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `artist_id` references `artists`
* index on `artist_id`

***

## `songs`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`name`           |string   |not null             |
|`artist_id`      |integer  |not null             |
|`album_id`       |integer  |optional             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `artist_id` references `artists`
* `album_id` references `albums`
* index on `artist_id`
* index on `album_id`

***

## `lyrics`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`body`           |string   |not null             |
|`song_id`        |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `song_id` references `songs`
* index on `song_id`

***

## `annotations`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`body`           |string   |not null             |
|`user_id`        |integer  |not null             |
|`lyric_id`       |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `user_id` references `users`
* `lyric_id` references `lyrics`
* index on `user_id`
* index on `song_id`

***

## `comments`
|column name       |data type|details              |
|---               |:-:      |--:                  |
|`id`              |integer  |not null, primary key|
|`body`            |string   |not null             |
|`commentable_id`  |integer  |not null             |
|`commentable_type`|string   |not null             |
|`created_at`      |timestamp|not null             |
|`updated_at`      |timestamp|not null             |

* `commentable_id`, `commentable_type` indicates a polymorphic association (to `songs`, `annotations`, and `comments`)
* index on `[:commentable_id, :commentable_type]`


***

## `upvotes`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`upvotable_id`   |integer  |not null             |
|`upvotable_type` |string   |not null             |

* `upvotable_id`, `upvotable_type` indicates a polymorphic association (to `annotations` and `comments`)
* index on `[:upvotable_id, :upvotable_type]`